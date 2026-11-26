# A 34 küldetés részletes fejlesztési munkafüzete

**Státusz: kidolgozás folyamatban.** Az új részletek ügynöki javaslatok. A leírások fejlesztési specifikációk, nem megvalósított vagy játékban tesztelt funkciók. A mérvadó küldetésgráf továbbra is a [KULDETESEK.json](../KULDETESEK.json).

## Hogyan olvasd

1. A [közös működési szabályok](KOZOS_SZABALYOK.md) rögzítik az állapotokat, eseményeket, időt, mentést, kizárásokat és befejezéseket.
2. A [helyszín- és assetcsomag](HELYSZINEK_ES_ASSETEK.md) az újrahasznált tereket, használati pontokat, kellékeket és tartalomgyártási igényeket fogja össze.
3. A [karakterhang és folytonosság](KARAKTERHANG_ES_FOLYTONOSSAG.md) a szereplők beszédét, találkozásait és feltételes szövegeit kezeli.
4. Az alábbi egyedi lap adja az adott küldetés játszható fázisait, párbeszédágait, helyrehozását, pontos visszajelzéseit, mentési eseteit és elfogadási próbáit.
5. A [fejlesztési manifest](FEJLESZTESI_ADATOK.json) a 34 laphoz tartozó régiót, helyszíneket és átadott eredményeket indexeli. A gráfot nem másolja le.

## Egyedi küldetéslapok

| Azonosító | Küldetés | Megbízó | Régió |
| --- | --- | --- | --- |
| 01 | [Csak a jénait](Q01.md) | Bori | SlopCity |
| 02 | [Csörög a lábdob](Q02.md) | Tárnok | SlopCity |
| 03 | [Fekete a feketén](Q03.md) | Nixara | SlopCity |
| 04 | [Két név, egy torok](Q04.md) | Kecske | SlopCity |
| 05 | [A faluház kulcsa](Q05.md) | Kádé | Völgyi falu (`village_02`) |
| 06 | [A kirakat másik oldala](Q06.md) | Nóri | SlopCity |
| 07 | [Két kassza, egy ajtó](Q07.md) | Feri | SlopCity |
| 08 | [Kölcsön gurul](Q08.md) | Bori | SlopCity |
| 09 | [Egy perc szenny](Q09.md) | Tárnok | SlopCity |
| 10 | [Két banda, egy kazetta](Q10.md) | Kecske | SlopCity |
| 11 | [A terem estig tart](Q11.md) | Kádé | Völgyi falu (`village_02`) |
| 12 | [A dobszőnyeg alja](Q12.md) | Tárnok | SlopCity |
| 13 | [Kié a doboz?](Q13.md) | Varró | SlopCity |
| 14 | [A támogatói leves](Q14.md) | Nóri | SlopCity |
| 15 | [A ruhatár kulcsa](Q15.md) | Feri | SlopCity |
| 16 | [A címlap hátulja](Q16.md) | Nixara | SlopCity |
| 17 | [A szalag két vége](Q17.md) | Kecske | SlopCity |
| 18 | [A faluban marad](Q18.md) | Kádé | Völgyi falu (`village_02`) |
| 19 | [A levett név](Q19.md) | Varró | SlopCity |
| 20 | [Akiért félretették](Q20.md) | Nóri | SlopCity |
| 21 | [Leltár a gangon](Q21.md) | Bori | SlopCity |
| 22 | [Udvar lefoglalva](Q22.md) | Kádé | Völgyi falu (`village_02`) |
| 23 | [A vállalható perc](Q23.md) | Tárnok | SlopCity |
| 24 | [A saját nevünkben](Q24.md) | Nixara | SlopCity |
| 25 | [Egy sor a műsorlapon](Q25.md) | Nóri | SlopCity |
| 26 | [Apró betűs színpad](Q26.md) | Feri | SlopCity |
| 27 | [Plusz egy néző](Q27.md) | Bori | SlopCity |
| 28 | [Nyolcvan másodperc](Q28.md) | Tárnok | SlopCity |
| 29 | [A ruhatár előtt](Q29.md) | Nixara | SlopCity |
| 30 | [Az udvar hangja](Q30.md) | Kecske | Völgyi falu (`village_02`) |
| 31 | [A láda szaga](Q31.md) | Pista | Parti falu (`village_01`) |
| 32 | [A kocsonya nem leves](Q32.md) | Marika | Parti falu (`village_01`) |
| 33 | [Mög ne tekerd](Q33.md) | Pista | Parti falu (`village_01`) |
| 34 | [A kamera mögött](Q34.md) | Marika | Parti falu (`village_01`) |

## Mi tekinthető rögzítettnek?

A felhasználói alapokat a [CANON.json](../../docs/story/CANON.json), a küldetések közti aktuális kapcsolatot az [eredeti összefoglaló](../README.md) és a [gráf](../KULDETESEK.json) adja. Az egyedi lapok belső fázisai nem új főszálas küldetések. Az állapot-, esemény- és gyártási azonosítók tervezeti neveket jelölnek. A települési és zenekari stabil azonosítók változatlanok.

A hangszeres szereposztás, a végleges helynevek, a pontos platform, irányítás, nézet, megvalósítási technika, eszközkészlet és játékidő nincs véglegesen eldöntve. A lapok konkrét munkafeltételezéseket adnak, és külön jelzik a prototípussal eldöntendő pontokat. Egyetlen felsorolt modell, animáció, hang vagy jelenet sincs ettől elkészültnek vagy jogtisztán rendelkezésre állónak nyilvánítva.

## Koordináció

A [szerzői brief](SZERZOI_BRIEF.md) a lapok elvárt mélységét, a [munkanapló](TERVEZESI_NAPLO.md) a delegált feladatokat és az átadási ellenőrzéseket rögzíti. A rövid jelenetkötetek és a karakterenként körvonalazott, régió szerint színezett fa megmaradnak áttekintésnek.
