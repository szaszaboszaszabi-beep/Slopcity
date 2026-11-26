# A mellékszálcsomag dokumentációs ellenőrzése

**Állapot: történeti munkaváltozat ellenőrzési jegyzőkönyve.** Ez a lap a dokumentumok egyezését és a leírt állapotszabályokat vizsgálja. Nem igazol játszható jelenetet, elkészült assetet, Unity-fordítást vagy kipróbált minijátékot.

## Mit kell teljesítenie az átadásnak?

| Követelmény | Az ellenőrzés helye és módszere |
| --- | --- |
| Pontosan tíz különböző, részletes mellékszál | SQ01–SQ10 külön lap; azonosítók, címek és gépi mutató összevetése. |
| A négy kért alaphelyzet megmarad | SQ01 papos szatíra; SQ02 rányitás és kötelező verekedés; SQ03 több húr véletlen elszakadása közvetlen kezdés előtt; SQ04 tényleges kulázóverseny. Kézi jelenetellenőrzés. |
| Tényleges játékoscél és kárenyhítés | Minden lapon konkrét lépések, bemenet, visszajelzés, segített mód és a bajt követő feladat; a hiba nem intézhető el egyetlen bocsánatkéréssel. |
| Három helyi lezárás küldetésenként | A lapok három kiemelt kimenetének és a JSON `outcomes` mezőinek egyezése. |
| Káel karaktere következetes | Kritikára poén, saját hibás magyarázat, tényleges munka; nincs megvett felszerelés, kötelező pénzadás vagy hirtelen szakértelem. Szereplőlap és főlapok összeolvasása. |
| A bajok többsége Káelé | SQ01–05, SQ07–08 saját döntés; SQ06, SQ09–10 külső esemény. Összesen 7:3. |
| Helyszín és dialógus ugyanazt a jelenetet írja | A varos és karakter modul minden kész főlapot külön összevetett saját csomagjával; az eltérések a fájlokban javítandók. |
| A földrajzi keret megmarad | Egy nagyváros, két falu, két erdő és egy dombvidék. Az öt új `loc_` kisebb hely, nem új település. |
| A főszál nem módosul | A `MainQuestLine/KULDETESEK.json` Gitben tárolt tartalma az eredetivel bájtra egyezik; a 34 azonosító, minden függőség, kizárás és finálé megmarad. |
| Újratöltés és feladás nem okoz elakadást | Laponként checkpoint, egyszeri jutalom, hiányzó kellék pótlása és NPC-nek átadható részleges lezárás. Dokumentált működés, később játékban is ellenőrizendő. |
| Kánon és javaslat elkülönül | Csak a felhasználói követelmény került az F059–F060 bejegyzésbe. Az új nevek, részletek és feloldások tervezeti jelölést kaptak. |

## A főszál megőrzött referenciaútjai

### A 2026. november 26-i dokumentációs ellenőrzés eredménye

| Vizsgálat | Eredmény |
| --- | --- |
| Egyedi részletes küldetéslapok | 10/10; laponként több mint 700 szó, összesen több mint 8100 szó |
| Küldetéslap és JSON cím-, hely- és szereplőegyezése | 10/10 |
| Kimenetek a gépi mutatóban | 30; minden SQ-hoz három |
| Helyi relatív Markdown-hivatkozások | 121 ellenőrzött, 0 hiányzó cél |
| CANON, főszál-JSON, mellékszál-JSON | Mindhárom beolvasható; 60 kánonbejegyzés, 34 fő és 10 mellékküldetés |
| Főszáladat változatlansága | Git szerinti sorvégkezeléssel az induló példánnyal bájtra azonos |
| Főszál-referenciautak feltétel- és kizárásellenőrzése | 5/5 érvényes |
| SQ feloldás/lezárás a deklarált szabály szerint | 01 után zárt; 02 vagy 03 után nyitott; 22/25/26/27 után zárt |
| Nagy földrajzi egységek | 1 város, 2 falu, 2 erdő, 1 dombvidék; új nagy egység nincs |

A számolás szóközzel elválasztott dokumentumszavakra vonatkozik, a címeket és a technikai jelöléseket is beleértve. A helyszín- és karaktermodul ezen felül mind a tíz kész lapot tartalmilag is összevetette saját csomagjával. Az ellenőrzött leírás nem helyettesít későbbi játékpróbát.

A feltétel- és kizárásellenőrzés a meglévő főszál JSON-ját olvassa. A példák nem helyettesítik a teljes játék későbbi végigjátszását; azt mutatják, hogy a mellékcsomag nem írja át a referenciautat.

| Cél | Az előfeltételek szerint bejárható sorrend |
| --- | --- |
| E1, városi ajánlással | 01 → 02 → 04 → 09 → 03 → 06 → 14 → 20 → 23 → 25 → 28 |
| E1 vagy E4, parti ajánlással | 01 → 03 → 31 → 32 → 33 → 34 → 23 → 25 → 28 |
| E2, előtéri foglalás | 01 → 03 → 07 → 15 → 16 → 24 → 26 → 29 |
| E3, völgyi udvar | 01 → 02 → 05 → 12 → 11 → 18 → 22 → 30 |
| E4, nézői belépés | 01 → 02 → 03 → 07 → 08 → 21 → 27 |

A mellékszálak függetlenek. Ugyanaz a 02 utáni nyitott állapot az összes SQ-t felkínálja, a 03 önmagában ugyanígy elegendő. Az 01 önmagában még egyiket sem nyitja. A 22/25/26/27 bármelyike mind a tízet lezárja. Siker, részleges megoldás és kudarc esetén is üres a főszálra ható módosításlista.

## Gyártáskor külön kipróbálandó

A jelenetek még dokumentációban léteznek. Tényleges prototípusnál kell ellenőrizni a folyosói harc beláthatóságát és ütközéseit, a helyi órák játszható hosszát, a WC-fülkék és nézőtér takarását, a színlátástól és hangtól független visszajelzést, a koszorú buszos átadását, a műkellékek kameranézetét, a fedett adagok sorvezetését és a két erdei csoport egyeztetését. Minden lezárásnál szükséges a mentés–betöltés és a jutalomismétlés próbája. A humor ritmusa és a minijátékok szórakoztató volta szöveges ellenőrzésből nem állapítható meg.

A GitHub-feltöltés csak a validált dokumentumcsomagot adja át. A munkapéldányban közben készülő főszálrészletezés önálló változás; nem része ennek a mellékszál-commitnak.
