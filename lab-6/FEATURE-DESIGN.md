# RFC: Colectarea datelor de piață cu validare, progres salvat și reluare după repornire

| Câmp | Valoare |
| :--- | :--- |
| Tip document | RFC pentru o funcționalitate (nivel mediu) |
| Autor | Cojocari Vladislav, TI-241 |
| Stare | Propus, pentru revizuire |
| Cititori | Inginerii Market Data Collector și Market Data Store |
| Document părinte | [`SYSTEM-DESIGN.md`](./SYSTEM-DESIGN.md) (ADR-001: Collector separat) |

---

## 1. Problema și de ce necesită o proiectare de nivel mediu

ADR-001 stabilește că Dashboard-ul citește **doar** prețuri acceptate și stocate. Toată actualitatea produsului depinde deci de Market Data Collector. Dacă un ciclu se oprește la jumătate, prețurile îmbătrânesc fără zgomot. După 20 de minute, Utilizatorii primesc `503 price_unavailable` (QR-2).

Funcționalitatea are nevoie de o proiectare de nivel mediu pentru că:

* implică trei participanți cu defecte diferite: furnizorul extern (date invalide, `429`, timeout), procesul Collector (oprire în mijlocul unui lot) și Market Data Store (tranzacție eșuată);
* are reguli de corectitudine pentru datele salvate: o valoare acceptată nu se suprascrie cu una mai veche, iar un lot nu se salvează pe jumătate;
* are nevoie de o singură sincronizare activă pentru fiecare lot, chiar când rulează două instanțe Collector sau când un Utilizator declanșează o sincronizare la cerere.

**Domeniu:** sincronizarea prețurilor curente (`latest_price`) în orele de piață și reluarea ei. Istoricul zilnic și datele de referință folosesc același mecanism cu alt `dataset`, dar nu sunt detaliate aici.

---

## 2. Cerințe funcționale

### MUST

* **C-1.** Împarte cele 5,613 simboluri în loturi de 100 (57 de loturi, cheia `quotes:batch-NN`) și sincronizează fiecare lot o dată la 5 minute în orele de piață.
* **C-2.** Acceptă o înregistrare doar dacă simbolul există în `stock`, `price > 0`, moneda este `USD` și `provider_time` este **mai nou** decât cel salvat.
* **C-3.** Salvează prețurile acceptate ale unui lot **și** progresul lotului într-o singură tranzacție.
* **C-4.** Permite o singură sincronizare activă pentru același `sync_key`. O cerere la cerere pentru același lot se alătură sincronizării existente.
* **C-5.** Reia un lot neterminat după oprirea procesului, fără intervenție manuală.
* **C-6.** Respectă `Retry-After` la `429`: salvează `next_allowed_at` și nu cere furnizorul înainte de acel moment.

### SHOULD

* **C-7.** Înregistrează motivul respingerii fiecărei înregistrări invalide (`error_code`), pentru diagnostic.

### MUST NOT

* **C-8.** Nu suprascrie un preț acceptat cu unul mai vechi sau invalid; o sincronizare eșuată nu șterge date (FR-11).
* **C-9.** Nu trimite cereri spre furnizor de la două procese pentru același lot în același timp.

---

## 3. Ținte de calitate

| ID | Măsură | Țintă | Condiție |
| :--- | :--- | :--- | :--- |
| CQ-1 | Durata unui ciclu complet (57 de loturi) | ≤ 3 minute pentru 95% dintre cicluri | Ore de piață; furnizorul răspunde în ≤ 1 s pe lot |
| CQ-2 | Simboluri cu `provider_time` mai vechi de 20 min | ≤ 1% din simboluri active | Furnizorul funcțional |
| CQ-3 | Timpul până la reluarea unui lot după oprirea Collector-ului | ≤ 60 s (lease de 30 s + interogare la 15 s) | O instanță Collector rămasă sau repornită |
| CQ-4 | Cereri spre furnizor | ≤ 57 cereri la 5 minute (~0.19 cereri/s) + cereri la cerere | Independent de numărul de Utilizatori |

**Ipoteză de verificat:** planul furnizorului permite loturi de 100 de simboluri și cel puțin 20 de cereri pe minut.

---

## 4. Container View (detaliat pentru funcționalitate) și contracte

```mermaid
flowchart TB
    provider["Market Data Provider<br/>[Sistem extern]"]
    subgraph system["Personal Investment Dashboard — colectarea datelor"]
        sched["Scheduler<br/>[în Collector]<br/>Creează lucrul la fiecare 5 min"]
        collectorA["Market Data Collector — instanța A<br/>[Proces în fundal]<br/>Preia loturi, validează, salvează"]
        collectorB["Market Data Collector — instanța B<br/>[Proces în fundal, rezervă]"]
        app["Dashboard Application<br/>[API server]"]
        db[("Market Data Store — lider<br/>stock, latest_price, sync_run")]
        redis[("Redis<br/>price:v1:*")]
    end

    sched -->|"Programează 57 de loturi (UPDATE sync_run)"| db
    collectorA -->|"Preia lotul cu lease (UPDATE ... SKIP LOCKED)"| db
    collectorB -->|"Preia loturi libere sau expirate"| db
    collectorA -->|"GET quotes?symbols=... (HTTPS, cheia API)"| provider
    collectorA -->|"Commit: prețuri acceptate + progres"| db
    collectorA -->|"DEL price:v1:{SYMBOL} după commit"| redis
    app -->|"Cere sincronizare la cerere pentru un lot"| db
```

### 4.1 Date stocate

`sync_run` (din Lab 5), extins cu câmpurile de lease:

| Câmp | Sens | Exemplu |
| :--- | :--- | :--- |
| `sync_key` | Lotul (cheie primară) | `quotes:batch-07` |
| `dataset` | Setul de date | `latest_price` |
| `symbols` | Simbolurile lotului | `{AAPL, ABBV, ...}` (100) |
| `status` | `idle`, `due`, `running`, `succeeded`, `failed` | `running` |
| `lease_owner` | Instanța care deține lotul | `collector-a-7f2c` |
| `lease_until` | Expirarea lease-ului | `2026-12-02T14:46:30Z` |
| `attempt` | Numărul încercării curente | `2` |
| `last_provider_time` | Cel mai nou `provider_time` acceptat în lot | `2026-12-02T14:30:00Z` |
| `next_allowed_at` | Nu se cere furnizorul înainte (după `429`) | `2026-12-02T14:47:00Z` |
| `error_code` | Ultima eroare | `provider_timeout` / `null` |

**Reguli de corectitudine:**

1. **Un singur deținător:** un lot este preluat doar dacă `status = 'due'` sau `lease_until < now()`. Preluarea este o actualizare atomică cu `FOR UPDATE SKIP LOCKED`, iar două instanțe nu pot primi același lot.
2. **Monotonie:** scrierea prețului folosește `INSERT ... ON CONFLICT (symbol) DO UPDATE ... WHERE latest_price.provider_time < EXCLUDED.provider_time`. O valoare mai veche (o reîncercare întârziată sau un răspuns repetat) nu schimbă nimic.
3. **Atomicitate:** prețurile lotului și `status = 'succeeded'` se salvează în aceeași tranzacție, condiționată de `lease_owner = me`. Dacă lease-ul a fost preluat de altă instanță, commit-ul nu schimbă progresul.

### 4.2 Contracte

* **Furnizor:** `GET /quotes?symbols=AAPL,ABBV,...` → listă de `{symbol, price, currency, timestamp}`. Erori: `429` cu `Retry-After`, `5xx`, timeout (termen 5 s).
* **Dashboard → Collector (la cerere):** marchează lotul simbolului ca `due` cu prioritate. Dacă lotul rulează deja, cererea se alătură lui (C-4). Dashboard-ul așteaptă cel mult 1.5 s.
* **Invalidarea cache-ului:** după commit, `DEL price:v1:{SYMBOL}` pentru simbolurile schimbate. Dacă `DEL` eșuează, TTL-ul de 60 s limitează vechimea copiei.

---

## 5. Secvențe

### 5.1 Calea normală

```mermaid
sequenceDiagram
    autonumber
    participant Sched as Scheduler
    participant Col as Collector A
    participant DB as Market Data Store (lider)
    participant Prov as Market Data Provider
    participant Redis

    Sched->>DB: UPDATE sync_run SET status='due' (57 loturi)
    Col->>DB: Preia un lot: status='running', lease_owner=A, lease_until=now+30s
    DB-->>Col: quotes:batch-07, 100 simboluri, last_provider_time 14:25
    Col->>Prov: GET quotes (100 simboluri), termen 5 s
    Prov-->>Col: 100 înregistrări, provider_time 14:30
    Col->>Col: Validează: simbol cunoscut, preț > 0, USD, mai nou
    Col->>DB: BEGIN, upsert prețuri valide (doar dacă mai noi),<br/>UPDATE sync_run succeeded WHERE lease_owner=A, COMMIT
    DB-->>Col: Commit confirmat
    Note over Col,DB: Punct de succes: commit-ul tranzacției
    Col->>Redis: DEL price:v1:* pentru simbolurile schimbate
```

### 5.2 Defectare și recuperare: oprirea procesului în mijlocul lotului

```mermaid
sequenceDiagram
    autonumber
    participant ColA as Collector A
    participant ColB as Collector B
    participant DB as Market Data Store (lider)
    participant Prov as Market Data Provider

    ColA->>DB: Preia quotes:batch-07, lease_until=14:46:30
    ColA->>Prov: GET quotes
    Prov-->>ColA: Răspuns
    Note over ColA: Procesul se oprește înainte de COMMIT
    Note over DB: Nimic salvat: prețurile vechi rămân (C-8)
    ColB->>DB: La 14:46:45 caută loturi due sau cu lease expirat
    DB-->>ColB: quotes:batch-07 (lease expirat), attempt=2
    ColB->>Prov: GET quotes (din nou)
    alt Furnizorul răspunde
        Prov-->>ColB: 100 înregistrări
        ColB->>DB: COMMIT prețuri + succeeded (lease_owner=B)
    else 429 Too Many Requests
        Prov-->>ColB: 429, Retry-After 60
        ColB->>DB: status='due', next_allowed_at=now+60s, error_code='rate_limited'
        Note over ColB,DB: Datele vechi rămân, Dashboard le marchează după vârstă
    end
```

Dacă Collector A revine după ce lease-ul a trecut la B, commit-ul lui este condiționat de `lease_owner = A` și nu schimbă progresul. Chiar dacă upsert-ul prețurilor ar trece, regula de monotonie păstrează doar valorile mai noi.

---

## 6. Soluții și decizie

| Criteriu | A. Lease-uri în tabelul `sync_run` (bază de date existentă) | B. Coadă de mesaje (un mesaj per lot, de exemplu RabbitMQ) |
| :--- | :--- | :--- |
| Cum funcționează | Instanțele preiau rânduri `due`/expirate cu `SKIP LOCKED`; progresul și datele se salvează în aceeași tranzacție | Scheduler-ul publică 57 de mesaje; un consumer confirmă (`ack`) mesajul după commit; la oprire, mesajul se livrează din nou |
| Un singur deținător (C-4, C-9) | Garantat de blocarea rândului și de lease | Un mesaj la un consumer, dar o relivrare după timeout poate rula în paralel cu un consumer lent |
| Reluare (CQ-3) | ≤ 60 s, controlată de durata lease-ului | Imediat ce conexiunea consumer-ului cade |
| Cereri la cerere și `next_allowed_at` | O simplă actualizare a rândului | Necesită mesaje cu întârziere sau o coadă separată de prioritate |
| Cost | Fără infrastructură nouă; interogări la 15 s | Un broker în plus de operat, monitorizat și securizat |
| Riscuri | Ceasuri diferite între instanțe; lease prea scurt pentru un furnizor lent | Duplicate la relivrare; starea lotului e împărțită între broker și baza de date |

### ADR-002: coordonarea sincronizării prin lease-uri în baza de date

| Câmp | Înregistrare |
| :--- | :--- |
| Stare | Propus |
| Context | 57 de loturi la 5 minute (~0.19 loturi/s), două instanțe Collector, cereri la cerere și pauze după `429`. |
| Decizie | **Alegem A**: lease-uri în `sync_run`. |
| Motivul decisiv | Progresul lotului, datele acceptate și deținătorul lotului sunt în aceeași bază de date, deci se pot salva în aceeași tranzacție; volumul este mic pentru un broker. |
| Alternativă | B: coadă de mesaje, potrivită dacă numărul de loturi sau de consumeri independenți crește mult. |
| Consecință negativă | Recuperarea așteaptă expirarea lease-ului (până la ~60 s), iar instanțele interoghează baza de date periodic; folosim ceasul bazei de date (`now()`), nu al instanțelor. |

---

## 7. Pregătirea implementării, riscuri și întrebări

**Pași de implementare și verificări**

1. Migrare: câmpurile `lease_owner`, `lease_until`, `attempt` și indexul pe (`status`, `lease_until`).
2. Preluarea lotului cu `FOR UPDATE SKIP LOCKED` și upsert-ul monoton al prețurilor.
3. Test: oprirea forțată a Collector-ului după cererea spre furnizor. Lotul trebuie reluat în ≤ 60 s, fără prețuri mai vechi salvate.
4. Test: furnizorul simulat răspunde `429 Retry-After: 60`. Nicio cerere nu pleacă înainte de `next_allowed_at`.
5. Metrici: vârsta celui mai vechi `provider_time`, loturi `running` cu lease expirat, durata ciclului.

| Risc | Efect | Răspuns | Responsabil |
| :--- | :--- | :--- | :--- |
| Furnizorul răspunde mai lent decât lease-ul de 30 s | Două instanțe cer același lot | Termen 5 s pe cerere, lease 30 s; reînnoirea lease-ului la fiecare pas | Inginerul Collector |
| Cota furnizorului este mai mică decât presupusă | Ciclul depășește 5 minute; CQ-2 nu se îndeplinește | Loturile populare primele; alertă la ciclu > 4 min | Inginerul Collector |
| `DEL` în Redis eșuează după commit | O copie veche rămâne până la 60 s | TTL 60 s limitează efectul; vechimea se calculează după `providerTime` | Inginerul backend |

| Întrebare deschisă | Acțiune următoare | Responsabil | Când este necesar răspunsul |
| :--- | :--- | :--- | :--- |
| Câte simboluri acceptă furnizorul pe cerere? | Test pe planul ales | Inginerul Collector | **Înainte de acceptarea RFC** (decide numărul de loturi) |
| Rulăm două instanțe Collector permanent sau una cu repornire automată? | Comparăm costul cu ținta CQ-3 | Inginerul de platformă | Înainte de lansare |
