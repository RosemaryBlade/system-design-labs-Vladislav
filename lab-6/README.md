# Lab 6: Documentele de proiectare ale Dashboard-ului

Acest laborator aplică metoda din [Lecția 10](../lectures/lecture-10-engineering-design-documents-rfcs-and-adrs-ro.md) la **Personal Investment Dashboard**, pe baza deciziilor din Laboratoarele 1–5.

| Ce se predă | Unde |
| :--- | :--- |
| 1. Documentul de proiectare a întregului sistem (nivel înalt) | [`SYSTEM-DESIGN.md`](./SYSTEM-DESIGN.md) |
| 2. Documentul de proiectare a unei funcționalități (nivel mediu): colectarea datelor de piață cu validare, progres salvat și reluare după repornire | [`FEATURE-DESIGN.md`](./FEATURE-DESIGN.md) |

## Corespondența cu cerințele laboratorului

| Cerință | Secțiune |
| :--- | :--- |
| Problema și domeniul de aplicare | `SYSTEM-DESIGN.md` §1 |
| Cerințe funcționale `MUST` / `SHOULD` / `MUST NOT` | `SYSTEM-DESIGN.md` §2 |
| Calitate și volum de lucru (măsură, țintă, condiție, ipoteze) | `SYSTEM-DESIGN.md` §3 |
| System View, Container View de ansamblu, înregistrări de referință | `SYSTEM-DESIGN.md` §4 |
| O călătorie a Utilizatorului, punctul de succes, defectarea unei dependențe | `SYSTEM-DESIGN.md` §5 |
| Două aranjamente ale sistemului, decizia, motivul și o consecință negativă (ADR-001) | `SYSTEM-DESIGN.md` §6 |
| Riscuri și întrebări deschise, cu responsabil, acțiune și termen | `SYSTEM-DESIGN.md` §7 |
| De ce funcționalitatea necesită nivel mediu | `FEATURE-DESIGN.md` §1 |
| Interacțiuni între aplicații, stocări și furnizorul extern | `FEATURE-DESIGN.md` §4 |
| Date stocate și reguli de corectitudine (un deținător, monotonie, atomicitate) | `FEATURE-DESIGN.md` §4.1 |
| Calea normală și calea de defectare și recuperare | `FEATURE-DESIGN.md` §5 |
| Două soluții viabile și decizia (ADR-002) | `FEATURE-DESIGN.md` §6 |

## Decizii păstrate din laboratoarele anterioare

* p95 ≤ 2 s; preț actual ≤ 15 min, „întârziat” între 15 și 20 min, indisponibil peste 20 min (Lab 2).
* Containerele din Lab 3, scalarea cu 4 instanțe, replici și Redis din Lab 4.
* Entitățile `latest_price` și `sync_run` și API-ul `/v1` din Lab 5.

## Listă de verificare

- [x] Ambele documente sunt scrise în Markdown, cu diagramele ca blocuri Mermaid.
- [x] Fiecare decizie are o alternativă comparată la același nivel de detaliu.
- [x] Numele containerelor și înregistrărilor sunt aceleași în ambele documente și în Laboratoarele 3–5.
- [x] Fiecare risc și fiecare întrebare deschisă are un responsabil și o acțiune următoare.
