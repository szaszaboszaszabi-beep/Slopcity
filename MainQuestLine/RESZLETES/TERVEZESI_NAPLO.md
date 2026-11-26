# A 34 részletes küldetéslap munkanaplója

Státusz: fejlesztési dokumentáció készül, az új részletek ügynöki javaslatok. Megbízás: a felhasználó 2026. november 26-án sok subagenttel kéri az összes küldetés teljes részletezését. A dokumentáció megvalósíthatósági terv, nem elkészült vagy kipróbált játék.

## Rögzített munkakeret

- A mérvadó függőségek a [KULDETESEK.json](../KULDETESEK.json) rekordjai. A részletezés nem írja át a 34 azonosítót, az előfeltételeket, kizárásokat és négy befejezést.
- Minden küldetéshez önálló `Qxx.md` lap készül. A közös állapotszabályok, helyszínigények és karakterhang külön dokumentumban kapcsolódnak hozzájuk.
- Közös eseményalak: `evt.quest.<id>.<verb>`; eredmény: `fact.<id>.<name>`; tartós állapot: `quest.<id>.status/phase/attempt`. Ezek dokumentációs javaslatok.
- A modulagentek csak kiosztott fájlokat írnak. A kánont, döntésnaplót, rövid állapotot és az összesítő mutatót a Főnök integrálja.
- A jelenlegi profilok és az egyéb munkából származó fájlok nem részei ennek a módosításnak. Nem készül Unity-projekt vagy játékrendszer.

## Munkacsomagok

| Csomag | Felelős | Írható fájlok | Készültségi feltétel |
| --- | --- | --- | --- |
| Közös küldetésműködés | `kuldetes` | `KOZOS_SZABALYOK.md`, `FEJLESZTESI_ADATOK.json` | 34 rekord, egyértelmű állapot- és eseményszerződés, végponti és kizárási próbák. |
| Tér és tartalomgyártás | `varos` | `HELYSZINEK_ES_ASSETEK.md` | A meglévő helyszínek, használati pontok és mind a 34 küldetés térigénye, assetigényekkel. |
| Karakterhang és folytonosság | `karakter` | `KARAKTERHANG_ES_FOLYTONOSSAG.md` | Minden szereplő és 34 jelenet feltételes kapcsolatai, hangja, dialógus- és előadási szabályai. |
| 01–04 részletezés | külön küldetésagent | `Q01.md`–`Q04.md` | Egyedi játszható fázisok, párbeszédágak, kimenetek, mentés, gyártási igény és konkrét tesztek. |
| 05–08 részletezés | külön küldetésagent | `Q05.md`–`Q08.md` | Azonos részletesség, terep- és karakterreferenciák egyeztetve. |
| 09–12 részletezés | külön küldetésagent | `Q09.md`–`Q12.md` | Közös stúdióidő és a völgyi határidős kudarc pontos megtartása. |
| 13–16 részletezés | külön küldetésagent | `Q13.md`–`Q16.md` | Kirekesztés következménye, konyha, ruhatári kudarc és nyomdai anyagok következetessége. |
| 17–20 részletezés | külön küldetésagent | `Q17.md`–`Q20.md` | Felvételforrások és személyes átadások egymást kizáró útjainak megtartása. |
| 21–24 részletezés | külön küldetésagent | `Q21.md`–`Q24.md` | Kocsi, völgyi foglalás, a 23 három belépési alternatívája és 23/24 kizárás. |
| 25–28 részletezés | külön küldetésagent | `Q25.md`–`Q28.md` | Végleges vállalások, nézőtéri út és E1/E4 döntés. |
| 29–31 részletezés | külön küldetésagent | `Q29.md`–`Q31.md` | E2/E4, E3 és a parti automatikus nyitás egyeztetve. |
| 32–34 részletezés | külön küldetésagent | `Q32.md`–`Q34.md` | Két párhuzamos parti munka, teljes felvétel és a városi ajánlás átadása. |
| Független ellenőrzés | modulonként külön ellenőrző | kijelölt ellenőrzési jelentések | A kész fájlok érdemi olvasása; eltérések javítása és célzott újraellenőrzése. |

## Végrehajtás állása

| Agent / munkacsomag | Állapot |
| --- | --- |
| `kuldetes`: közös szabályok és manifest | Elkészült, önellenőrzéssel átadva. |
| `varos`: helyszínek és assetigények | Elkészült, 17 helyszín, 133 pont, 34 csomag és mátrixsor. |
| `karakter`: hang és folytonosság | Elkészült, 34 jelenet, 206 hangmintapont. |
| `kuldetes`: Q01–Q04 | Elkészült, önellenőrzéssel átadva. |
| `kuldetes_05_08`: Q05–Q08 | Folyamatban. |
| `kuldetes_09_12`: Q09–Q12 | Folyamatban. |
| `kuldetes_13_16`: Q13–Q16 | Folyamatban. |
| Q17–Q20 | Kiosztásra vár. |
| Q21–Q24 | Kiosztásra vár. |
| Q25–Q28 | Kiosztásra vár. |
| Q29–Q31 | Kiosztásra vár. |
| Q32–Q34 | Kiosztásra vár. |
| Független modulreview és végső integráció | A kész lapok után következik. |

## Ellenőrzés közben rendezett eltérések

- A Q01 visszatérő emlékeztetője külön kezeli az otthon maradt, Káelnél levő és lerakott nagy fedőt. A javítást a Főnök a fájlban visszaellenőrizte.
- A Q24 közös kirakata nem követeli a Q06 sikerét. Külön jelenetréteg kezeli a plakátot; a javítást a Főnök a helyszínlapban visszaellenőrizte.

## Átadási ellenőrzés

- [ ] Mind a 34 önálló lap és a közös csomagok elkészültek.
- [ ] A küldetésgráf eredeti tartalma változatlan; minden befejezéshez van érvényes út.
- [ ] Az új lapok nem rögzítik Káel hangszeres szerepét, életkorát vagy családját.
- [ ] A baj és kárenyhítés minden feladatban konkrét; hard fail csak 11/15.
- [ ] A párbeszédek kezeli a kihagyott korábbi találkozásokat, különösen 23 és 29 esetén.
- [ ] A helyszín-, esemény-, tárgy- és szereplőhivatkozások egyeznek.
- [ ] A hivatkozások és JSON-fájlok olvashatók; a státuszjelölések megmaradtak.
- [ ] A forrás, kánon, döntésnapló és rövid állapot frissült.

Az ellenőrzési bizonyítékot és az esetleges korlátokat a végső jelentés rögzíti; a fenti lista nem játékbeli tesztfuttatás.
