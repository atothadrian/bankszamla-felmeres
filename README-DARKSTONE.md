# TAS Bankszámla-elemző — DarkStone

## Fejlesztési ág
`feature/darkstone-acquisition`

## Tartalom
- `index.html`: DarkStone fekete-arany megjelenés, erősebb ügyfélszerző nyitóoldal, személyes költségprofil-kártyák, 13 kérdéses felmérés, visszahívási checkbox, spamvédelmi honeypot és javított MagNet hivatkozás.
- `adatkezeles.html`: kitöltendő adatkezelési tájékoztató munkaváltozat.

## Fontos élesítés előtti feltételek
1. Az adatkezelő neve rögzítve: Tóth Adrián Simon egyéni vállalkozó. A hivatalos székhely/levelezési cím, a megőrzési idő és az adatfeldolgozói feltételek még kitöltendők/ellenőrzendők.
2. A FormSubmit adatfeldolgozói feltételeinek, adattovábbításának és adatmegőrzésének ellenőrzése.
3. A visszahívási űrlap tényleges kézbesítésének tesztelése, valamint a FormSubmit aktiválásának ellenőrzése.
4. A tanácsadói státusz és az OVB-/márkakapcsolat pontos, jóváhagyott feltüntetése.
5. A banki útmutatók, képek és deep linkek naprakész ellenőrzése.
6. Mobil-, billentyűzetes és képernyőolvasós teszt.
7. Adatvédelmi/jogi felülvizsgálat a publikálás előtt.

A kérdőív válaszai nem kerülnek továbbításra; a visszahívási űrlap kizárólag a kapcsolatfelvételhez szükséges mezőket küldi el. A marketingcélú megkeresés nincs bekapcsolva.

A változtatások pull requestben vizsgálandók. A `main` ág csak a fenti pontok teljesítése és ellenőrzése után frissítendő.
