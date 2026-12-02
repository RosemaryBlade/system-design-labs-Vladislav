# Lucru individual: documentele de proiectare pentru StudySeat

Lucrul individual aplică aceeași metodă ca [Lab 6](../lab-6/README.md) ([Lecția 10](../lectures/lecture-10-engineering-design-documents-rfcs-and-adrs-ro.md)) pe o altă temă: **StudySeat**, sistemul de rezervare a locurilor din sălile de lectură ale bibliotecii universitare.

**De ce această temă:** are o parte interesată clară (Studenții în sesiune), doi actori și două sisteme externe (Identity Provider universitar, serviciu de e-mail), o citire importantă (harta locurilor), un flux care modifică starea (rezervarea), date persistente și cazuri reale de defectare (răspuns pierdut, proces oprit, e-mail indisponibil).

| Ce se predă | Unde |
| :--- | :--- |
| 1. Documentul de proiectare a întregului sistem (nivel înalt) | [`SYSTEM-DESIGN.md`](./SYSTEM-DESIGN.md) |
| 2. Documentul unei funcționalități (nivel mediu): crearea rezervării cu protecție la suprapunere, repetări sigure și eliberarea locurilor nepreluate | [`FEATURE-DESIGN.md`](./FEATURE-DESIGN.md) |

## Corespondența cu cerințele

| Cerință | Secțiune |
| :--- | :--- |
| Problema, actorii, obiectivele, non-obiectivele, constrângerile | `SYSTEM-DESIGN.md` §1 |
| Cerințe `MUST` / `SHOULD` / `MUST NOT` | `SYSTEM-DESIGN.md` §2 |
| Volum estimat și ținte (măsură, țintă, condiție, ipoteze) | `SYSTEM-DESIGN.md` §3 |
| System View, Container View, înregistrări de referință | `SYSTEM-DESIGN.md` §4 |
| Călătoria Studentului, punctul de succes, defectări | `SYSTEM-DESIGN.md` §5 |
| Două aranjamente și decizia (ADR-001) | `SYSTEM-DESIGN.md` §6 |
| Riscuri și întrebări deschise | `SYSTEM-DESIGN.md` §7 |
| De ce funcționalitatea necesită nivel mediu | `FEATURE-DESIGN.md` §1 |
| Interacțiuni între aplicații, bază de date și serviciul extern | `FEATURE-DESIGN.md` §4 |
| Date stocate și reguli de corectitudine și acces | `FEATURE-DESIGN.md` §4.1–4.2 |
| Calea normală și calea de defectare și recuperare | `FEATURE-DESIGN.md` §5 |
| Două soluții viabile și decizia (ADR-002) | `FEATURE-DESIGN.md` §6 |

## Listă de verificare

- [x] Diagramele sunt blocuri Mermaid în documente.
- [x] Numele (Booking API, Booking Worker, Booking Database, `reservation_slot`, `outbox`) sunt aceleași în ambele documente.
- [x] Fiecare decizie are o alternativă comparată, un motiv decisiv și o consecință negativă.
- [x] Riscurile și întrebările au responsabil, acțiune următoare și termen.
