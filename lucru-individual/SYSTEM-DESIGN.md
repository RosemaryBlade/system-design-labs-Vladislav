# StudySeat — Document de proiectare a sistemului

| Câmp | Valoare |
| :--- | :--- |
| Tip document | Propunere pentru întregul sistem (nivel înalt) |
| Autor | Cojocari Vladislav, TI-241 |
| Stare | Propus, pentru revizuire |
| Cititori | Directorul bibliotecii (Product Owner), echipa de inginerie |
| Metodă | [Lecția 10](../lectures/lecture-10-engineering-design-documents-rfcs-and-adrs-ro.md), aceeași structură ca [Lab 6](../lab-6/SYSTEM-DESIGN.md) |
| Document conex | [`FEATURE-DESIGN.md`](./FEATURE-DESIGN.md): crearea rezervării și eliberarea locurilor nepreluate |

---

## 1. Problema și domeniul de aplicare

În sesiunea de examene, sălile de lectură ale bibliotecii universitare sunt pline. Studenții vin degeaba, iar locurile „ținute” cu o geantă rămân goale ore întregi. **StudySeat** le permite **Studenților** să rezerve un loc concret într-o sală pentru intervale de o oră și să își confirme prezența la sosire. **Un loc nu poate fi rezervat de doi Studenți pentru același interval**, iar un loc nepreluat în 15 minute de la început devine din nou liber.

**Actori și sisteme externe**

| Nume | Tip | Rol |
| :--- | :--- | :--- |
| Student | Actor uman | Vede locurile libere, rezervă, anulează, confirmă prezența prin codul QR al locului |
| Bibliotecar | Actor uman | Blochează locuri sau săli (curățenie, evenimente), vede ocuparea |
| Identity Provider universitar (Microsoft Entra ID / OIDC) | Sistem extern | Autentifică Studenții și Bibliotecarii; rolul vine din grupurile contului |
| Serviciu de e-mail (Microsoft Graph / SMTP) | Sistem extern | Trimite confirmări și avertizări; poate fi lent sau indisponibil |

**Obiective (v1)**

1. Harta locurilor libere pentru fiecare sală și interval (zilele următoare, 7 zile).
2. Rezervarea unui loc pentru 1–3 intervale consecutive de o oră; anularea rezervării.
3. Confirmarea prezenței (check-in) prin scanarea codului QR al locului, între −10 și +15 minute față de începutul intervalului.
4. Eliberarea automată a rezervărilor fără check-in și blocarea locurilor de către Bibliotecar.

**Non-obiective (v1)**

* Împrumutul cărților, catalogul bibliotecii, plăți sau amenzi.
* Rezervarea sălilor întregi pentru grupuri sau evenimente.
* Controlul fizic al accesului (turnicheți), senzori de ocupare.
* Aplicație mobilă nativă (v1 este o aplicație web responsive).

**Constrângeri principale**

* 4 săli de lectură, **400 de locuri**, program 08:00–20:00 → 12 intervale × 400 = **4,800 de locuri-interval pe zi**.
* Un Student are cel mult **3 ore rezervate pe zi** și cel mult o rezervare pentru același interval.
* Autentificarea folosește doar contul universitar; aplicația nu păstrează parole.

---

## 2. Cerințe funcționale

### MUST

* **FR-1.** Afișează pentru o sală și o zi starea fiecărui loc-interval: liber, rezervat, ocupat (check-in făcut), blocat.
* **FR-2.** Creează o rezervare pentru un loc și 1–3 intervale consecutive numai dacă toate sunt libere și Studentul nu depășește 3 ore pe zi; altfel răspunde `409` cu motivul.
* **FR-3.** Permite anularea unei rezervări proprii până la începutul intervalului; locul devine imediat liber.
* **FR-4.** Acceptă check-in doar de la Studentul care deține rezervarea, doar la locul rezervat și doar între −10 și +15 minute față de început.
* **FR-5.** Eliberează automat rezervările fără check-in la +15 minute și le marchează `no_show`.
* **FR-6.** Permite Bibliotecarului să blocheze un loc sau o sală pentru un interval; rezervările afectate sunt anulate, iar Studenții sunt anunțați.

### SHOULD

* **FR-7.** Trimite e-mail de confirmare la rezervare și de avertizare la eliberarea automată. Întârzierea e-mailului nu blochează rezervarea.
* **FR-8.** Repetarea aceleiași cereri de rezervare (același `Idempotency-Key`) întoarce aceeași rezervare, nu una nouă.

### MUST NOT

* **FR-9.** Doi Studenți nu pot deține simultan rezervări active pentru același loc și interval.
* **FR-10.** Un Student nu poate vedea numele altui Student; harta arată doar starea locului.
* **FR-11.** O rezervare nu poate fi eliberată de două ori, iar un e-mail de eliberare nu se trimite pentru o rezervare cu check-in făcut.

---

## 3. Calitate și volum de lucru

**Estimarea volumului (sesiunea de examene).** Universitatea are ~9,000 de studenți; presupunem că 3,000 folosesc StudySeat în sesiune.

| Operație | Calcul | Rezultat |
| :--- | :--- | :--- |
| Citiri ale hărții, regim stabil | `3,000 × 0.30 activi × 2 citiri / 60 s` | **30 RPS** |
| Vârful de la 08:00 (se deschide ziua a 7-a) | `1,500 Studenți × 4 citiri / 60 s` | **100 RPS citiri** |
| Rezervări la vârf | `1,500 × 1 rezervare / 60 s` | **25 RPS scrieri** |
| Check-in-uri la începutul unui interval | `400 locuri × 0.8 / 10 min` | **~0.5 RPS** |
| Stocare pe un an | `4,800 locuri-interval × 250 zile × ~200 B` | **~240 MB** |

| ID | Măsură | Țintă | Condiție |
| :--- | :--- | :--- | :--- |
| QR-1 | Latența creării rezervării (cerere → răspuns) | p95 ≤ 1 s | 25 RPS rezervări, 100 RPS citiri, vârful de la 08:00 |
| QR-2 | Latența hărții locurilor | p95 ≤ 500 ms | 100 RPS |
| QR-3 | Rezervări duble pentru același loc-interval | **0** | Orice încărcare, inclusiv cereri repetate și concurente |
| QR-4 | Întârzierea eliberării automate | ≤ 1 min după termenul de +15 min | Worker funcțional sau repornit |
| QR-5 | Actualitatea hărții | Starea afișată are cel mult 5 s vechime; rezervarea verifică starea curentă | Funcționare normală |
| QR-6 | Disponibilitate | 99.5% în programul bibliotecii (08:00–20:00) | Lună de 30 de zile |

**Ipoteze de confirmat:** 3,000 de utilizatori în sesiune; vârful real de la 08:00 (date din primele două săptămâni de pilot).

---

## 4. Arhitectură

### 4.1 System View (C4 System Context)

```mermaid
flowchart TB
    student["Student<br/>[Persoană]<br/>Rezervă locuri, anulează,<br/>confirmă prezența prin QR"]
    librarian["Bibliotecar<br/>[Persoană]<br/>Blochează locuri, vede ocuparea"]
    studyseat["StudySeat<br/>[Sistem software]<br/>Rezervarea locurilor din sălile de lectură"]
    idp["Identity Provider universitar<br/>[Sistem extern]<br/>Microsoft Entra ID, OIDC"]
    mail["Serviciu de e-mail<br/>[Sistem extern]<br/>Confirmări și avertizări"]

    student -->|"Folosește prin browser (HTTPS)"| studyseat
    librarian -->|"Folosește prin browser (HTTPS)"| studyseat
    student -->|"Se autentifică (OIDC)"| idp
    librarian -->|"Se autentifică (OIDC)"| idp
    studyseat -->|"Verifică token-urile (JWKS)"| idp
    studyseat -->|"Trimite e-mailuri (HTTPS)"| mail
```

### 4.2 Container View de ansamblu

```mermaid
flowchart TB
    student["Student / Bibliotecar<br/>[Persoane]"]
    idp["Identity Provider<br/>[Sistem extern]"]
    mail["Serviciu de e-mail<br/>[Sistem extern]"]

    subgraph system["StudySeat"]
        web["Web App<br/>[SPA responsive]<br/>Harta locurilor, rezervări, scanare QR"]
        api["Booking API × 2<br/>[API server, fără stare]<br/>Reguli de rezervare, acces, check-in"]
        worker["Booking Worker<br/>[Proces în fundal]<br/>Eliberări automate, trimiterea e-mailurilor"]
        db[("Booking Database<br/>[PostgreSQL, lider + replică]<br/>seat, reservation, seat_block,<br/>idempotency_key, outbox")]
    end

    student -->|"HTTPS"| web
    web -->|"API JSON + Bearer"| api
    api -->|"JWKS"| idp
    api -->|"Scrie rezervări (lider); citește harta (replică)"| db
    worker -->|"Caută termene expirate și mesaje în outbox (lider)"| db
    worker -->|"Trimite e-mail cu ID de mesaj stabil"| mail
```

| Container | Responsabilitate | De ce există |
| :--- | :--- | :--- |
| Web App | Interfața; scanează codul QR al locului cu camera | Nu deține date; aceeași aplicație pentru Studenți și Bibliotecari |
| Booking API | Singurul care modifică rezervările; aplică regulile FR-2…FR-6 | Regulile de corectitudine sunt într-un singur loc |
| Booking Worker | Eliberează rezervările fără check-in; trimite e-mailurile din outbox | Lucrul legat de timp nu depinde de o cerere a Utilizatorului |
| Booking Database | Sursa de adevăr pentru locuri, rezervări, blocări și e-mailuri de trimis | Constrângerile din baza de date garantează QR-3 |

### 4.3 Înregistrările care stabilesc starea importantă

| Fapt | Înregistrare de referință |
| :--- | :--- |
| Cine deține un loc pentru un interval | `reservation_slot` (`seat_id`, `slot_start`) cu `status = 'active'` — index unic parțial |
| Starea unei rezervări | `reservation.status`: `active` → `checked_in` / `cancelled` / `no_show` |
| Locuri indisponibile | `seat_block` (`seat_id` sau `room_id`, interval, motiv) |
| Un e-mail care trebuie trimis | Rând în `outbox`, salvat în aceeași tranzacție cu schimbarea de stare |
| Identitatea și rolul | Claim-urile `oid` și `groups` din token |

Harta afișată din replică este doar o copie. Decizia de rezervare citește liderul.

---

## 5. Fluxul principal și defecțiunile

**Călătoria Studentului:** rezervă un loc pentru 10:00–12:00 și confirmă prezența la sosire.

```mermaid
sequenceDiagram
    autonumber
    actor S as Student
    participant SS as StudySeat
    participant Mail as Serviciu de e-mail

    S->>SS: GET harta sălii A pentru azi
    SS-->>S: Locuri libere (copie de ≤ 5 s)
    S->>SS: POST /v1/reservations {seat A-17, 10:00, 2 ore} + Idempotency-Key
    alt Locul și intervalele sunt libere
        SS-->>S: 201 rezervare res_91 activă
        Note over S,SS: Punct de succes: commit-ul rezervării
        SS-)Mail: Confirmare (asincron, din outbox)
    else Locul a fost luat între timp
        SS-->>S: 409 seat_taken, harta se reîmprospătează
    end
    S->>SS: 09:58 POST /v1/reservations/res_91/check-in {qr: A-17}
    SS-->>S: 200 checked_in
```

* **Punctul de succes** al rezervării este commit-ul tranzacției care inserează rezervarea și intervalele ei. Abia apoi se răspunde `201`.
* **Defectarea serviciului de e-mail:** rezervarea reușește oricum. Mesajul rămâne în `outbox` și se trimite la revenirea serviciului. Studentul vede rezervarea în aplicație.
* **Defectarea bazei de date:** rezervarea răspunde `503`, nimic nu se salvează, iar Studentul poate repeta cu același `Idempotency-Key`.
* **Studentul nu vine:** la 10:15 Worker-ul marchează rezervarea `no_show`, eliberează ambele intervale și trimite o avertizare.

---

## 6. Soluții și decizie

| Criteriu | A. Un Booking API + PostgreSQL cu constrângeri unice | B. Blocări în Redis + scriere asincronă în baza de date |
| :--- | :--- | :--- |
| Cum previne rezervarea dublă (QR-3) | Index unic parțial pe (`seat_id`, `slot_start`) pentru rezervările active; al doilea commit eșuează | `SET seat:A-17:10:00 NX EX 30` blochează locul; rezervarea se scrie apoi în baza de date printr-o coadă |
| Latență (QR-1) | O tranzacție scurtă, ~10–30 ms la 25 RPS | Mai mică la răspuns, dar „succesul” este dat înainte de scrierea durabilă |
| Corectitudine la defectare | Commit-ul este sursa de adevăr; nu există stare intermediară | Dacă Redis sau coada pierde datele, o rezervare confirmată poate dispărea sau se poate dubla |
| Componente | API, Worker, o bază de date | API, Redis, coadă, consumer, bază de date |
| Volum suportat | 25 RPS scrieri: mult sub capacitatea unui lider PostgreSQL | Proiectat pentru mii de RPS, de care nu avem nevoie |

### ADR-001: rezervările se decid în PostgreSQL

| Câmp | Înregistrare |
| :--- | :--- |
| Stare | Propus |
| Context | Volumul de scriere este mic (25 RPS la vârf), dar o rezervare dublă este inacceptabilă (QR-3). |
| Decizie | **Alegem A**: un Booking API fără stare și un lider PostgreSQL cu constrângeri unice și outbox. |
| Motivul decisiv | Garanția „un loc — un Student” vine dintr-o singură tranzacție durabilă, nu din coordonarea mai multor sisteme. |
| Alternativă respinsă | B: blocări în Redis și scriere asincronă. |
| Consecință negativă | Liderul bazei de date este un punct unic pentru scrieri: când cade, rezervările noi primesc `503` până la failover (citirile hărții continuă din replică). |

---

## 7. Riscuri și întrebări deschise

| Risc | Efect | Răspuns | Responsabil | Acțiune următoare |
| :--- | :--- | :--- | :--- | :--- |
| Vârful de la 08:00 este mai mare decât estimarea | QR-1 depășit, `503` la rezervare | Limitare de frecvență per Student (`429`); test de încărcare la 4× | Inginerul backend | Test de încărcare înainte de pilot |
| Worker-ul este oprit | Locurile nepreluate nu se eliberează; QR-4 nu se îndeplinește | Repornire automată; selecție idempotentă a termenelor expirate | Inginerul backend | Alertă dacă cea mai veche eliberare întârzie > 2 min |
| Codul QR este fotografiat și folosit de acasă | Check-in fals | Coduri QR rotite zilnic; verificare opțională a rețelei Wi-Fi a bibliotecii | Bibliotecarul-șef + inginerul | Decizie după pilot |
| Ceasul diferit între instanțe | Fereastra de check-in este aplicată inconsecvent | Folosim ora bazei de date (`now()`), nu a instanțelor | Inginerul backend | Regulă în revizuirea codului |

| Întrebare deschisă | Acțiune următoare | Responsabil | Când este necesar răspunsul |
| :--- | :--- | :--- | :--- |
| Câte zile înainte se poate rezerva și la ce oră se deschide o zi nouă? | Discuție cu biblioteca; analiza vârfului | Directorul bibliotecii | **Înainte de acceptarea proiectării** (decide vârful QR-1) |
| Ce sancțiune primește un Student cu multe `no_show`? | Propunere de regulament | Directorul bibliotecii | Înainte de lansarea publică |
| Cât timp păstrăm istoricul rezervărilor (GDPR)? | Consultarea responsabilului de protecția datelor | Responsabilul GDPR | Înainte de lansare |
| Se poate folosi Microsoft Graph pentru e-mail cu contul aplicației? | Cerere către departamentul IT | Inginerul de platformă | Poate fi stabilit în implementare (alternativa este SMTP) |
