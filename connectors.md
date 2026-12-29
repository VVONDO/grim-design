# connectors.md — ce are voie AI-ul să atingă

| Unealtă | Acces | Ce are voie | Ce NU are voie niciodată |
|---|---|---|---|
| Folderul acesta (repo) | read-write | să scrie ecrane, review-uri, fișiere .md | să șteargă fișierele din `skills/` fără să întrebe |
| Shopify: produse, colecții | **read-only** (azi) | să citească titluri, prețuri, poze | să schimbe prețuri, status sau să publice ceva |
| Shopify: stoc | **read-write** (din 2026-12-29) | să citească stocul; să îl modifice (ex. la retururi), după „da”-ul lui Vlad pentru fiecare | să schimbe stocul fără „da” |
| Comenzi (Shopify, xConnector, SmartBill) | **read-write** (din 2026-12-29) | să citească comenzile; să accepte comenzi, să genereze AWB și facturi, să facă storno, după „da”-ul lui Vlad pentru fiecare | să facă ceva din astea fără „da” |
| Clienți | **read-write** (din 2026-12-29) | să citească datele de care are nevoie pentru comenzi, retururi și mesaje; să propună răspunsuri, trimise doar după „da”-ul lui Vlad | să pună date de clienți în repo sau în alte unelte (mulți sunt minori) |
| Plăți (Shopify, Stripe) | **read-write** (din 2026-12-29) | să citească încasările și comisioanele; să dea banii înapoi la un retur, după „da”-ul lui Vlad pentru fiecare | să miște bani fără „da” |
| Shopify: reduceri | **never** | — | să creeze coduri de reducere |
| Site-ul public grimxo.com | read-only | să citească paginile ca să le analizeze | — |
| Instagram / TikTok @grim.ro | **never** | — | să posteze, să răspundă, să trimită mesaje |
| Figma | nefolosit încă | — | — |

Regula: orice nu se poate anula stă în coloana „never”. Excepție, din 2026-12-29: comenzi, clienți și plăți, unde se face doar cu „da” pentru fiecare acțiune.
Când trecem Shopify produse pe read-write, schimbăm întâi rândul de aici, cu data.
