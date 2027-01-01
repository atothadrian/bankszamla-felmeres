# TAS Bankszámla-elemző — DarkStone

## Fejlesztési ág
`feature/darkstone-acquisition`

## Tartalom
- `index.html`: DarkStone fekete-arany megjelenés, erősebb ügyfélszerző nyitóoldal, személyes költségprofil-kártyák, 13 kérdéses felmérés, visszahívási checkbox, Web3Forms-kapcsolat és botcheck spamvédelem és javított MagNet hivatkozás.
- `adatkezeles.html`: Web3Forms és a tanácsadó kiválasztása szerinti adattovábbítás munkaváltozata.

## Fontos élesítés előtti feltételek
1. Az adatkezelő neve rögzítve: Tóth Adrián Simon egyéni vállalkozó. A hivatalos székhely/levelezési cím, a megőrzési idő és az adatfeldolgozói feltételek még kitöltendők/ellenőrzendők.
2. A Web3Forms DPA-jának, adatfeldolgozói feltételeinek, EGT-n kívüli adattovábbítási garanciáinak és tényleges adatmegőrzési beállításának ellenőrzése; az SCC-kiegészítések szükség szerinti kitöltése.
3. A Web3Forms visszahívási űrlap tényleges kézbesítésének tesztelése minden aktív tanácsadói kulccsal, a sikeres API-válasz és az e-mail megérkezésének külön ellenőrzése. Tóth Adrián Simon útvonala a `tothsimonovb@gmail.com` címhez tartozó kulcs megadásáig, Csatári Richard István útvonala a saját kulcs megadásáig letiltva marad.
4. A tanácsadói státusz és az OVB-/márkakapcsolat pontos, jóváhagyott feltüntetése.
5. A banki útmutatók, képek és deep linkek naprakész ellenőrzése.
6. Mobil-, billentyűzetes és képernyőolvasós teszt.
7. Adatvédelmi/jogi felülvizsgálat a publikálás előtt.

A kérdőív válaszai nem kerülnek továbbításra; a visszahívási űrlap kizárólag a kapcsolatfelvételhez szükséges mezőket küldi el. A marketingcélú megkeresés nincs bekapcsolva. Jelenleg csak Lévai Heidi Lola útvonala aktív. Tóth Adrián Simon és Csatári Richard István kártyája a megfelelő címzettkulcs megérkezéséig letiltott.

A változtatások pull requestben vizsgálandók. A `main` ág csak a fenti pontok teljesítése és ellenőrzése után frissítendő.
