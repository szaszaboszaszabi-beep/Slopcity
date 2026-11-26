# SlopCity történeti munkafüzet

A játék történetének és világának helyi nyilvántartása. A főszereplő Káel, a kiinduló helyszín egy sziget SlopCity nagyvárossal. A név jelenleg a város neve; a játék és a sziget végleges címe nincs eldöntve.

Új vagy elágaztatott beszélgetésben először olvasd el az [AGENTS.md](AGENTS.md) és a [történeti állapot](docs/story/STATE.md) fájlt. Ezután a [kánon](docs/story/CANON.json) és az adott témához tartozó tervezet következik.

## Az anyagok

| Fájl | Mire használjuk |
| --- | --- |
| [CANON.json](docs/story/CANON.json) | A felhasználó által rögzített tények egyetlen mérvadó listája, stabil azonosítókkal és forráshivatkozásokkal. |
| [ISLAND.md](docs/story/ISLAND.md) | A sziget földrajzi és társadalmi munkaváltozata. A hozzáadott részletek javaslatok. |
| [KAEL.md](docs/story/KAEL.md) | Káel karakterének munkaváltozata és a humor szerzői szabályai. |
| [MainQuestLine](MainQuestLine/README.md) | 34 küldetés, tíz megbízó, külön parti falusi ág, elbukható szálak, négy befejezés és a kirajzolt küldetésfa. |
| [Részletes küldetések](MainQuestLine/RESZLETES/README.md) | Egyedi fejlesztési küldetéslapok, közös működés, párbeszéd és folytonosság, helyszín- és assetigények, elfogadási próbák. |
| [Tíz mellékszál](SideQuestLine/README.md) | SQ01–SQ10: különálló, részletes feladatok, minijátékok, döntések, kárenyhítés, helyszínek és párbeszédek. Új történeti munkaváltozatok. |
| [STATE.md](docs/story/STATE.md) | Rövid belépési pont: hol tartunk, mit kell következőként eldönteni. |
| [DECISIONS.md](docs/story/DECISIONS.md) | A valóban meghozott döntések és módosítások időrendje. |
| [SOURCES.md](docs/story/SOURCES.md) | A felhasználói alapanyag megőrzött szövege és a forrásazonosítók. |

## Hogyan marad követhető

A megerősített tény a CANON.json fájlba kerül. Az új ötlet a megfelelő tervezetben marad mindaddig, amíg a felhasználó el nem fogadja; egy munkaváltozat elkészítésének kérése önmagában nem jelenti minden részlet elfogadását.

Az entitások azonosítója névváltoztatáskor is marad: például char_kael, band_takony, village_01. A null érték azt jelenti, hogy valami még nincs eldöntve; nem kell helyette nevet vagy háttértörténetet kitalálni.

Elfogadott változtatáskor sorrendben frissül a kánon, a döntésnapló, az érintett tervezet és a rövid állapot. A korábbi döntést a napló megőrzi, de az aktuális kánonban a legújabb elfogadott érték szerepel. A forrásszöveget nem írjuk át utólag.

Párhuzamos munkánál minden ügynök saját témájú fájlt módosít. A közös kánont és állapotot a koordináló ügynök egyezteti. Külön worktree esetén a módosításokat ténylegesen integrálni kell; két munkapéldány nem szinkronizálódik magától. A játékmeneti ág is ezt a kánont használja, és az ütköző ötleteket nyitott döntésként jelöli.

## Folytatás új beszélgetésben

Ezt az útvonalat kell megadni vagy projektként megnyitni:

C:\Users\Sasa\Documents\ChatGPT\Unity Agentic

Átadható kezdőutasítás:

> Ebben a projektben folytatjuk Káel és SlopCity történetét. Olvasd el az AGENTS.md, docs/story/STATE.md és docs/story/CANON.json fájlokat, majd a feladathoz tartozó tervezetet. A megerősített tényeket és a javaslatokat külön kezeld.

A rendszer helyi fájlokra és Git-verziókövetésre épül. A kontextusablak vagy egy másik chat nem helyettesíti a fájlok újraolvasását. A verziótörténet az anyag változásait követi; egy tervezet commitolása nem jelent tartalmi jóváhagyást. A távoli mentés külön beállítás.
