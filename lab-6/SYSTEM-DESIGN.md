# Personal Investment Dashboard — Document de proiectare a sistemului

| Câmp | Valoare |
| :--- | :--- |
| Tip document | Propunere pentru întregul sistem (nivel înalt) |
| Autor | Cojocari Vladislav, TI-241 |
| Stare | Propus, pentru revizuire |
| Cititori | Product Owner, echipa de inginerie |
| Surse | Laboratoarele 1–5 din acest fork; [Lecția 10](../lectures/lecture-10-engineering-design-documents-rfcs-and-adrs-ro.md) |
| Document conex | [`FEATURE-DESIGN.md`](./FEATURE-DESIGN.md) — colectarea datelor de piață |

---

## 1. Problema și domeniul de aplicare

**Investitorii Individuali** urmăresc piața în mai multe aplicații separate. **Personal Investment Dashboard** le arată într-o singură interfață Stock-urile în tendințe, prețurile întârziate cu 15 minute, istoricul zilnic și un Watchlist privat. **Dashboard-ul trebuie să afișeze un preț doar dacă poate spune cât de vechi este**: peste 20 de minute de la momentul furnizorului, prețul nu se mai afișează ca actual (Lab 2).

**Actori și sisteme externe**

| Nume | Tip | Rol |
| :--- | :--- | :--- |
| Utilizator autentificat (Investitor Individual) | Actor uman | Răsfoiește, filtrează, caută Stock-uri, citește prețuri și istoric, administrează Watchlist-ul |
| Market Data Provider | Sistem extern | Furnizează prețuri întârziate cu 15 minute, istoric și indici; are cote de cereri, poate returna date invalide sau poate fi indisponibil |
| Identity Provider (OIDC) | Sistem extern | Autentifică Utilizatorul și emite token-uri JWT; Dashboard-ul verifică semnătura cu JWKS |

**Obiective (v1)**

1. Overview de piață pe regiuni, Stock-uri în tendințe, filtrare și căutare după nume sau simbol.
2. Detaliile unui Stock, cel mai recent preț acceptat și istoricul zilnic pe cel mult 366 de zile.
3. Watchlist privat de cel mult 50 de Stock-uri, păstrat între sesiuni.
4. Date de piață colectate și validate de server, cu reguli clare de actualitate.

**Non-obiective (v1)**

* Tranzacționarea, plasarea ordinelor sau integrarea cu un broker.
* Prețuri în timp real (sub întârzierea de 15 minute a furnizorului).
* Recomandări de investiții, raportare fiscală, mai multe valute, criptomonede.
* Valoarea portofoliului și alertele de preț (DASH-2, DASH-4 din Lab 1) sunt amânate după v1.

**Constrângeri principale**

* Furnizorul are o întârziere de 15 minute și o cotă de cereri; cheia lui API rămâne doar pe server.
* Piața SUA: 5,613 Stock-uri (Lab 2), ore de piață Luni–Vineri 09:30–16:00 ET.
* Identitatea Utilizatorului vine doar din token (`sub`); nu există un tabel local de Utilizatori.

---

## 2. Cerințe funcționale

Termenii `MUST`, `SHOULD`, `MUST NOT` au sensul din [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119.html).

### MUST

* **FR-1.** Afișează Overview-ul pieței (`GET /v1/market/overview`), Stock-urile în tendințe și lista filtrabilă cu căutare și paginare prin cursor.
* **FR-2.** Returnează cel mai recent preț **acceptat** al unui Stock împreună cu `providerTime`; prețul cu vechime între 15 și 20 de minute este marcat `delayed: true`.
* **FR-3.** Returnează `503 price_unavailable` dacă nu există un preț acceptat cu vechime de cel mult 20 de minute.
* **FR-4.** Permite Utilizatorului să citească, să adauge și să elimine Stock-uri din Watchlist-ul propriu, cu limita de 50 (`409 watchlist_full`).
* **FR-5.** Arată o modificare reușită a Watchlist-ului la următoarea citire a aceluiași Utilizator (Read-Your-Writes).
* **FR-6.** Salvează date de piață doar după validare (simbol cunoscut, preț > 0, `provider_time` mai nou decât cel salvat).

### SHOULD

* **FR-7.** Răspunde din cache (L1 sau Redis) pentru prețuri și Overview, ca să nu suprasolicite baza de date. Dacă Redis este indisponibil, citirea continuă din replică, cu limită de concurență.
* **FR-8.** Repetarea adăugării aceluiași Stock în Watchlist întoarce `200` fără duplicat.

### MUST NOT

* **FR-9.** Cererile Utilizatorilor nu apelează direct Market Data Provider.
* **FR-10.** Un Utilizator nu citește și nu modifică Watchlist-ul altui Utilizator (proprietarul vine doar din token).
* **FR-11.** O sincronizare eșuată nu șterge și nu suprascrie prețurile acceptate anterior.

---

## 3. Calitate și volum de lucru

| ID | Măsură | Țintă | Condiție de funcționare |
| :--- | :--- | :--- | :--- |
| QR-1 | Latența citirilor, de la primirea cererii HTTP până la primul octet | p95 ≤ 2 s; la termen, `503` rapid | 792 RPS stabil, 987 RPS la deschiderea pieței (3,000 Utilizatori concurenți) |
| QR-2 | Vechimea prețului afișat (`now - provider_time`) | ≤ 15 min normal; 15–20 min „întârziat”; > 20 min indisponibil | Furnizorul funcționează cu întârzierea lui obișnuită |
| QR-3 | Disponibilitate (pagini principale fără 5xx) | 99.9% în orele de piață (~8.6 min/lună); 99.0% în rest | Lună de 30 de zile, ~143 ore de piață |
| QR-4 | Consistența Watchlist-ului | Read-Your-Writes pentru același Utilizator | Imediat după un commit reușit |
| QR-5 | Rezistența la pierderea unei instanțe | Ținta de 720 RPS pentru prețuri rămâne acoperită | 4 instanțe × 250 RPS; una oprită |

**Volum (Lab 2, 3,000 Utilizatori):** citiri de preț 600 RPS, Overview 70, filtre 75, Watchlist 30, căutare 15, istoric 2 RPS. Stocare: ~3.31 GB pentru istoricul pe un an.

**Ipoteze care trebuie confirmate:** 3,000 Utilizatori concurenți la lansare; o instanță susține 250 RPS de citiri de preț (măsurătoare de făcut); furnizorul acceptă loturi de 100 de simboluri pe cerere.

---

## 4. Arhitectură

### 4.1 System View (C4 System Context)

```mermaid
flowchart TB
    user["Utilizator autentificat<br/>[Persoană]<br/>Răsfoiește Stock-uri, citește prețuri,<br/>administrează Watchlist-ul privat"]
    dashboard["Personal Investment Dashboard<br/>[Sistem software]<br/>Date de piață întârziate, validate<br/>și Watchlist privat"]
    provider["Market Data Provider<br/>[Sistem extern]<br/>Prețuri întârziate, istoric, indici;<br/>cote de cereri, poate eșua"]
    idp["Identity Provider<br/>[Sistem extern]<br/>Autentificare OIDC, token-uri JWT"]

    user -->|"Folosește prin browser (HTTPS)"| dashboard
    user -->|"Se autentifică (OIDC)"| idp
    dashboard -->|"Verifică token-urile (JWKS)"| idp
    dashboard -->|"Cere date cu cheia API a serverului (HTTPS)"| provider
```

### 4.2 Container View de ansamblu

```mermaid
flowchart TB
    user["Utilizator<br/>[Persoană]"]
    idp["Identity Provider<br/>[Sistem extern]"]
    provider["Market Data Provider<br/>[Sistem extern]"]

    subgraph system["Personal Investment Dashboard"]
        web["Web App<br/>[SPA în browser]<br/>Interfața, fără date sau chei secrete"]
        lb["Load Balancer L7<br/>[Ingress]<br/>TLS, rutare, round robin, 503 rapid"]
        app["Dashboard Application × 4<br/>[API server, fără stare]<br/>Verifică token-ul, validează,<br/>aplică regula 15/20 min, cache L1"]
        redis[("Redis<br/>[Cache comun L2]<br/>price:v1:*, overview:v1:*")]
        marketdb[("Market Data Store<br/>[PostgreSQL: lider + replici]<br/>stock, latest_price, daily_price,<br/>market_index, sync_run")]
        watchdb[("Watchlist Store<br/>[PostgreSQL: un lider]<br/>watchlist, watchlist_item")]
        collector["Market Data Collector<br/>[Proces în fundal]<br/>Sincronizează, validează, salvează"]
    end

    user -->|"HTTPS"| web
    web -->|"API JSON + Bearer"| lb
    lb -->|"HTTP"| app
    app -->|"JWKS"| idp
    app -->|"Citește copii (GET/SET EX 60)"| redis
    app -->|"Citește date acceptate (replici)"| marketdb
    app -->|"Citește și scrie (lider)"| watchdb
    app -->|"Cere sincronizare cu termen 1.5 s"| collector
    collector -->|"Loturi de 100 de simboluri (HTTPS)"| provider
    collector -->|"Salvează date acceptate + progres (lider)"| marketdb
```

| Container | Responsabilitate | De ce există |
| :--- | :--- | :--- |
| Web App | Afișează datele; trimite token-ul Bearer | Separă interfața de API; nu deține date |
| Load Balancer L7 | Termină TLS, distribuie cererile, scoate instanțele nepregătite | 4 instanțe pentru 720 RPS cu N+1 (Lab 4) |
| Dashboard Application | Singurul punct de intrare pentru Utilizatori; reguli de acces, validare și actualitate | Citirile nu ating furnizorul (FR-9) |
| Redis | Copii comune pentru preț și Overview, TTL 60 s | Elimină interogările repetate la 600 RPS |
| Market Data Store | Sursa durabilă a datelor de piață acceptate | Un singur loc pentru `provider_time` și progresul sincronizării |
| Watchlist Store | Sursa durabilă a datelor private | Alt model de acces: scrieri ale Utilizatorilor, Read-Your-Writes |
| Market Data Collector | Singurul container care vorbește cu furnizorul | Respectă cota furnizorului și validează înainte de salvare |

### 4.3 Înregistrările care stabilesc starea importantă

| Fapt | Înregistrare de referință | Copii (nu stabilesc adevărul) |
| :--- | :--- | :--- |
| Ultimul preț acceptat și vechimea lui | `latest_price` (`price`, `provider_time`, `accepted_at`) pe liderul Market Data Store | Replici, Redis `price:v1:{SYMBOL}`, L1 |
| Istoricul zilnic | `daily_price` (`symbol`, `trade_date`) | Replici |
| Progresul sincronizării și următoarea încercare permisă | `sync_run` (`sync_key`, `status`, `last_provider_time`, `next_allowed_at`) | — |
| Conținutul Watchlist-ului | `watchlist` + `watchlist_item` pe liderul Watchlist Store | — (nu se pune în cache) |
| Identitatea Utilizatorului | Claim-ul `sub` din token-ul Identity Provider | — |

---

## 5. Fluxul principal și defecțiunile

**Călătoria Utilizatorului:** deschide pagina unui Stock și îl adaugă în Watchlist.

```mermaid
sequenceDiagram
    autonumber
    actor User as Utilizator
    participant Dash as Personal Investment Dashboard
    participant IdP as Identity Provider

    User->>IdP: Se autentifică
    IdP-->>User: Token de acces (JWT)
    User->>Dash: GET /v1/stocks/AAPL/price (Bearer)
    alt Preț acceptat cu vechime ≤ 20 min
        Dash-->>User: 200 price, providerTime, delayed
    else Niciun preț acceptabil și furnizorul nu răspunde în termen
        Dash-->>User: 503 price_unavailable (pagina rămâne utilizabilă)
    end
    User->>Dash: POST /v1/me/watchlist/items {symbol: AAPL}
    alt Commit în Watchlist Store
        Dash-->>User: 201 element adăugat
        Note over User,Dash: Punct de succes: commit-ul elementului
    else Watchlist Store indisponibil
        Dash-->>User: 503 storage_unavailable, lista nu s-a schimbat
    end
```

* **Punctul de succes** al adăugării este commit-ul rândului `watchlist_item` pe lider. Abia după el se răspunde `201`.
* **Defectarea furnizorului:** Utilizatorul vede ultimul preț acceptat marcat „întârziat” cât timp vechimea este ≤ 20 de minute, apoi `503 price_unavailable`. Watchlist-ul și catalogul rămân funcționale, pentru că nu depind de furnizor.
* **Defectarea Redis:** citirile merg la replică, mai lent, dar corect. Ținta QR-1 se verifică în acest caz la testele de încărcare.
* **Răspuns pierdut la adăugare:** clientul repetă `POST`; repetarea întoarce `200` fără duplicat (FR-8).

---

## 6. Soluții și decizie

Ambele soluții trebuie să îndeplinească FR-1…FR-11 și QR-1…QR-5.

| Criteriu | A. Collector separat + date acceptate stocate | B. Citire la cerere din furnizor prin cache comun |
| :--- | :--- | :--- |
| Cum produce rezultatul | Collector-ul aduce loturi la 5 minute, validează și salvează; Dashboard citește doar date stocate | Dashboard Application cere furnizorul la un cache miss și pune rezultatul în Redis (TTL 60 s); nu există date stocate, doar copii |
| Latența (QR-1) | Citiri locale din cache/replică; independentă de furnizor | Un miss așteaptă furnizorul (sute de ms – secunde); depășiri ale termenului la vârf |
| Actualitate (QR-2) | `provider_time` salvat stabilește vechimea; regula 15/20 min se aplică la citire | Vechimea se cunoaște doar cât timp există copia în Redis; după expirare nu rămâne nicio valoare de rezervă |
| Cota furnizorului | ~57 de cereri la 5 minute (5,613 / 100), independent de numărul de Utilizatori | Crește cu traficul: la 30,000 Utilizatori, până la 6,000 RPS de prețuri pot produce miss-uri spre furnizor |
| Disponibilitate (QR-3) | La căderea furnizorului rămân date acceptate până la 20 min | La căderea furnizorului, orice miss devine `503` |
| Cost și complexitate | Un proces în plus, tabelul `sync_run`, validare și reluare | Mai puține componente; fără istoric propriu (istoricul ar trebui cerut de fiecare dată) |

### ADR-001: date de piață colectate de un proces separat

| Câmp | Înregistrare |
| :--- | :--- |
| Stare | Propus |
| Context | Citirile de preț (600 RPS) trebuie să fie rapide, iar furnizorul are cotă și poate cădea. |
| Decizie | **Alegem A**: Market Data Collector separat, iar Dashboard-ul citește doar date acceptate stocate. |
| Motivul decisiv | Numărul de cereri spre furnizor nu mai depinde de numărul de Utilizatori, iar ultimul preț acceptat rămâne disponibil când furnizorul cade. |
| Alternativă respinsă | B: citire la cerere prin cache comun. |
| Consecință negativă | Operăm un proces în plus, cu reluare după defectare, iar prețul poate avea până la 5 minute în plus față de întârzierea furnizorului (ciclul de sincronizare). |

---

## 7. Riscuri și întrebări deschise

| Risc | Efect | Răspuns | Responsabil | Acțiune următoare |
| :--- | :--- | :--- | :--- | :--- |
| Collector-ul se oprește în mijlocul unui ciclu | Prețurile îmbătrânesc; după 20 min apare `503` | Progres salvat în `sync_run`, lease cu expirare, reluare automată ([`FEATURE-DESIGN.md`](./FEATURE-DESIGN.md)) | Inginerul Collector | Test: oprirea procesului în mijlocul unui lot |
| Furnizorul răspunde `429` la deschiderea pieței | Ciclul nu se termină în 5 minute | Respectăm `Retry-After`; ordonăm loturile după popularitate | Inginerul Collector | Măsurarea cotei reale a planului ales |
| Întârzierea replicilor | Un preț nou apare mai târziu la citire | Vechimea se calculează după `provider_time`; întârzierea replicii doar o adaugă | Inginerul de baze de date | Alertă la lag peste 30 s |
| Redis indisponibil la vârf | Toate citirile ajung la replici | Limită de concurență spre replici; `503` rapid la termen | Inginerul backend | Test de încărcare cu Redis oprit |

| Întrebare deschisă | Acțiune următoare | Responsabil | Când este necesar răspunsul |
| :--- | :--- | :--- | :--- |
| Care este cota exactă a furnizorului ales (cereri/minut, simboluri/cerere)? | Alegerea planului și test pe mediul de probă | Product Owner + inginerul Collector | **Înainte de acceptarea proiectării** (decide durata ciclului) |
| Câți Utilizatori concurenți sunt la lansare? | Estimare din lista de așteptare și testare la 987 RPS | Product Owner | Înainte de stabilirea numărului de instanțe |
| Afișăm Overview-ul cu indici non-SUA (DAX, FTSE) în v1? | Verificarea licenței datelor | Responsabilul de conformitate | Înainte de configurarea seturilor de date în Collector |
| Cât timp păstrăm `sync_run` vechi? | Stabilirea nevoii de audit | Inginerul Collector | Poate fi stabilit în implementare |
