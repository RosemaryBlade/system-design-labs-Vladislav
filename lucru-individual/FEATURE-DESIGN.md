# RFC: Crearea rezervării cu protecție la suprapunere, repetări sigure și eliberarea locurilor nepreluate

| Câmp | Valoare |
| :--- | :--- |
| Tip document | RFC pentru o funcționalitate (nivel mediu) |
| Autor | Cojocari Vladislav, TI-241 |
| Stare | Propus, pentru revizuire |
| Cititori | Inginerii Booking API și Booking Worker |
| Document părinte | [`SYSTEM-DESIGN.md`](./SYSTEM-DESIGN.md) (ADR-001: rezervările se decid în PostgreSQL) |

---

## 1. Problema și de ce necesită o proiectare de nivel mediu

La 08:00, sute de Studenți încearcă în același minut să rezerve aceleași locuri bune (lângă priză, lângă fereastră). Rețeaua mobilă din bibliotecă pierde răspunsuri, iar Studenții apasă din nou „Rezervă”. Fără reguli clare, același Student poate primi două rezervări, doi Studenți pot primi același loc, iar un loc nepreluat poate rămâne blocat toată ziua.

Funcționalitatea are nevoie de proiectare de nivel mediu pentru că:

* implică Booking API, Booking Database, Booking Worker și serviciul de e-mail extern;
* are reguli de corectitudine care trebuie să reziste concurenței (QR-3: zero rezervări duble) și repetărilor;
* are o cale de defectare reală: răspuns pierdut, Worker oprit, e-mail indisponibil.

**Domeniu:** crearea unei rezervări (1–3 intervale), repetarea ei sigură, check-in-ul și eliberarea automată la +15 minute, cu notificarea Studentului. Anularea manuală și blocările Bibliotecarului folosesc aceleași tranziții, dar nu sunt detaliate.

---

## 2. Cerințe funcționale

### MUST

* **R-1.** Creează rezervarea doar dacă toate intervalele cerute sunt libere, nu sunt blocate, iar Studentul rămâne la cel mult 3 ore pe zi și la o singură rezervare pe interval.
* **R-2.** O cerere repetată cu același `Idempotency-Key` și același corp întoarce rezultatul inițial (aceeași rezervare sau aceeași eroare).
* **R-3.** Check-in-ul este acceptat doar de la proprietar, pentru locul rezervat, între −10 și +15 minute.
* **R-4.** La +15 minute fără check-in, rezervarea trece în `no_show`, iar intervalele ei devin libere, o singură dată.
* **R-5.** Mesajele de e-mail se salvează în `outbox` în aceeași tranzacție cu schimbarea de stare.

### SHOULD

* **R-6.** E-mailul de confirmare pleacă în cel mult 2 minute când serviciul de e-mail funcționează.

### MUST NOT

* **R-7.** Două rezervări active nu pot ocupa același (`seat_id`, `slot_start`).
* **R-8.** Aceeași cheie de idempotență nu poate fi folosită pentru un corp diferit (`422 idempotency_key_reused`).
* **R-9.** O rezervare cu check-in făcut nu poate fi eliberată automat.

---

## 3. Ținte de calitate

| ID | Măsură | Țintă | Condiție |
| :--- | :--- | :--- | :--- |
| RQ-1 | Latența `POST /v1/reservations` | p95 ≤ 1 s | 25 RPS, din care 30% pe aceleași 40 de locuri populare |
| RQ-2 | Rezervări duble | 0 în testul de 10,000 de cereri concurente | Cereri repetate și paralele pentru același loc |
| RQ-3 | Întârzierea eliberării după termen | ≤ 1 min (Worker scanează la 20 s) | Worker funcțional sau repornit în ≤ 30 s |
| RQ-4 | E-mailuri pierdute | 0; e-mailurile duplicate sunt permise rar, cu același ID de mesaj | Serviciul de e-mail indisponibil până la 1 oră |

---

## 4. Container View și contracte

```mermaid
flowchart TB
    web["Web App<br/>[SPA]"]
    mail["Serviciu de e-mail<br/>[Sistem extern]"]
    subgraph system["StudySeat — rezervare și eliberare"]
        api["Booking API<br/>[API server]<br/>Validează, decide rezervarea,<br/>păstrează cheia de idempotență"]
        worker["Booking Worker<br/>[Proces în fundal]<br/>Eliberări la termen,<br/>trimiterea din outbox"]
        db[("Booking Database (lider)<br/>reservation, reservation_slot,<br/>seat_block, idempotency_key, outbox")]
    end
    web -->|"POST /v1/reservations + Idempotency-Key"| api
    web -->|"POST /v1/reservations/{id}/check-in"| api
    api -->|"O tranzacție: rezervare + intervale + cheie + outbox"| db
    worker -->|"Eliberează termene expirate (SKIP LOCKED)"| db
    worker -->|"Citește outbox, marchează trimis"| db
    worker -->|"Trimite cu message_id stabil"| mail
```

### 4.1 Date stocate

| Tabel | Câmpuri importante | Regulă |
| :--- | :--- | :--- |
| `reservation` | `reservation_id`, `student_id` (`oid`), `seat_id`, `day`, `status` (`active`, `checked_in`, `cancelled`, `no_show`), `checkin_deadline`, `created_at` | Tranzițiile permise: `active → checked_in / cancelled / no_show`; orice altă tranziție este respinsă |
| `reservation_slot` | `reservation_id`, `seat_id`, `slot_start`, `active` (bool) | **Index unic parțial** pe (`seat_id`, `slot_start`) `WHERE active` → R-7; index unic pe (`student_id`, `slot_start`) `WHERE active` → o rezervare per interval |
| `idempotency_key` | `student_id`, `key`, `request_hash`, `response_code`, `response_body`, `expires_at` (24 h) | Cheie primară (`student_id`, `key`) |
| `outbox` | `message_id` (UUID), `reservation_id`, `kind` (`confirmed`, `released`), `payload`, `sent_at`, `attempts`, `next_attempt_at` | Inserat în aceeași tranzacție cu schimbarea stării |

Limita de 3 ore pe zi se verifică în tranzacție: `SELECT count(*) FROM reservation_slot WHERE student_id = ? AND day = ? AND active FOR UPDATE`. Rândul zilei Studentului se blochează, așa că două cereri paralele ale aceluiași Student nu pot depăși limita împreună.

### 4.2 Contracte

`POST /v1/reservations`, antet `Idempotency-Key: <uuid>`, corp `{ "seatId": "A-17", "start": "2026-12-03T10:00", "hours": 2 }`

| Rezultat | Cod |
| :--- | :--- |
| Rezervare creată | `201` `{ reservationId, seatId, slots[], status: "active", checkinDeadline }` |
| Repetare cu aceeași cheie și același corp | Același cod și același corp ca prima dată |
| Loc ocupat sau blocat | `409 seat_taken` / `409 seat_blocked` |
| Limita de 3 ore sau interval deja rezervat de Student | `409 daily_limit_reached` / `409 slot_already_reserved` |
| Cheie refolosită cu alt corp | `422 idempotency_key_reused` |
| Bază de date indisponibilă | `503 storage_unavailable` (nimic salvat; se poate repeta cu aceeași cheie) |

`POST /v1/reservations/{id}/check-in`, corp `{ "seatQr": "A-17:2026-12-03:k3f9" }` → `200 checked_in`; `403 not_owner`; `409 checkin_window_closed`; `409 wrong_seat`.

---

## 5. Secvențe

### 5.1 Calea normală, cu răspuns pierdut și repetare

```mermaid
sequenceDiagram
    autonumber
    actor S as Student
    participant API as Booking API
    participant DB as Booking Database (lider)
    participant W as Booking Worker
    participant Mail as Serviciu de e-mail

    S->>API: POST /v1/reservations (Idempotency-Key K1, A-17, 10:00, 2 h)
    API->>DB: BEGIN, caută (student, K1)
    DB-->>API: Nu există
    API->>DB: Verifică blocări și limita de 3 h (FOR UPDATE)
    API->>DB: INSERT reservation + 2 × reservation_slot (active)
    API->>DB: INSERT idempotency_key(K1, 201, corp) + outbox(confirmed)
    API->>DB: COMMIT
    DB-->>API: Commit confirmat
    Note over API,DB: Punct de succes al rezervării
    API--xS: 201 (răspuns pierdut în rețea)
    S->>API: Repetă POST cu aceeași cheie K1
    API->>DB: Caută (student, K1)
    DB-->>API: Găsit: 201 + corpul salvat
    API-->>S: 201 aceeași rezervare res_91
    W->>DB: Citește outbox netrimis
    W->>Mail: Trimite confirmarea (message_id M1)
    Mail-->>W: Acceptat
    W->>DB: UPDATE outbox SET sent_at = now()
```

Dacă două cereri **diferite** cer A-17 la 10:00 în același moment, ambele ajung la `INSERT reservation_slot`. Indexul unic parțial lasă să treacă doar primul commit. Al doilea primește o violare de unicitate, tranzacția se anulează, iar API-ul răspunde `409 seat_taken`.

### 5.2 Defectare și recuperare: Studentul nu vine, Worker-ul repornește, e-mailul eșuează

```mermaid
sequenceDiagram
    autonumber
    participant W1 as Worker (instanța veche)
    participant W2 as Worker (repornit)
    participant DB as Booking Database (lider)
    participant Mail as Serviciu de e-mail

    Note over DB: res_91 activă, checkin_deadline 10:15, fără check-in
    W1->>DB: 10:15:05 Selectează rezervări active cu termen trecut (SKIP LOCKED)
    Note over W1: Worker-ul se oprește înainte de COMMIT
    Note over DB: Tranzacția se anulează, res_91 rămâne active
    W2->>DB: 10:15:40 Selectează din nou termenele trecute
    DB-->>W2: res_91
    W2->>DB: BEGIN, UPDATE reservation SET status='no_show'<br/>WHERE id=res_91 AND status='active',<br/>UPDATE reservation_slot SET active=false,<br/>INSERT outbox(released), COMMIT
    Note over W2,DB: Condiția status='active' face eliberarea o singură dată (R-4, R-9)
    W2->>Mail: Trimite avertizarea (message_id M2)
    alt Serviciul de e-mail răspunde
        Mail-->>W2: Acceptat
        W2->>DB: outbox.sent_at = now()
    else Timeout sau 5xx
        Mail-->>W2: Eroare
        W2->>DB: attempts+1, next_attempt_at = now + backoff (1, 2, 4… min)
        Note over W2,Mail: Reîncercarea folosește același message_id M2
    end
```

Dacă Studentul face check-in la 10:14:59, iar Worker-ul vine la 10:15:05, actualizarea Worker-ului are condiția `status = 'active'` și nu mai găsește rândul. Rezervarea rămâne `checked_in` (R-9).

---

## 6. Soluții și decizie

| Criteriu | A. Constrângeri unice + tabel de idempotență în aceeași tranzacție | B. Blocare Redis per loc + coadă de rezervări |
| :--- | :--- | :--- |
| Prevenirea suprapunerii (R-7) | Indexul unic parțial din baza de date | `SET seat:{id}:{slot} NX EX 30` înainte de scriere; baza de date scrie apoi din coadă |
| Repetări sigure (R-2) | Cheia de idempotență se salvează în aceeași tranzacție cu rezervarea | Cheia se ține în Redis; dacă expiră sau se pierde, repetarea poate crea o a doua rezervare |
| Răspuns pierdut după commit | Repetarea găsește cheia și întoarce aceeași rezervare | Succesul se poate da înainte de scrierea durabilă; o pierdere a cozii anulează o rezervare confirmată |
| Eliberare la termen | Worker cu `SKIP LOCKED` și tranziții condiționate | Necesită și expirarea blocării din Redis, sincronizată cu baza de date |
| Latență la 25 RPS | O tranzacție de ~20 ms | Puțin mai mică, dar fără garanții durabile |
| Cost operațional | Doar PostgreSQL | Redis + coadă + consumer suplimentar |

### ADR-002: protecția prin constrângeri și idempotență în aceeași tranzacție

| Câmp | Înregistrare |
| :--- | :--- |
| Stare | Propus |
| Context | Concurență mare pe puține locuri la 08:00; rețea mobilă care pierde răspunsuri; zero rezervări duble acceptate. |
| Decizie | **Alegem A.** |
| Motivul decisiv | Rezervarea, cheia de idempotență și e-mailul de trimis apar împreună sau deloc, într-un singur commit, deci nu există stări intermediare de reparat. |
| Alternativă | B: blocări în Redis și coadă, utilă doar la un volum de scriere mult mai mare. |
| Consecință negativă | Locurile populare produc multe tranzacții anulate (`409`) și contenție pe aceleași rânduri la vârf. Studenții care pierd cursa trebuie să aleagă alt loc, iar tabelul `idempotency_key` trebuie curățat zilnic. |

---

## 7. Pregătirea implementării, riscuri și întrebări

**Pași și verificări**

1. Migrare: tabelele și indexurile unice parțiale; job zilnic de ștergere a cheilor expirate.
2. Test de concurență: 200 de cereri paralele pentru A-17 la 10:00 → exact un `201`, restul `409`.
3. Test de repetare: răspuns întrerupt după commit, apoi repetarea cu aceeași cheie → aceeași rezervare; cu alt corp → `422`.
4. Test de defectare: oprirea Worker-ului în mijlocul eliberării → eliberare unică după repornire.
5. Test cu serviciul de e-mail oprit o oră → toate mesajele trimise după revenire, fiecare cu `message_id` propriu.

| Risc | Efect | Răspuns | Responsabil |
| :--- | :--- | :--- | :--- |
| Contenție la vârf pe locurile populare | RQ-1 depășit | Tranzacții scurte, termen de blocare 2 s, limitare de frecvență per Student | Inginerul Booking API |
| Clientul nu trimite `Idempotency-Key` | Repetările pot crea rezervări noi pe alte locuri | Web App generează cheia la apăsarea butonului; API-ul o cere (`400` fără ea) | Inginerul frontend |
| Serviciul de e-mail trimite duplicate la reîncercare | Studentul primește două e-mailuri | `message_id` stabil; acceptat ca efect minor | Inginerul Booking Worker |

| Întrebare deschisă | Acțiune următoare | Responsabil | Când este necesar răspunsul |
| :--- | :--- | :--- | :--- |
| Fereastra de check-in de +15 minute este acceptată de bibliotecă? | Confirmare în regulamentul sălii | Directorul bibliotecii | **Înainte de acceptarea RFC** |
| Cât timp păstrăm cheile de idempotență (24 h ajung)? | Analiza comportamentului clienților din pilot | Inginerul Booking API | Poate fi ajustat în implementare |
