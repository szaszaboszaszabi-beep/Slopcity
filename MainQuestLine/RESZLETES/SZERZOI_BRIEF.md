# Megbízás a részletes küldetéslapok szerzőinek

Koordinációs brief, nem új kánon. A felhasználó minden meglévő küldetés teljes játékfejlesztési kidolgozását kérte, sok subagenttel. A kiosztásodban megadott `Qxx.md` fájlokat írhatod; másik szerző lapját és a közös fájlokat nem módosíthatod. Hiányt a Főnöknek jelezz.

## Olvasási alap

1. A saját `.codex/agents/kuldetes.toml` profilod, gyökér `AGENTS.md`, `docs/story/STATE.md`, `CANON.json`, `KAEL.md`.
2. A `MainQuestLine/README.md`, `KULDETESEK.json` és a kiosztott jelenetek vázlata a négy eredeti kötetből. A fő gráfot ne írd át és ne egészítsd ki új előfeltételekkel.
3. `docs/story/ISLAND.md`, `MainQuestLine/SZEREPLOK.md`, majd a készülő `KOZOS_SZABALYOK.md`, `FEJLESZTESI_ADATOK.json`, `HELYSZINEK_ES_ASSETEK.md`, `KARAKTERHANG_ES_FOLYTONOSSAG.md`.

A közös fájlokat használd tényleges referenciának. Ha valamelyik a munkád kezdetén még hiányzik, írj a Főnöknek; ne találj ki vele párhuzamos, ellentétes közös szerződést. A tartalmat magyarul írd. A státusz már a lap elején mondja ki: **részletes fejlesztési munkaváltozat; minden új hozzáadás javaslat**.

## A lap felépítése

A cím pontosan az eredeti számot és címet tartalmazza, például `# 01 · Csak a jénait`. Használd az alábbi másodszintű címeket; ezeken belül saját alcím, táblázat és további részlet szabadon adható.

1. `## Azonosítás és történeti szándék`: azonosító, eredeti megbízó, kanonikus/javasolt NPC-ID, régió, helyszín-ID, forrásvázlat és a mérvadó JSON-rekord hivatkozása; a feladat játékosi és történeti szerepe, feltételezett időtartam javaslatként.
2. `## Belépés, feloldás és vállalás`: hogyan érzékeli és fogadja el a játékos; pontosan mikor nincs még megnyitva vagy már zárt; alternatív belépések, korábbi találkozás szerinti változat; döntés előtti következményjelzés. A közös gráfszabályokra hivatkozz, ne hozz létre második függőségforrást.
3. `## Helyszín, szereplők és kellékek`: konkrét használati pontok és járóút; jelenlévő és távoli szereplők; tárgyak induló/hibás/javított/átadott állapota, tulajdonosuk és ideiglenes küldetési birtoklásuk. Ne vezess be észrevétlenül új épületet.
4. `## Játszható fázisok`: részletes táblázat fázis-ID, belépési feltétel, játékoscél, végrehajtható művelet, NPC-reakció, kiváltott esemény, következő fázis oszlopokkal. A jelenet elejétől a lezárásig ténylegesen végigjárható specifikáció kell. A baj kezdetét és végét egyszeri esemény határolja.
5. `## Bonyodalom és kárenyhítés`: konkrét kiváltó ok, mi Káel döntése és mi külső történés; mit kell a játékosnak helyrehozni és honnan tudja, hogy sikerült; megengedett alternatív megoldás; mi nem módosítja a globális gráfot. A kötelező szerzői melléfogást ne a játékosnak kelljen titkos rossz választásként kitalálnia.
6. `## Párbeszéd és előadás`: tényleges magyar sorok, beszélő, stabil lokális dialógus-/choice-ID, feltétel, feliratozandó szöveg, gesztus/hang/kamera, választásonkénti válasz és kilépési esemény. Legyen nyitás, baj, javítás, eredmény, távozás/visszatérés; releváns helyeken legalább két választható megszólalás. A választási cím is a játékos által látott szöveg legyen, ne fejlesztői flag. Kritikus változatoknál több teljes ág kell, nem egyetlen lehetséges mondat.
7. `## Döntések és kimenetek`: konkrét siker-/bukás-/kizárás-/foglalás-/befejezés-tábla, feltételek, tartós eredmény, átvitt tárgy és későbbi felhasználás. Egyeztesd a manifest kimeneteivel. Az ingyenes jutalom tényleges szívesség, nem korlátlan pénz vagy felszereléstulajdon.
8. `## UI, napló és visszajelzés`: a küldetésnapló pontos célmondatai és fázisváltó üzenetei, jelölők és tiltott jelölők, határidő/kizárás figyelmeztetése, elérhetőség, választásmegerősítés és alternatív érzékelhető visszajelzés.
9. `## Mentés, visszatérés és szélső esetek`: legalább a ténylegesen kockázatos fázisokra mentés-visszatöltés, távozás és folytatás, másik aktív küldetés, NPC-/tárgyeltűnés, ismételt interakció, megszakított dialógus, egyszeri jutalom/esemény és visszaállítás. A konkrét kelléket és fázist nevezd meg, ne csak a közös szabályra utalj.
10. `## Gyártási igények`: szükséges környezeti/prop/UI/audio/VO/animáció/VFX/kamera/tömeg elemek, állapotvariánsok és közös felhasználás; lokális assetigény-ID vagy a közös helyszínjegyzék megfelelő azonosítója. Rögzítsd, mi nélkül működik a legkisebb játszható változat és mi csak extra megjelenítés. Ne állíts assetet, jelenetet vagy animációt elkészültnek.
11. `## Hozzáférhetőség`: az adott jelenet saját megoldásai, például hallásfüggetlen felismerés, csökkentett villogás/kameramozgás, durva hang/undor mérséklése a tét megtartásával, olvasási idő, irányítás; ne adj minden küldetésnek szükségtelen minijátékot.
12. `## Elfogadási próbák`: 6–12 konkrét Given/When/Then vagy kiindulás/művelet/elvárt eredmény próba. A saját jellegzetes események és negatív ágak szerepeljenek, ne általános „működik-e a küldetés” tesztek. Legyen jogosultság-/mentés-/ismételt jutalompróba is, ahol fontos. Ezek tervezett próbák, nem futtatott játéktesztek.
13. `## Nyitott alkotói döntések`: a ténylegesen még el nem fogadott, prototípussal tisztázandó választások. Adj hozzájuk használható munkafeltételezést; ne hagyj működéshez szükséges „majd valahogy” lyukat.

A terjedelem a tartalomhoz igazodjon: a cél részletesen megvalósítható, egyedi lap. Ne rövid vázlatot és ne másolt általános bekezdéseket írj. Az összetett határidős és finálés feladatok több ágat, több párbeszédet és több konkrét próbát igényelnek.

## Kötelező következetesség

- A `requires` külső listája VAGY, belső listája ÉS. Csak 11/15 kaphat végleges bukást. A 09/10, 19/20, 23/24 kizárása sikeres teljesítéskor élesedik. A szombati 22/25/26/27 végleges vállalása a többi hétköznapi feladatot is lezárja.
- 31 a 02 VAGY 03 első sikerére automatikusan, deduplikáltan nyílik. 32 és 33 tetszőleges sorrendű; 34-hez mindkettő kell. A 34 alternatív ajánlás a 23-hoz, nem teljesíti visszamenőleg a 09/17/20-at, nem oldja fel a 24-et vagy a szombati vállalást.
- A 23 három érvényes bemenete: 09+20, 17+20, vagy 34. A 03→parti34 út nem ismeri szükségképpen Tárnokot vagy Nórit. A 29-ben Tárnok és Kecske, a 30-ban Kecske először is megjelenhet. Bemutatkozás a tényleges találkozásjelző szerint történjen.
- Káel hangszeres szerepe, életkora, foglalkozása és családja nincs eldöntve. Használj hangszersemleges zenekari blokkolást, ne rögzítsd basszusgitárosnak. Bori stabil azonosítója `char_roommate`, nem `char_bori`.
- Káel csak koncertre eljutásra hajlandó pénzt adni, minden másért szívességet vállal. Nem vezet autót, a 08/21 kocsija kézzel tolt bevásárlókocsi. Dolgozik és helyrehoz; nem lesz titkos zseni, kritika hatására sem kötelező megsértődnie vagy megjavulnia.
- A helynevek és több NPC neve munkanév. A zenekari szerepek kötöttek; zenekarnévből politikai vagy más valós magatartás nem következik. A 13 sértettjének tényleges kárát ne poénnal töröld el.
- A parti szereplők tájszólásosak és egyszerűek, saját eltérő rögeszmékkel. A többi hétköznapi NPC nem lesz automatikusan karikatúra.
- A közös események `evt.quest.<id>.completed`, `.trouble_started`, `.recovery_completed`; teljesítés eredménye `fact.<id>.completed=true`, további konkrét hozadék a manifest szerint. Dialógus csak eseményt kér, a küldetés dönt az állapotmódosításról.
- A 28/29 választásai konkrét `endingselected` értéket adnak, nem a lehetséges `final` lista összes elemét. Egy mentésben egy tényleges befejezés.
- Idő-, méret-, pontszám-, kamera- és vezérlésválasztások javaslatok. Ne adj új rejtett főszálas mérőszámot, politikai reputációt vagy fizetős kerülőutat. Nem készítünk játékot, termékkódot vagy Unity-projektet.

## Átadás

Olvasd vissza az összes saját fájlt. Ellenőrizd a forrással az ID/cím/megbízó egyezését, minden új esemény és eredmény átadását, a párbeszédágakból való kilépést, a linkeket és a sajátos próbák teljességét. Ha bármely közös szerződésben hibát találsz, jelezd, de ne írd felül. A Főnöknek röviden add vissza a fájlokat, az önellenőrzés tényét és a konkrét integrációs kockázatokat; ne másold be az egész dokumentumot. Ne hozz létre saját ellenőrző subagentet, a független review-t a Főnök osztja ki.
