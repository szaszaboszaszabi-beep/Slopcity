# Helyszínek, jelenetezés és assetigények

**Állapot: gyártás-előkészítő javaslat, 2026. november 26.** Ez a csomag a meglévő 34 történeti munkaváltozat térbeli részletezése. Nem elfogadott kánon, nem elkészült Unity-jelenet és nem ellenőrzött assetleltár. Nincs tényleges projekt-, prefab-, Synty-, fájlútvonal- vagy GUID-vizsgálat. Az összes alábbi geometriai szám, kapacitás, nézet és interakciós tartomány prototípusban mérendő igény. Egy modell vagy hang felsorolása beszerzési/elkészítési igényt jelent.

Mérvadó források: [kánon](../../docs/story/CANON.json), [állapot](../../docs/story/STATE.md), a teljes [területleírás](../../docs/story/ISLAND.md), [főszál](../README.md), [küldetésadatok](../KULDETESEK.json), [01–10](../01-10.md), [11–20](../11-20.md), [21–30](../21-30.md), [31–34](../31-34.md) és [szereplők](../SZEREPLOK.md). Az előfeltételek és kizárások gazdája a küldetésadat, nem a helyszín. Az eredeti területleírás e munkaszakaszban változatlan forrás.

A működtetési szerződés a [KOZOS_SZABALYOK.md](KOZOS_SZABALYOK.md), a kész kimenetkulcsok és helyszín-hozzárendelések jegyzéke a [FEJLESZTESI_ADATOK.json](FEJLESZTESI_ADATOK.json), a Q-lapok szerkezete a [SZERZOI_BRIEF.md](SZERZOI_BRIEF.md). E lap nem vezet be velük párhuzamos gráfot vagy órát. A köztes propállapotok a `quest.<id>.local` alatt, a megosztott tárgyak a közös erőforrásrekordban élnek; a `fact` a manifest szerinti befejezési eredmény.

## 1. Rögzített korlátok és jelölések

- Megmarad 1 nagyváros, 2 falu, 1 dombvidék és 2 külön erdő. A kertváros SlopCity része. A 17 `loc_` helyszín használati hely, nem 17 új település. A 34 feladatból 25 városi, 5 völgyi, 4 parti; az erdők és a dombvidék nem kapnak új küldetést ebben a csomagban.
- SlopCity a délkeleti öbölváros; a parti falu délnyugaton, a völgyi északon van. A két vidéki útág és a várost elkerülő faluközi kapcsolat megmarad. A falvak és a sziget munkanevei nem végleges táblaszövegek.
- Káel gyalogol, buszozik, fuvart kér és kézikocsit tol. Más vezeti a fuvarjárművet. Felszerelés-, stúdió- vagy fellépésvásárlás nem kerül be megoldásként. A járművet ábrázoló asset sem jelent vezetési funkciót.
- A négy finálé útvonalai külön maradnak: E1 nagytermi színpad, E2 előtéri kis színpad, E3 völgyi udvar, E4 nagytermi közönség. A parti udvar hétköznapi próbaterület, nem ötödik finálé.
- Az összes `loc_` azonosító változatlanul az ISLAND.md-ből jön. A `pt.<loc_id>.<név>` használati pontok, `prop.<qid>.<név>` tárgypéldányok, `B<qid>` assetcsomagok itt javasolt gyártási azonosítók; nem kánonentitások.
- Küldetésállapot-hivatkozás: `quest.<id>.status/phase/attempt`; esemény: `evt.quest.<id>.<verb>`; tartós helyszíntény: `fact.<id>.<snake_case>`; végkifejlet: `endingselected` E1–E4. Az itt javasolt konkrét `fact` és eseményneveket az integráló küldetésrendszerrel kell egyeztetni; a helyszín nem állítja át önállóan a kizárásokat.

## 2. Minden helyszín közös használati szabályai

**Interakciós profilok – mind prototípusjavaslat.** `KÉZ`: körülbelül 1,4 m távolság, a tárgy használati oldala elérhető, szabad kéz vagy engedélyezett lerakás, közvetlen rálátás. `BESZÉD`: körülbelül 2,2 m, a partner felé fordulás és szabad állópont; a sorban hátul álló NPC-nek nincs elsőbbsége. `NAGY`: körülbelül 1,8 m a fogantyúhoz, szabad mozgatási cél és ütközésmentes teljes út. `OLVAS`: utcai/termi feliratot előbb normál nézetben kell észlelni, majd nagyítható szövegnézetben elolvasni. `NÉZET`: tényleges kamera/ablak/nézőpont felé nézés kell, nem elég a szobába belépni. A küszöböket a játékos kamerájával, látómezejével és mozgásával mérni kell; nincs kitalált, már működő raycast vagy NavMesh.

Az interakciók körülbelül 45–70 fokos rátekintési tartományból is elérhetők legyenek; apró kulcshoz vagy papírhoz külön vizsgálónézet kell. A takarás és a távolság két külön feltétel: falon át nincs átadás; a telefonnal felvett képnél pedig a látható keret számít. NPC-beszédet környezeti zenétől független felirat és beszélőnév kísérjen. A hangjelzést mindig vizuális jel vagy szöveges visszajelzés egészítse ki.

**Gyalogút és ütközés.** Kiinduló próbához 1,2–1,5 m szabad gyalogossáv, kézikocsis fordulónál 1,8–2,2 m hely, beszélgetéshez külön félreálló öböl javasolt. Ezek nem építészeti szabványok vagy végleges méretek. Lépcső, ajtó, láda és NPC ne csípje be a játékost. Mozgatott prop inkább ellenőrzött célhelyre kerüljön, mint kiszámíthatatlan fizikai halomba. A szabad célhely, ajtónyitási ív és NPC-út legyen látható a mozgatás előtt.

**Tömeg és munkapontok.** A sor útvonal és nevekhez kötött pozíciók együttese; nem tömör ütközőfal. Dekorációs járókelő kitér a kritikus ajtó és átadópont elől. A munkapontot lefoglaló NPC az adott jelenet idejére elsőbbséget kap, a másik nyitott küldetés szereplője várakozó pontra megy. A hétköznapi dolgozók terítenek, pakolnak, hazamennek; nem minden háttérember Káelre reagáló poéngép. A helyszín nem lesz erőszakos pálya.

**Mentés és újratöltés.** A stabil feladatállapotból és tartós tényekből épül vissza a helyszín. Egyedi tárgyból egy példány lehet: a kulcs nem lehet egyszerre a résben és Káelnél; a hangfal nem lehet egyszerre a kamrában és az udvaron. Átadásnál a tulajdonosváltás, a propállapot és a küldetésesemény egy logikai ellenőrzőpontba tartozik. Visszatöltéskor nincs új jutalom, új ajánlás vagy újabb vendégjegy. A még el nem kötelezett animáció megszakítása a legközelebbi biztonságos munkapontot állítja vissza; befejezett kárenyhítés nem lesz újra baj. A szcenikai kosz menthető, de leeső részecskét, kamerarázást és NPC-k véletlen mikromozgását nem kell menteni.

**Óra és hozzáférhetőség.** A 11 és 15 kizárólag a közös szerződés diszkrét, előre jelzett cselekvésköltségeit használja; járási/animációs sebesség nem fogyaszt percet. A 11 gyalogútja 5, aláírása 1 szimulációs perc; egy rekesz 2 perc. A 15 állványtolása 2, kulcskeresése 3, név szerinti átadása 1 perc; a lassú kabátonkénti út legalább 12. Az órával egyenlő átadás már késő. Olvasás, távozás, menü és technikai helyreállítás nem fogyaszt helyi percet; normál mentés nem tölt új keretet. Hangirány mellé nyíl/felirat, színkód mellé szó és ikon, kézi tartás mellé kapcsolható használat kell. Nincs kötelező gyors gombnyomás, tökéletes képkocka vagy motorikus sprint. A döntési következmény ettől megmarad.

**Közlekedési mentés.** Busz és fuvar indulása előtt elérhető úti cél, indulási feltétel, csomag és várakozási idő olvasható. A mentés induló- vagy érkezőponton állít vissza, nem üres terepen a jármű alatt. Elhagyott tárgy visszahozható ismert leadóponton; sértetlen, egyszer már jóváhagyott feladatot nem kell újravásárolni vagy újrateljesíteni. A 19/20, valamint a végleges szombati vállalások kizárásait az utazás sem kerüli meg.

## 3. Városi helyszínek: 8 gyártási lap

### 3.1 `loc_city_home` · Káel és Bori lakóháza

**Szülő:** `city_slop_city`; a sűrű lakónegyedbe helyezés javaslat. **Státusz:** szükséges történeti funkció, javasolt épület és alaprajz. **Küldetések:** 01, 08, 21; 27 megbízásának és a szomszédnak a háttere. **Megközelítés:** közterületi gyalogbejárat a városi megállóhálózatról; rakodási megálló a földszintnél. Az emeleti ganghoz nem kell jármű. Kézikocsi és lakóház–bázis kapcsolat gyalog járható; a kocsi faluba juttatása csak külön egyeztetett fuvar/buszcsomag, nem új feladatfeltétel.

| Pont | Játékosút / NPC-munkapont / használat |
| --- | --- |
| `pt.loc_city_home.kitchen` | Káel és Bori közös konyhája; tál-felvétel, megfelelő fedő keresése, Bori füzetes munkahelye. |
| `pt.loc_city_home.neighbor_table` | A tál gazdájának konyhaasztala, vendégszék és fedőpróba; Bori nincs oda teleportálva. |
| `pt.loc_city_home.gallery` | Gang: leltárasztal és külön várakozóhelyek a lakóknak, mellettük folyamatos átjárás. |
| `pt.loc_city_home.flat_doors` | Több lakás csengője; leltári kérdezés kívülről, nem minden lakás teljes belső tere. |
| `pt.loc_city_home.trolley_store` | Kocsi ismert tárolóhelye a földszinten; átvétel és végső összeállítás. |
| `pt.loc_city_home.laundry` | Mosókonyha munkapadja, pokrócleadás és száradó kivehető aljlap. |
| `pt.loc_city_home.entry_wait` | Ilus és a visszaváró lakók padja, a 27 szomszédjának tájékozódási háttere. |

**Jelenetezés és olvashatóság.** A 01 két külön konyhája ugyanazzal a rövid gangszakasszal köthető össze: az első rossz fedő a tálra helyezve láthatóan kicsi. Az oda-vissza út nem jelenetváltással eltüntetett javítás. A 08-ban a megpakolt kocsi a várakozó lakók mellé ér, nem a kijáratot torlaszolja; Ilus ülőhelye és a pokrócok egy képen elférnek. A 21 leltárasztaláról rálátni a lakásajtókra; a nadrágszíj és a valódi heveder külön sziluett. Jénai, lakásszám, mosókonyhatábla és Bori füzete olvasható `OLVAS` nézetben; Káel lakásának pontos címe nem kerül kánonba.

**Feltételek és mozgás.** Konyha/ajtó: `KÉZ+BESZÉD`; átadáskor a tulajdonos jelen van. A cipelés célja egyértelmű munkafelület. Pokróccal legyen szabad gyalogút a mosókonyháig; a takaró nem rontja véletlenszerűen a láthatóságot. Kocsi: `NAGY`, a kerék ne akadjon lépcsőfokon; a szükséges szintváltás külön kézi átemelési pont vagy földszinti út legyen. A gang leltáránál a háttérlakók ne álljanak a felvehető aljlap és a kamera közé. Kapacitáspróba: Bori, Ilus és 2–4 további lakó mellett is maradjon visszafordulás.

**Ütköző feladatok / mentés / reuse.** 08 hibás kötözése addig maradjon látható, amíg ki nem bogozzák; a 21 ne állítsa vissza. 01 tála nem lesz a 21 leltárának véletlenül elvihető tárgya. Bori (`char_roommate`) egy időben csak egy beszélgetést indít, a 31 üzenete automatikus, nem rejtett konyhai találkozó. Köztes adat: `quest.08.local.trolley_binding_state`, `quest.21.local.trolley_parts_state`; közös példány: `shared.cart`; kész eredmény: `fact.21.cart_restored`. Külön tárolóhely kell a hiányos és kész kocsinak. A 27 után új kölcsönjutalom nem jár. Assetigény: B01, B08, B21, B27; ugyanaz a kocsi folytatja a 08/21/22 útvonalat.

### 3.2 `loc_city_music_shop` · Zenebolt és emeleti stúdió

**Szülő:** `city_slop_city`, központi üzletutca javaslat. **Státusz:** funkció szükséges, összevont épület javasolt. **Küldetések:** 04, 09, 10, 17; a 06/24 közös kirakatának fizikai hordozója. **Megközelítés:** közeli városi megálló és gyalogos üzletfront; emeleten stúdióajtó. Lemezt nézni lehet vásárlás nélkül; a stúdióóra egyszeri szívesség.

| Pont | Használat és szereplő |
| --- | --- |
| `pt.loc_city_music_shop.counter` | Bolttulaj munkahelye, címkézendő tokok leadása. |
| `pt.loc_city_music_shop.listening` | Kecske és Káel hallgatópultja, kihúzható szék, fejhallgató, cédulák. |
| `pt.loc_city_music_shop.window_inner` | Kirakati lap belső mozgatási felülete; utcai olvasópárja a transit lapon. |
| `pt.loc_city_music_shop.studio_door` | 09/10 közös óra választásának látható küszöbe; előre hallható a kizárás. |
| `pt.loc_city_music_shop.live_floor` | Takony felállásának helye, Tárnok jeladó pozíciója, rögzítő mikrofon. |
| `pt.loc_city_music_shop.deck` | Kecske kazettamásoló és visszahallgató asztala 10/17-hez. |
| `pt.loc_city_music_shop.playback` | Együtt hallgatható kontrollpont; hanganyag és címke egymás mellett látható. |

**Sajátosság.** 04-nél a két felvétel tokja és Kecske két szerepe fizikailag párosítható; nem kell zeneelméleti vizsgát kitalálni. 09-ben az első egyperces leintés és a teljes nyolcvan másodperces változat ugyanabban a felállásban történik; Tárnok egész teste/jelzése látható legyen Káel helyéről. 10-ben a taps utáni surranás nem üres betöltés: a magnó állapota és a teljes szalagvég visszatekerhető. A dörömbölés rögzített hang, ne valódi elakadt szobai NPC-nek tűnjön. 17 ugyanazt a visszahallgató asztalt használja új stúdióóra vagy új fizetési feltétel nélkül.

**Feltételek és geometria.** `KÉZ` a címkéhez és magnóhoz, `BESZÉD` a tulajhoz; a tulaj pult mögötti pontja nem szabadon megkerülhető rövidítés. Fejhallgatós részhez felirat és lejátszójelző tartozik. A 09 `NÉZET` próbáján Tárnok jele nem lehet mikrofonállvány vagy zenekartag mögött; a jel feliratban is megjelenhet. Szűk lépcsőn a tömeg nem találkozik a felvételi felszereléssel. A stúdióban 4–6 szereplő próbahelyét kell ellenőrizni; a bandatagok száma és Káel hangszeres szerepe nincs ezzel rögzítve.

**Közös tér és állapot.** A 09/10 órájának egyetlen közös foglalása van. Egyik stúdióajtóhoz visszafutva sem indítható a másik felvétel a kizárás után. A 17 külön engedélyezett másolat, nem a 10 eredeti kazettájának törlése. A kirakatnál végzett 06/24 ne foglalja a bolti tulaj munkahelyét. Mentés: óraválasztás, felvételváltozat és címkézett másolat; lejátszási fej pozíciója visszaállhat biztonságos fejezetre. Assetigény: B04, B09, B10, B17; M05 magnó/kazetta azonos megjelenéscsalád, külön tulajdonosadatokkal.

### 3.3 `loc_city_rehearsal_base` · Próba- és raktárbázis

**Szülő:** `city_slop_city`, műhelynegyed javaslat. **Státusz:** a raktár/udvar szükséges, a 02/03 idehelyezése és közös épület javaslat. **Küldetések:** 02, 03, 12; 08 javasolt cuccfelvétele. Nem kijelölt állandó Takony-tulajdon. **Megközelítés:** közterületi kapu, kézikocsival járható rakodóút, városi megálló; a kapunál megállhat más fuvaradó.

| Pont | Használat |
| --- | --- |
| `pt.loc_city_rehearsal_base.gate` | Rakodás érkezőpontja és félreálló fuvarhely. |
| `pt.loc_city_rehearsal_base.drum_load` | Tárnok lábdobpakolása, pohárnyi szárnyasanya, fogantyúk. |
| `pt.loc_city_rehearsal_base.drum_repair` | Kabáttal leterített tiszta felület; Tárnok tartja/billenti a dobot. |
| `pt.loc_city_rehearsal_base.photo_wall` | Málló fal, előtte fekete függöny; Nixara és a fotózott emberek. |
| `pt.loc_city_rehearsal_base.photo_camera` | Telefon nézete, ablak visszatükrözése, arcok és háttér ellenőrzése. |
| `pt.loc_city_rehearsal_base.sofa` | Kifakult levehető huzat felvétele és kirázása. |
| `pt.loc_city_rehearsal_base.carpet_yard` | Teljes szőnyeg kiterítése, rossz vég vágása, pedálos csúszáspróba. |
| `pt.loc_city_rehearsal_base.store` | Kész szőnyeg, tok és kábel külön felcímkézett tárolóhelye. |

**Jelenetezés.** 02 poharának kiborulása után az anyák a dobban maradnak; nem hullanak véletlenül a teljes pályára. A javítást kézzel végzett munka és megszámlálható tálca zárja. 03 első rossz képén a fekete ruhák/hajak és háttér összeolvadása, a cigi és az ablakfény két pontja legyen megfigyelhető; utána a világosabb huzat ténylegesen segít. Ez nem olyan sötét pálya, amelyben a játékos sem lát. 12 szőnyegének villás, sérült vége csak a nyitott udvarban terül ki, és a dobteszt alatt is látszik a kifehéredett téglalap.

**Feltételek, útvonalak.** 02 `NAGY` két szereplős fogás, utána `KÉZ`; Tárnok tartópontjához nem kényszerül a játékos a dob geometriájába. 03 `NÉZET` az elkészült képre, `NAGY` a háttér tartására; a képkeret másolata feliratozható, a cigi dekoráció. 12 `NAGY` szőnyegkiterítés, `KÉZ` vágási pont, `NÉZET` elmozduláspróba, a használat biztonságos, célhoz rögzített animáció. Udvari kiinduló prototípushely: teljes szőnyeg plusz két munkás és egy szabad kerülőút. A fotóállvány vagy kábel nem metszheti a raktári útvonalat.

**Párhuzamosság / mentés.** 02 és 03 tetszőleges sorrendű; fotózás közben a dobjavítás elérhető marad, a háttér nem zárja el az egész kaput. Tárnok 02/12 munkahelyei sorosítandók; Nixara külön szobában várhat. 08 tokjai nem nyelik el a 12 kész szőnyegét. Menthető az anyák kiszedése, a jó fotó, a levágott/tesztelt szőnyeg és a kiadási helye. Visszatéréskor a villa nem nő vissza a már levágott részbe. B02, B03, B08, B12; ugyanaz a mentett szőnyeg megy tovább a 22-höz.

### 3.4 `loc_city_printshop` · Alíz nyomdája

**Szülő:** `city_slop_city`, műhelynegyed távolabbi oldala javaslat. **Státusz:** szükséges átvételi és munkatér; Nóri kapujától való valódi távolság kötelező a jelenet értelméhez. **Küldetések:** 16, 19; 24 anyagának eredete. **Megközelítés:** külön utcai bejárat, közeli megálló, gyalogos átvételi pult. Nem közös udvar Nóri közösségi helyével, nincs hátsó átjáró a 20-hoz.

| Pont | Használat |
| --- | --- |
| `pt.loc_city_printshop.entry` | Nyitvatartás és pénteki 16:30–16:45 átvétel olvasható helye. |
| `pt.loc_city_printshop.counter` | Alíz munkapontja, ép nagyítás és próbanyomat átadása. |
| `pt.loc_city_printshop.wet_table` | Friss festékű lapok; a kép és hátlap összeérési helye. |
| `pt.loc_city_printshop.rejects` | Selejtes ívek biztonságos válogatóasztala, ép példány kiemelése. |
| `pt.loc_city_printshop.original_handoff` | Varró személyes átvételi pontja, széthajtott torokcukros doboz. |
| `pt.loc_city_printshop.proof_view` | Leveszik a Takony nevet: előtte/utána nyomat egymás mellett. |

**Staging és feltételek.** 16-ban a friss félmondat képre nyomódása felülnézeti tárgyvizsgálatban is érthető; nem kell éles szemmel apró festékhibát vadászni. A hátlap valóban megfordítható, a feltétel szövege olvasható. A 19 két külön gesztusa látszik: Káel leteszi az emlékpéldány igényét, majd kivárja a javítást és visszakapja az eredetit. `KÉZ` a papírhoz, `OLVAS` mindkét oldalhoz, `BESZÉD` Alízhoz és Varróhoz. A nyomdagép mozgó része háttér, nem szükséges veszélyes gépkezelés. A munkaasztalok előtt maradjon gyalogos körbejárás; egy várakozó NPC ne takarja a javított próbanyomatot.

**Ütközések és állapot.** A 16 és 19 ne írja felül ugyanazt az egyetlen papírt: külön `prop.16.*` és `prop.19.*` példányok. 24 a jó kép **vagy** visszaszerzett felirat forrására épít, nem kell mindkettőt újra elhozni. 19/20 egyazon negyedóra; az átvétel lezárásakor a kizárás az adatforrás szerint történik. Busz, gyorsutazás, jelenet-újratöltés nem tudja a 20-at utólag teljesíteni. Távolság és utazási idő együtt mérendő; ez nem engedély egy harmadik hard fail bevezetésére. Mentés: felirat eltávolítva, eredeti átadva, fotó tiszta/maszatos, ép hátlap megvan. Assetigény B16, B19; M07 nyomatcsalád B24-ben új tartalmú reuse.

### 3.5 `loc_city_community_venue` · Nóri közösségi estje

**Szülő:** `city_slop_city`, központ lakónegyed felőli oldala javaslat. **Státusz:** itt külön épületként javasolt, nem a Kettes Kassza automatikusan közös konyhája. **Küldetések:** 14, 20, 23. **Megközelítés:** utca, saját kapu, városi busz és gyalogút; a nyomda a város másik végén marad.

| Pont | Használat |
| --- | --- |
| `pt.loc_city_community_venue.kitchen_sink` | Konyhások tényleges munkahelye és Káel mosogatása. |
| `pt.loc_city_community_venue.serving` | Nóri merőkanalas osztópontja, várakozó tányérokkal. |
| `pt.loc_city_community_venue.tables` | Étkezőasztalok: elhagyott és munkásnak félretett jegyek külön helyen. |
| `pt.loc_city_community_venue.cashdesk` | Visszaadott jegyek, két névre írt boríték nyilvántartása. |
| `pt.loc_city_community_venue.gate_queue` | 20 sorának érkezése és a két címzett helye. |
| `pt.loc_city_community_venue.gate_handoff` | Személyes kézbeadás, szabad betekintési oldal Káelnek. |
| `pt.loc_city_community_venue.listening_table` | 23 találkozója, előre odakészíthető lejátszó/telefon. |
| `pt.loc_city_community_venue.chair_route` | Székraktár → terem/bejárat út, amely mellett Nóri végighallgatja a számot. |

**Sajátosság.** 14-ben a mosogatónál álló dolgozó látható, amikor Káel az ő jegyét is gazdátlannak venné. A két valóban továbbadható szelvénynek világos eredete lesz; puszta asztalról-felszedés nem kész teljesítés. 20-ban a név a borítékon normál távolságból és nagyítható nézetben is megjelenik; a sor három reménykedője ne szorítsa ki a két címzettet. 23-ban Nóri az asztaltól a kapuig mozog, a játékos pedig utána viszi a felvételt, majd valóban székeket hord. A meghallgatás nem változik automatikus elfogadássá attól, hogy a telefon a helyszínre ér.

**Interakció és navigáció.** Mosogatás `KÉZ`, személyazonosítás `BESZÉD+OLVAS`; a jegyet csak a tényleges címzett kézhez kapása zárja le. A gate_handoff szabad látóterű, a sorban lehet előre-hátra lépni. A 23 lejátszója az ajtóhoz vihető; a székhordó út ne keresztezze a hangforrás/nyitó kapuszárny helyét. Konyhai sor és kapusor külön NPC-hálózat; prototípusban 6–10 háttéremberrel is maradjon használható átadópont. Nem kell tömegszimuláció az egyedi átadásokhoz.

**Ütközések / mentés.** 14 jegyei a 20 névre szóló borítékjaiba kerülnek; nem végtelenül újratermelődő tárgyak. A 20 után a konyhások napi háttérszerepet kaphatnak, új szelvényt nem adnak. 23-at a 34 teljesítése saját ajánlással nyithatja: a gate nem kér kötelező 20-as pecsétet ezen az úton. Nóri a 14 konyhai, a 20 átadási és a 23 meghallgatási helyét nem foglalja egyszerre. Mentés: jegytulajdonosok, átadott borítékok, kiválasztott hanganyag eredete és székhordás biztonságos fázisa. 19/20 kizárása megmarad. B14, B20, B23.

### 3.6 `loc_city_basement_venue` · Varró pinceépülete

**Szülő:** `city_slop_city`, műhely- és lakónegyed határa javaslat. **Státusz:** szükséges kéttermes/közös öltözős térviszony, konkrét épület javaslat. **Küldetés:** 13; a 06 dobozának eredete és 19 téves plakátjának felismerése. A 19 átvétele nem ide költözik. **Megközelítés:** külön utcai bejárat és közeli megálló; kinti átadási hely a közterülettel összekötve.

| Pont | Használat |
| --- | --- |
| `pt.loc_city_basement_venue.outer_wait` | A doboz gazdájának kinti várópontja, nem a tiltott folyosón. |
| `pt.loc_city_basement_venue.check_door` | Ellenőrzött belső ajtó és Csatos kulcsfüzetes munkahelye. |
| `pt.loc_city_basement_venue.shared_dressing` | Közös öltöző küszöbe; Varró itt adja át a dobozt. |
| `pt.loc_city_basement_venue.other_room` | A másik rendezvényterem felismerhető iránya/címe; látszik, hol játszott a vendég. |
| `pt.loc_city_basement_venue.dog_side` | Tacskó rövid, kontrollált cipőfűzőrágó helye. |
| `pt.loc_city_basement_venue.poster_exit` | Kifelé megpillantható készülő műsorlap a Takony nevével. |

**Jelenetezés.** Az eredeti megbízás tényleg néhány lépés: dobozátvétel a küszöbnél → fűző kiszabadítása → kinti tulajdonos. A külön terem és közös öltöző közti kapcsolat térből olvasható, így az indokolatlan kizárás konkrét, nem háttérmagyarázat. A sértett ember munkakárát nem teszi slapstick-poénná a staging; a kutya/felelősséghárítás adja az abszurd részletet. A zenekarnevek nem kapnak politikai dekorációt pusztán Káel ismeretsége miatt.

**Feltételek és pathfinding.** `BESZÉD` az ajtós és Varró, `KÉZ` a fűzőhöz és dobozhoz, `OLVAS/NÉZET` a távozó plakáthoz. A feladat ne követeljen betörést vagy ajtófeltörést: az átadás engedélyezett munkaponton lehetséges. A tacskó rövid mozgásterülete nem zárja le a folyosót, nem üldözés és nem harc. A kinti ember nincs elérhetetlen tömegben; a belső NPC-k őrzési magyarázata és kitérése külön legyen. A doboz kézbeadása és a folyosó ellenőrzése eltérő jog.

**Mentés / reuse.** Visszaadott bakancs és szabad fűző tartós; újratöltés nem küldi vissza a tárgyat a kutyához. A 19 információja a műsorlap észrevételétől a megfelelő helyszínre mutat, nem nyit új pinceküldetést. A 06/13 tulajdonoskapcsolatot a dobozhoz tartozó név köti össze. B13; az ajtó/sor/papír modellcsalád reuse, eltérő jogosultsági tartalommal.

### 3.7 `loc_city_kettes_kassza` · Két jogosultságú koncertépület

**Szülő:** `city_slop_city`, központ és műhelynegyed találkozása javaslat. **Státusz:** a két koncerttér és egymáshoz való viszony szükséges, név és geometria munkaváltozat. **Küldetések:** 07, 15, 25, 26, 27, 28, 29. **Megközelítés:** közös utcai vendégbejárat a közeli megálló felől; külön szolgálati rakodókapu. A vendégzenekar busza a szolgálati oldalon áll meg, Káel nem vezeti.

**Topológia:** utca → jegytípus-ellenőrzés → előtér/kis színpad/ruhatár → külön nagytermi ellenőrzött ajtó → nagytermi nézőtér. A nagytermi színpad és pakoló a szolgálati útból is elérhető, megfelelő munkajoggal. Az előtéri jegy a nagytermi ajtóig visz. Ruhatári elismervény nem belépő; munkavállalás és vendéglista külön igazolás. Ezt felirat, ajtóhelyzet és személyes tájékoztatás együtt mutatja.

| Pont | Játékos/NPC és szükséges szabad tér |
| --- | --- |
| `pt.loc_city_kettes_kassza.street_queue` | Káel sorrendező pontja; előtéri és nagytermi jegyek olvasható elválása. |
| `pt.loc_city_kettes_kassza.ticket_desk` | Feri/Zita ellenőrző munkapont, vendéglista, karszalag. |
| `pt.loc_city_kettes_kassza.foyer_stage` | Előtéri kis színpad, fellépői és valódi közönségoldal. |
| `pt.loc_city_kettes_kassza.cloak_counter` | Pali/Káel pultja, kabát kiadás-bevétel, csengő és sorszám. |
| `pt.loc_city_kettes_kassza.cloak_door` | Nyíló ajtó: 29 hibás nyila itt fordul a fogasok felé. |
| `pt.loc_city_kettes_kassza.rack_gap` | Két guruló állvány közötti rés, kulcs kontrollált végpontja. |
| `pt.loc_city_kettes_kassza.rack_park_a` és `pt.loc_city_kettes_kassza.rack_park_b` | Külön, üres és ellenőrizhető parkolóhelyek az állványoknak. |
| `pt.loc_city_kettes_kassza.key_handoff` | Pali név szerinti átvétele, aláírás és falióra közös látómezőben. |
| `pt.loc_city_kettes_kassza.wall_arrow` | Nyíl rögzített falfelülete; nyitott és csukott ajtónál is az előtéri színpad felé mutat. |
| `pt.loc_city_kettes_kassza.hall_check` | Nagytermi ajtó ellenőrző oldala; előtéri nézőt visszairányít, nem az utcára teleportál. |
| `pt.loc_city_kettes_kassza.program` | 25 valódi kezdésének kiírása, plakátfotó, Nóri visszaigazoló helye. |
| `pt.loc_city_kettes_kassza.friend_coat` | A munkából beeső haver kabátjának kézbeadása a vendégút szélén. |
| `pt.loc_city_kettes_kassza.load_in` | Busz/technikusok rakodókapuja, nem azonos a jegysorral. |
| `pt.loc_city_kettes_kassza.case_block` | 28 kezdeti hibás Takony-tokhalma, mögötte elérendő vendégláda. |
| `pt.loc_city_kettes_kassza.case_wall` | Javított, fal mellé rendezett tokok; kijárat és technikai folyosó szabad. |
| `pt.loc_city_kettes_kassza.main_stage` | Tárnok, Takony és vendégzenekar elkülönített beállási helye. |
| `pt.loc_city_kettes_kassza.audience` | E4 közönségpontja, a 27 szomszédja / 28 haverja mellé állásra alkalmas tér. |

**15: állványrés és határidő.** A zsinór 19:50-kor szakad el, a váltás 20:00; az óra és felirat már a feladatvállaláskor olvasható. Prototípusban a rés körülbelül 15–25 cm, a kulcs látható/fényben felismerhető, de kabátok és kerekek miatt nincs kézi hozzáférés a helyükről. Ezt a vizsgálat szövegesen is elmondja. Az állványok nem a falhoz rögzített fogasok, hanem szemmel látható kerekű, tolható darabok. Mindkét fogantyúhoz oda lehet állni, a két parkolóhelyet előre látni. A gyors ág: két állvány kitolása → hozzáférhető kulcs → Pali átveszi és aláír → Káel felmos. A lassú ág: kabátonkénti kipakolás → váltás → kulcs megtalálása és késői visszaadása. Nem ügyességi időpróba vagy rejtett kulcskeresés: a megoldási módnak van előre olvasható idő- és munkaára. A takarításhoz később is hozzáférhető vödör/felmosó kell; ennek árát Káel munkában rendezi.

**Ruhaátadás.** A 07 tévesen elvett kabátjához gazdaazonosító és ideiglenes fogashely kell. A 26 vendégének kiadott kabátja és szatyrai az ajtóig követhető útvonalon haladnak. A 27 telefont elrakni kéri a szomszéd, nem fényképezés a feladat. A 28 haverkabátja külön személyes átadás a bejárat mellett: ne legyen a vendégzenekar ládáinak része. A 29 három cédula nélküli kabátja megszámlálható és gazdánként címkézhető; nem végtelen ruhaszortírozó minijáték. Pult és gazda közt `KÉZ+BESZÉD`, nyugvó fogasra lerakás, gazdát jelölő szöveg. A ruhatárjegy nem nyitja a nagytermi ajtót.

**Akusztika és rakodás.** A kis színpadról 26 zenéje mellett a csengő rosszul hallható, de a pult vizuális igényjelzőjét a játékos megismerheti. A történeti felismerés után világos munkamegosztás kell, nem állandóan büntető süketség. 28-nál a busz → rakodó → vendégláda → színpad útja és a Takony-tokok fal melletti célpontjai egy térbeli feladványt alkotnak. Káel az összes tokot áthordja; a fizikai rakásból nem lesz ugrálós akadálypálya. Próbához egy hordozó és egy szemből érkező technikus elférését kell mérni. A beállási idő rövidülése és az E1/E4 döntés a küldetésfázishoz kötött, nem véletlen pathfindingkéséshez.

**Mozgás, látvány, tömeg.** `OLVAS` a két jegytípus, program és óra; `NAGY` állvány/tok; `KÉZ` kulcs/kabát; `NÉZET` a nyíl mindkét ajtóállásból. Kezdő terheléspróba: 8–12 előtéri, 12–20 nagytermi dekor-NPC és 3–6 feladatszereplő; a szám csökkenthető. A kritikus sorvezetők egyedi állópontokon vannak. A közönség a kiadó pulthoz oldalról csatlakozik, nem a rack_gap-en keresztül. A hall_check és a rakodó funkciója akkor is elkülönül, ha a belső terek később egy betöltött jelenetben lesznek.

**Megosztott tér és mentés.** 15 állványai a javítás után visszakerülhetnek munkapozícióba, de a kulcs megtalálását nem állítják vissza. 26 nem törli a 15 aláírását. 29 nyila nem csúszik vissza az ajtóra 28 indításakor; a két finálé csak a megfelelő szombati vállalás után él. E1/E2 nem ugyanaz a színpad más felirattal. E4 három eredete külön jogosultságot igazol: Bori jegye, átadott nagytermi műsoridő, Nixara vendéghelye. Mentendő: kulcs helye/átvétel, pultfelelős, sorszám–kabát–gazda párok, nyíl felülete, tokok elrendezési fázisa és belépési jog. Jelenetből kilépni nem bontja a szombati vállalást. Assetigény B07, B15, B25–B29; előtér/nagyterem külön ambient- és feliratcsomag.

### 3.8 `loc_city_transit` · Utcák, kirakat és városi közlekedés

**Szülő:** `city_slop_city`; több összetartozó utcai használati pont, nem egy új csomópont minden település helyett. **Státusz:** szükséges közlekedési háttér, a zenebolti kirakat és megállókapcsolat javaslat. **Küldetések:** 06, 24, 27 közvetlenül; 05/11/18/22/30 és 31–34 utazási háttere, 08 kézikocsis útja. **Megközelítés:** városi gyaloghálózat, központi átszállás, két eltérő vidéki irány; fuvarhoz biztonságos félreálló hely.

| Pont | Használat |
| --- | --- |
| `pt.loc_city_transit.hub` | Központi útirányválasztás, megállónév, buszút és csomagfeltétel. |
| `pt.loc_city_transit.window_near` | A 06 egymásra csúszó plakátjainak külső vizsgálata. |
| `pt.loc_city_transit.window_stop_view` | A 24 javított előtéri feltételeinek távoli olvashatósági próbája. |
| `pt.loc_city_transit.misdirected_stop` | 06 asszonyának utolérési pontja, onnan visszakísérő gyalogút. |
| `pt.loc_city_transit.club_stop` | 27 szomszédjának érkezőhelye a Kettes Kassza közelében. |
| `pt.loc_city_transit.lift_pickup` | Tarhált fuvar felvétele, cél és sofőr igazolása. |
| `pt.loc_city_transit.cart_route` | Lakóház–bázis–koncerthely gyalogos, kézikocsis kapcsolata. |

**Staging.** 06-ban egy normál utcai nézőpontból Nóri estjének neve és Varró címe áll össze téves egységgé; belülről nézve nem elég jóváhagyni. Az asszony a megállóban még elérhető és visszakísérhető, nem reakcióidő alapján veszik el a feladat. 24 ugyanazon kirakat új állapotán a barna szalag éppen a „csak az előtérbe” feltételt takarja. Az új nyomatnál az ár és feltétel közös olvasható blokk; normál távolságú megállónézetből is látható. 27-nél a szomszéd érkező buszmegállója és a vendéglistás kapu rövid, együtt járható út; a bemutatkozás nem csak a busz zárt ajtaján át történik.

**Feltételek és utak.** `OLVAS/NÉZET` mindkét kirakatnézőpont, `BESZÉD` az utolért emberhez, majd követési tempó és várakozás. Kirakatolvasáshoz a fényvisszaverődés nem teheti olvashatatlanná a szöveget. A keresztezésnél egyszerű, kiszámítható gyalogos átkelés kell; járműforgalom nem tesz be új kudarcot. Fuvaradó csak saját felajánlott útját teszi meg, nincs korlátlan taxi. A nyomdához és Nórihoz külön járható útvonal szükséges: utcai összenyomás nem oldhatja fel a 19/20 két távoli célját.

**Mentés / ütközés.** A 24 ugyanazt a kirakatot használhatja, de a 06 nem előfeltétele. Ha 06 nincs kész, a 24 saját tiszta programlapréteget kap; az érintetlen 06 lapjait nem teljesíti vagy javítja visszamenőleg. A két jelenet célzott felülete és aktív rétege külön azonosított, nem versenyez ugyanazon renderer felett. A 27 busz- és NPC-érkezése egyszeri. A 31 üzenet nem a hub felkeresésétől nyílik. A városi ambient nép nem foglalja el a fuvar- és kísérőpontot. B06, B24, B27; közlekedési alapkészlet B05/B11/B18/B22/B30/B31–B34-hez is kell.

## 4. Völgyi helyszínek: 5 gyártási lap

### 4.1 `loc_valley_village_hall` · Faluház, iroda és fedett udvar

**Szülő:** `village_02`. **Státusz:** visszatérő faluházi funkció szükséges; konkrét alaprajz és méretek javaslat. **Küldetések:** 05, 11, 18, 22, 30. **Megközelítés:** megállótól és a pályaszéli gyalogúttól jelzett irodabejárat; fuvar a ház mellett megállhat. A tető a 11 kocsmai indulópontjáról felismerhető.

| Pont | Használat / NPC-munkapont |
| --- | --- |
| `pt.loc_valley_village_hall.office` | Éva asztala: kulcs, tiszta foglalási példány, személyes aláírás. |
| `pt.loc_valley_village_hall.office_entry` | Nyitott iroda 05 kutyáihoz, 11 irány- és zárásjelzése. |
| `pt.loc_valley_village_hall.spill` | Virslis irattálca és felmosható folt; az iratoknak külön száraz hely. |
| `pt.loc_valley_village_hall.scarred_floor` | Két régi dobkarc a teremben; Kádé bemutatási pontja. |
| `pt.loc_valley_village_hall.courtyard_test` | 18 mikrofonos próbája és az utcának tett helyesbítés. |
| `pt.loc_valley_village_hall.kitchen_door` | Az udvarra kifelé nyíló konyhaajtó teljes nyitási íve. |
| `pt.loc_valley_village_hall.drum_old` | 22 első krétarajza, dobosszék az ajtó útjában. |
| `pt.loc_valley_village_hall.drum_safe` | Új, minden ajtótól szabad dobhely, két felületalternatívával. |
| `pt.loc_valley_village_hall.stage_storage` | Raktári érdes dobogólap, kocsival járható kijárat. |
| `pt.loc_valley_village_hall.speaker` | Egy kölcsön hangfal, két segítővel forgatható hely. |
| `pt.loc_valley_village_hall.open_audience` | 30 kezdeti fedetlen közönségtere a hangfal előtt. |
| `pt.loc_valley_village_hall.covered_audience` | Tető alatti közönség, kezdetben a hangfal mögött. |
| `pt.loc_valley_village_hall.listen_helper` | Káel és a tombolás asszony közös fülelő/jelző pontja. |
| `pt.loc_valley_village_hall.roof_edge` | Látható esőhatár, szabad átjáró a fedett részbe. |

**05 és 11 staging.** A két kutya rövid, kontrollált áthaladást kap; nincs üldözés. Tálca, zsíros irat és tiszta példány külön állapot. A teremkarcok az iroda után ugyanazon látogatás részeként elérhetők. A 11 irodája nem utólag eldugott ajtó: tető → útjel → irodafelirat → Éva asztala a tájékozódási lánc. A közös javaslat szerint gyalog 17:55-re érkeznek, 1 szimulációs perces aláírással 17:56-kor sikerül a hosszabbítás. A 18:00 vagy későbbi aláírás késő. A tánccsoport bőröndje és átvett terem/udvar látható következmény, nem büntető ellenségcsoport.

**22: konyhaajtó → dobhely.** A kifelé nyíló ajtó tényleges íve metszi a régi krétarajzra tett dobosszéket. Prototípusigény: kb. 0,9–1,1 m ajtószárny és két lépéshez kb. 1,3–1,7 m oldalhely; mindkettő mérendő, nem elfogadott méret. A játékos előbb látja a hibás felállást és a próbakinyitást, utána az egész dobhelyet jelöli át. Az összes releváns ajtó kipróbálható a végleges igen előtt; a raktárajtó se üssön az új helyre. A 12 szőnyege **vagy** a 21 kész kocsijával kihozott **helyi érdes dobogólap** fogja a lábdobot. A kocsi nem maga a színpad, a lap nem városi vásárlás.

**30: tető → eső → hangfal.** Először a közönség a hangfal előtt áll, az eső a tető alatti oldalra/hátsó zónába viszi. A tető széle és a hangfal iránya közös nézetből érthető. Káel lemegy az asszony mellé, onnan ellenőriz; két segítő forgatja a hangfalat, a kábel útja engedi a fordulást. A gitár és ének külön hangréteg, de nem kell hangmérnöki tudás vagy valós akusztikai szimuláció. Az asszony érthetően visszaüvöltött refrénje és a felirat igazolja a helyrehozást. A tömeg a tető alá több rövid úton érkezik, Káelnek marad szabad sáv. Eső nem ad véletlen elcsúszásos bukást.

**Interakció / pathfinding.** 05/11 `BESZÉD+KÉZ`; 22 `NAGY+NÉZET`; 30 a hallgatóponton `BESZÉD+NÉZET`, majd jelzés. Az ajtóívet és mozgatási célokat előre láthatóan kell megmutatni. Kiinduló próba 10–16 háttérnézővel; a tömeg nem foglalhatja az ajtótesztet, raktárutat vagy hangfalforgatást. A szőnyeg/lap lerakása célponthoz kötött, nem precíz fizikapróba.

**Mentés / közös tér.** 11 bukásakor terem és udvar együtt elveszik; hátulról belépni nem menti meg a foglalást. 18 után a `shared.valley_speaker` a segítő kamrájában áll, 22/30-ra egyszer adják ki. Köztes mezőjavaslat: `quest.22.local.drum_surface_source`; kész eredmény a manifest `fact.22.courtyard_layout_tested`. Mentendő az ajtóteszt, új dobhely, felületforrás, hangfal helye/iránya, esőfázis és közönségzóna. 22 után a városi busz sem nyit második szombati finálét. B05, B11, B18, B22, B30.

### 4.2 `loc_valley_pub` · Kocsma és szódás pince

**Szülő:** `village_02`. **Státusz:** 11 rakodási kitérője, nem új koncerthely. **Küldetés:** 11. **Megközelítés:** fuvar megáll az út mellett, a kocsitól látszik a faluház teteje és a pályaszéli út kezdete. Pince és gyalogos kijárat külön irány.

| Pont | Használat |
| --- | --- |
| `pt.loc_valley_pub.pull_in` | Sofőr magyarázata; 17:50 és 18:00 tétjének kiírása. |
| `pt.loc_valley_pub.roof_view` | Faluháztetőre és nyitott útirányra szabad rálátás. |
| `pt.loc_valley_pub.crate_stack` | Pontosan hat rekesz, egyrekeszes fogás. |
| `pt.loc_valley_pub.cellar_top` | Belátható pincelejárat és kapaszkodó. |
| `pt.loc_valley_pub.cellar_drop` | Rekeszek számlálható célhelye 0–6-ig. |
| `pt.loc_valley_pub.walk_departure` | Nyitott kijárat a pályaszéli gyalogútra. |

**Egyedi staging.** A sofőr alatt a hat rekesz, pincelejárat és távoli tető megmutatható. A „segítek, akkor hamarabb indulunk” téves következtetés a baj; nincs véletlenül keresztbe guruló hordó vagy utólag lezárt gyalogút. Egy rekesz: fogás → kontrollált lemenet → célhely → üres visszaút. A közös szerződés szerint rekeszenként 2 szimulációs perc, összesen legalább 12; az ötödik után 18:00-kor már bukott a foglalás. Az előre közölt költséget a motorikus gyorsaság nem csökkenti. A teljes lehordás és fuvar is késik; a maradék udvarias segítség nem nyitja vissza E3-at.

**Feltételek.** `NAGY` a rekesz, `BESZÉD` a sofőr, `NÉZET` a tető/útjel. Két rekesz egyszerre felvétele nem kerülheti meg a költséget. Lépcsőn a sofőr és dekor-NPC nem megy szembe, a rekesz nem esik át a fokon. Munkafény, kontrasztos él, kamerakímélő forduló kell. Segédmódban a hordás összevonható, a kijelzett szimulációs ár megmarad.

**Mentés / megszakítás.** `quest.11.local` alatt őrzendő a rekeszszám, költségtokenek, helyi óra, fuvarfázis; a tartott rekesz a kézben vagy a biztonságos célhelyen legyen, egyszer. A gyalogút hordás közben is nyitott: az addig elköltött percek maradnak. Részleges hordás utáni gyalogút a közös költségekből számolható: egy rekesz után 17:58-as aláírás még belefér; kettő után 18:00 már késő. Az előzetes visszajelzés ezt is közölje, nem kell új tilalmat kitalálni. B11; pince, rekesz és lépcső dekorációja reuse, a hat rekesz saját logikai készlet.

### 4.3 `loc_valley_pitch_path` · Ötperces út a focipálya mellett

**Szülő:** `village_02`. **Státusz:** 11 szükséges nyitott útja, körülbelül öt történeti perccel. **Küldetés:** 11. **Megközelítés:** kocsmai megállástól a pálya oldala mentén közvetlenül a faluház irodájához; nincs kerítésmászás vagy pályakapukulcs.

| Pont | Használat |
| --- | --- |
| `pt.loc_valley_pitch_path.start` | A kocsmai walk_departure folytatása, látható célirány. |
| `pt.loc_valley_pitch_path.pitch_edge` | Pálya melletti gyalogossáv a játéktértől külön. |
| `pt.loc_valley_pitch_path.turn_marker` | Felismerhető forduló, újra látható tető/irodairány. |
| `pt.loc_valley_pitch_path.office_approach` | Éva irodájának elülső bejárata. |

**Öt perc értelmezése.** Az út műveletköltsége 5 szimulációs perc, az aláírásé további 1. Ez nem öt valós perces kötelező futás, és nem automatikusan 300 Unity-méter. A blokkváz több felismerhető szakaszt közvetíthet, az utazás átugrása ugyanazt az ötperces tokent számolja. A token a kijelzett útvállaláshoz kötött, egyszer vonódik le; ismételt céljelölés, megállás vagy lassú haladás nem számol új perceket. Fizikai bejárásnál a kamera és út kényelmét kell mérni, nem az aláírás megmentéséhez szükséges sprintet.

**Tájékozódás / mozgás.** Kerítés, kapuoszlop, tető és irodafelirat egymást váltó jelek. `NÉZET` a cél felismerésére, `OLVAS` a táblák köznyelvi szövegére. Pályaszéli háttérgyalogosok kitérnek, labdavisszahozás, kutyakergetés vagy rejtett ajtó nem lesz új feltétel. Az iroda nem a raktár hátoldala. Segédnyíl elérhető, de a környezetből is olvasható az út.

**Mentés / használat.** Út közbeni visszatöltés legközelebbi biztonságos pontot és ugyanazt a költségtokent állítja vissza, új öt perc levonása nélkül. Távozás nem futtatja tovább a helyi órát. Siker és bukás után is közút marad; a táncosokhoz későn is eljuthat Káel. B11, pályaszéli környezet és útjelzés.

### 4.4 `loc_valley_helper_home` · A segítő háza és kamrája

**Szülő:** `village_02`. **Státusz:** szükséges hangfaltárolás, konkrét lakóház javaslat. **Küldetés:** 18; 22/30 kölcsönfelszerelésének eredete. **Megközelítés:** faluháztól gyalog, két emberrel ládát cipelve járható utca; nem külön hangtechnikai bolt.

| Pont | Használat |
| --- | --- |
| `pt.loc_valley_helper_home.street_hearing` | Ablakból visszakiáltó helyiek iránya, a 18 bemondása hallótávolban. |
| `pt.loc_valley_helper_home.gate` | Köztes biztonságos ládalerakás. |
| `pt.loc_valley_helper_home.pantry_door` | Segítő nyit/zár; a tulajdonosi jog látható. |
| `pt.loc_valley_helper_home.speaker_store` | Egyetlen láda száraz tárolóhelye szombatig. |

**Staging és feltételek.** A helyesbítés még a faluházi mikrofonba hangzik, utána Káel hazáig viszi a ládát. A nyitott kamra mutatja a berakást, a segítő utána zárja. `NAGY` közös cipelés, `BESZÉD` a segítőhöz, `NÉZET` a zárásra. A kapu/küszöb méretét a hordozott ládával kell próbálni; nincs ügyességi forgatás, láthatatlan elakadás vagy kertkapuban bolyongó tömeg. Az ablakból kérdező helyiek hétköznapi érdeklődők, nem állandó közönség.

**Mentés / közös prop.** `shared.valley_speaker` helye a kamra, kész kimenet `fact.18.speaker_stored_with_helper`. A 22 érvényes útja a rögzített letétből kapja vissza; kamranyitogatás nem kerülheti meg a bukott 11-et. A 30-ra ugyanaz a láda kerül az udvarra, nem másodpéldány. A parti felszerelés külön kölcsön. B18, B22, B30; ugyanaz a M15 modellcsalád, külön állapotadatok.

### 4.5 `loc_valley_transit` · Falusi megálló és fuvarpont

**Szülő:** `village_02`. **Státusz:** szükséges közlekedési háttér, konkrét megállóhely javaslat. **Küldetések:** 05, 11, 18, 22, 30. **Megközelítés:** SlopCity északi útága és meglévő faluközi összekötő; a parti ág teljesítése nem előfeltétel.

| Pont | Használat |
| --- | --- |
| `pt.loc_valley_transit.bus_stop` | Érkező/induló oldal, olvasható irány. |
| `pt.loc_valley_transit.hall_walk` | Szabad gyalogkapcsolat a faluházhoz. |
| `pt.loc_valley_transit.pub_lift` | A 11 konkrét fuvarja a pub pull_in pontjához kapcsolódik. |
| `pt.loc_valley_transit.hall_lift` | Más látogatások fuvarja a faluháznál. |
| `pt.loc_valley_transit.cargo` | Szőnyeg/kocsi egyeztetett csomagátadása. |

**Használat.** `BESZÉD` sofőr/fuvaradó, `OLVAS` útirány, `NAGY` csomag. A busz nem takarja az irodajelzést. A 11 helyzete a kocsmánál indul, nem plusz last-minute rohanás egy távoli megállóból. A 22 kocsis alternatívája egyeztetett csomag vagy fuvar, nem fizetős akadály a szőnyeg helyett. A 30 végén SlopCityben már lement a Vakáram; a visszabusz nem nyit párhuzamos finálét.

**Mozgás / mentés.** Kis várakozó csoport és szabad felszállási hely, csomaggal is járható átvezetés. A járókelők nem blokkolják a rakodást. Visszatöltés induló/érkező oldalra, ugyanazzal a rakomány- és fuvarállapottal. Nincs vezetési cél. A látkép és faluházi irányok ugyanahhoz a faluhoz kötik a pontokat. B05, B11, B18, B22, B30 közlekedési reuse.

## 5. Parti helyszínek: 4 gyártási lap

### 5.1 `loc_coast_fish_yard` · Halasudvar és rakodóhely

**Szülő:** `village_01`. **Státusz:** a parti ág felhasználói irány, e konkrét udvar és jelenetezés javaslat. **Küldetés:** 31. **Megközelítés:** parti megállótól rövid jelzett gyalogút; Pista járműve a rakodókapunál. Káel kísérő/rakodó, Pista vezet a közösségi házig és a vállalt visszaúton.

| Pont | Használat |
| --- | --- |
| `pt.loc_coast_fish_yard.gate` | Pista fogadópontja és munkaismertetése. |
| `pt.loc_coast_fish_yard.dirty_pack` | Halas csomagolás külön kupaca, innen az ingyen rongy. |
| `pt.loc_coast_fish_yard.clean_gear` | Száraz kölcsöncucc tiszta lerakóhelye. |
| `pt.loc_coast_fish_yard.case_clean` | Üres tok törlési/szellőztetési munkapadja. |
| `pt.loc_coast_fish_yard.blanket` | Pista tiszta pokrócának átadása. |
| `pt.loc_coast_fish_yard.load` | Közös emelés és rakományrögzítés. |
| `pt.loc_coast_fish_yard.waste` | Rongy és csomagolás elkülönített gyűjtése. |

**Egyedi staging.** A rongy halas eredete tárolási környezetből és szövegből felismerhető. A csomagolás-előkészítés egyszeri jeleneteseménye játssza le Káel melléfogását, nem a játékosnak kell rossz rongyot keresnie. A fogantyúnál kibuggyanó hideg csepp közelnézettel és szöveggel érzékelhető. Előbb a száraz felszerelést veszik ki, utána az **üres tokot** törlik/szellőztetik; nem mosnak el működő elektronikát. Tiszta és koszos asztal külön van. A halas munka normális helyi megélhetés, nem minden helyi ember koszpoén.

**Feltételek / mozgatás.** `KÉZ` rongy/törlés, `NAGY` tok/emelés, `BESZÉD` Pista. Munkapad mindkét oldala és jármű melletti állópont elérhető; a rakodó jármű nem üt el járókelőt. Nincs szagtér-szimulációs igény: tokvariáns, csepp és NPC-reakció elég. A tiszta pokróc névvel visszaadandó kölcsön, nem Káel új tulajdona.

**Mentés / reuse.** Száraz cucc külön, rongy a gyűjtőben, tok tiszta, pokróc betéve, rakomány leadva: mentett lépések. Indulás csak kész rakodás után. Tok a kézben/földön/járműben/leadva közül egyszer egy helyen. Kimenet `fact.31.clean_case_delivered`, visszaútjog `fact.31.coastal_return_ride_earned`. B31; parti hangfal külön prop a völgyi ládától.

### 5.2 `loc_coast_community_house` · Konyha és közös étkező

**Szülő:** `village_01`. **Státusz:** javasolt, a 31/32 történeti funkciójához szükséges. **Küldetések:** 31 érkezése, 32; a 33 konyhai reakciója és 34 beszámolója háttérkapcsolat. **Megközelítés:** Pista rakodópontja és parti megálló felől gyalog; közvetlen ajtó/ablak az udvarra.

| Pont | Használat |
| --- | --- |
| `pt.loc_coast_community_house.delivery` | 31 tiszta tokjának átvétele, onnan udvari hangcucc-út. |
| `pt.loc_coast_community_house.cool_store` | Négy félretett hideg tányér. |
| `pt.loc_coast_community_house.radiator` | Hibás meleg lerakóhely a négy adagnak. |
| `pt.loc_coast_community_house.spill` | Kifolyt lé felmosási helye. |
| `pt.loc_coast_community_house.sink` | Káel mosogatása, Marika munkája és merőkanál-reakciója. |
| `pt.loc_coast_community_house.serving` | Ép adagok kiadása, hibás négy tányér elkülönítése. |
| `pt.loc_coast_community_house.tables` | Terítés, evők, végén Káel saját tányérja. |
| `pt.loc_coast_community_house.window` | Udvari bemondás hallgatása, párkányütés. |
| `pt.loc_coast_community_house.kitchen_door` | Ugyanaz az udvari ajtó, amely mellett a kameraasztal áll. |

**32 staging.** Négy megszámlálható tányér; hideg tároló és radiátor külön sziluett/felirat. Tálalás-előkészítés indítja egyszer Káel hibás melegítését. Szilárd → megolvadt variáns elég, folyadékszimuláció nem szükséges. Marika számon tartja a négy hiányzó adagot. Káel leszedi, feltöröl, az ép adagokat osztja és végigmosogat; saját tányérját a végén kapja. A hibás ételt Marika későbbre rendezi, nem Káel lesz hirtelen szakács. `KÉZ` tányér/törlés/terítés, `BESZÉD` Marika, `NÉZET` a radiátoros változás.

**Párhuzamos 32/33.** A konyhaablak hallótávolban van az udvari mikrofontól. Ha 32 kész, Marika más napi konyhamunkájából reagál a 33 füttyére; ha még nincs kész, az udvari próba nem rendezi át a tányérokat. 32 és 33 nem lesznek egymás előfeltételei. A fütty rövid/tompított hang és `[visszacsatol a mikrofon]` felirat; a merőkanál és párkányütés látható. Marika mosogató–osztópont–ablak útja szabad; háttérsegítők nem állnak a konyhaajtóban.

**Mentés / reuse.** Négy félretett tányér állapota és az ép adagok kiszolgálási csoportja elkülönül. A fázis és kész munkalépés mentődik, nem vízcseppek. A kész kimenet `fact.32.meal_service_and_washing_finished`; a takarítás köztes adata `quest.32.local` alatt marad. 31 leadása nem ad újra próbajogot minden belépéskor. B31–B34 kapcsolódó konyhai elemek; városi konyhamodellek reuse más ételvariánsokkal és elrendezéssel.

### 5.3 `loc_coast_rehearsal_yard` · Udvari próba és kameraasztal

**Szülő:** `village_01`, közösségi ház udvara. **Státusz:** javasolt hétköznapi próba, nem új szombati foglalás. **Küldetések:** 33, 34. **Megközelítés:** konyhaajtóból és külső rakodási gyalogútról; a megállótól házon kívül is elérhető. A működő 32-es konyhát nem vágja ketté a felszerelésút.

| Pont | Használat |
| --- | --- |
| `pt.loc_coast_rehearsal_yard.speaker` | Pista/Lali hangfal- és hangerő-munkapontja, látható irány. |
| `pt.loc_coast_rehearsal_yard.mic_bad` | Kezdeti visszacsatoló mikrofonhely. |
| `pt.loc_coast_rehearsal_yard.mic_safe` | Pista által jelzett javított hely a hangfalhoz képest. |
| `pt.loc_coast_rehearsal_yard.cable_route` | Rendezhető kábelút a járósáv mellett. |
| `pt.loc_coast_rehearsal_yard.rear_listen` | Káel hátsó hallgatási és intő pontja. |
| `pt.loc_coast_rehearsal_yard.window_listen` | Marika konyhaablakának külső iránya. |
| `pt.loc_coast_rehearsal_yard.band_frame` | 34 hangszersemleges Takony-felállása és képkivágása. |
| `pt.loc_coast_rehearsal_yard.table_bad` | Ajtót szűkítő asztal, telefon az abroszon. |
| `pt.loc_coast_rehearsal_yard.table_clear` | Lali első húzásának célja; az ajtó szabad, telefon elfordul. |
| `pt.loc_coast_rehearsal_yard.camera_safe` | Második felvétel ellenőrzött telefonállása kölcsön felületen. |
| `pt.loc_coast_rehearsal_yard.screen_check` | Lali a kijelző mögött, Káel sorban mutatja a képbe férő embereket. |
| `pt.loc_coast_rehearsal_yard.playback` | Eleje/vége visszahallgatása, Marika telefonhívása és Pista beszámolója. |

**33 térfeladata.** Hangfal és rossz mikrofonhely közös nézetből felismerhető. A hangpróba-indítás egyszeri jelenete játssza Káel ráhangosítását, Pista külön leállítja. Utána Káel utasításra áthordja az állványt és a gyalogút mellé rendezi a kábelt. Hátsó hallgatópont és konyhaablak-visszajelzés együtt igazolja a próbát. A jó elrendezés jelenethez jóváhagyott beállítás: nem általános ígéret minden valódi mikrofon visszacsatolásmentességére. Lali felfelé néző gombja szereplői tévhit, nem technikai oktatás.

**34: ajtó → asztal → kamera.** Az asztal eleinte szűkíti a konyhaajtót, Lali ezért húzza el. Az abroszon elforduló telefon megfigyelhető. Első kép: Lali nadrágjának hátulja dominál, mögötte a banda hallható. Másodiknál az ajtó eleve szabad, az asztal/telefon jó helye ellenőrizhető; Lali a kijelző mögött marad, nem a lencse előtt. A `band_frame` szereplői mind beleférnek; Káel hangszeres szerepét e lap nem dönti el. Ellenőrzés után Káel visszaáll saját semleges bandapontjára. Telefon Marikáé, nincs új állványvásárlás vagy ajándék telefon.

**Interakció / láthatóság.** `NAGY` asztal/állvány, `KÉZ` kábel/telefon, `NÉZET` élőkép/lejátszás, `BESZÉD` utasítás/jel. A jó felvételnél minden szükséges szereplő látszik, egész rövid szám hallható és közös a befejezés. Kijelölt jó felület, keretsegéd és léptethető kamerahely elég; nem pixelpontos fotós teszt. 33 javításáig Pista külön váróponton tartja a helyieket. Utána 4–8 hallgató mellett is szabad a járó-/kábelút; 34 kameráján nem sétál át véletlen háttér-NPC.

**Mentés / ütközés.** 33 kábelrendje és jó mikrofonja megmarad 34-ben. Lali asztalmozgatása egyszer ront; újratöltés nem forgatja el a jó kamerát. Köztes videóállapot `quest.34.local`, kész eredmény `fact.34.complete_rehearsal_video`, ajánlás külön `fact.34.coastal_recommendation_delivered`. A 23 ezeket fogadja önálló útként; a 24 kizárása és szombati lezárás érvényes, 20 nem lesz visszamenőleg teljesített. B33, B34; a völgyi modellekkel lehetséges reuse, külön propokkal.

### 5.4 `loc_coast_transit` · Parti megálló és Pista fuvarja

**Szülő:** `village_01`. **Státusz:** szükséges közlekedési háttér, konkrét pontok javaslat. **Küldetések:** 31–34. **Megközelítés:** SlopCity parti útága; faluközi út a már meglévő völgyi kapcsolathoz tartozik.

| Pont | Használat |
| --- | --- |
| `pt.loc_coast_transit.stop` | Parti megálló, céljelzés és gyalogos irányok. |
| `pt.loc_coast_transit.fish_walk` | Halasudvarhoz vezető út. |
| `pt.loc_coast_transit.house_walk` | Közösségi házhoz/udvarhoz vezető út. |
| `pt.loc_coast_transit.pista_pickup` | Pista találkozója és vállalt visszaút indulása. |
| `pt.loc_coast_transit.city_drop` | Városi leadási cél hivatkozása a city_transit lift_pickup pontra. |

**Használat és olvashatóság.** A 31 Bori automatikus üzenetétől nyílik 02/03 első sikerére; nem kell a megállóban rejtett NPC-t találni. Megállótól az udvar gyalogos út, nagy felszerelést Pista visz. A ledolgozott visszaút jogát 31 adja, 34 lezárása a vállalt városi fuvarral mutatja. Táblák és menetrend köznyelviek, a helyi beszéd tájszólásos és érthető. A falusias hang nem olvashatatlan célleírás.

**Feltételek / mozgás / mentés.** `OLVAS` útirány, `BESZÉD` sofőr/Pista, külön utas- és rakodóoldal. Kis helyi várakozó csoport, szabad felszállás és csomaghely; nincs láthatatlan útdíj, taxi vagy vezetés. Mentés induló/érkezőponton, a jó videó és visszaútjog megőrzésével. 34 → 23 visszatérés nem kér stúdióórát vagy a 20 teljesítését. B31–B34 közlekedési reuse.

## 6. Rövid assetigény-jegyzék

Minden azonosító **igény**, nem fájl vagy GUID. A javasolt minimum szürke geometria, olvasható UI, tárgyállapot-váltás és a célhoz szükséges hang/felirat. A díszítés, többrétegű anyag, finom fizika és teljes VO későbbi gyártási változat. A felirat és az információt hordozó UI nem elhagyható akkor sem, ha nincs VO. A valós vagy mintavételezett zenék felhasználhatóságát külön kell igazolni; e lista nem állítja, hogy rendelkezésre állnak.

### 6.1 Modell- és környezetcsaládok

| ID | Elkészítési/beszerzési igény és fontos variáns |
| --- | --- |
| M00 | Káel és NPC-k szerep szerint megkülönböztethető karakter/ruha/rig igénye; végleges arculat nélkül. Bori hivatkozása `char_roommate`; meglévő stabil karakter-ID-k maradnak. |
| M01 | Jénai aljak és két eltérő méretű fedő; rosszul illő és összeillő lerakás. |
| M02 | Bori füzete, íróeszköz, telefonos kontaktlista; szívesség- és leltárnézet. |
| M03 | Lábdob előlapi nyílással, pohár, szárnyasanyák, tiszta gyűjtőtálca, leteríthető kabát. |
| M04 | Telefon/kijelző, fekete függöny, kifakult huzat, kanapé, málló fal és tükröző ablak. |
| M05 | Hallgatópult, fejhallgató, tokok/cédulák; magnó, kétoldalas kazetta, eredeti és másolat, olvasható időjel. |
| M06 | Egy kézikocsi kivehető béléssel, aljlappal és hevederrel; kábelcsomó, pokrócok, téves nadrágszíj. |
| M07 | Kétoldalas próbanyomat, fotónagyítás, selejt, torokcukros doboz belső felirata, javított eredeti. |
| M08 | Konyhai mosogató, edény/tál/kanál, étkezőasztal, tányér, merőkanál; tiszta és használt variánsok. |
| M09 | Jegy, névre írt boríték, vendéglista, karszalag; előtéri/nagytermi/ruhatári típus láthatóan eltérő. |
| M10 | Ruhatári pult, guruló állványok/kerekek, kabátok, szatyrok, cédulák, kulcs és elszakadt ingyen zsinór. |
| M11 | Különböző felszereléstokok/ládák, fogantyúk és rendezhető fal melletti tárolóhely; nyitott/tiszta/megpakolt variánsok. |
| M12 | Faluházi irattálca, lefedhető fél virsli, tiszta/zsíros irat, kulcs, aláírási lap és régi padlókarcok. |
| M13 | Két átrobogó kutya és a külön tacskó, rövid kontrollált eseményhez; nem harci állatok. |
| M14 | Szőnyegtekercs, sérült vég, ép levágott rész, rászáradt villa/kolbász, vágóeszköz, lábdobteszt. |
| M15 | Kölcsön hangfal, mikrofon/állvány, kábel, kezelőgomb; völgyi és parti külön tárgypéldány. |
| M16 | Hat egyedileg számlált szódásrekesz, palackok és pincetároló; darabszám egyszerű változatokkal is megmutatható. |
| M17 | Pályaszéli út, kerítés/kapuoszlop, faluháztető-sziluett, útjelző és irodafelirat. |
| M18 | Érdes dobogólap, krétajel, dobosszék és ajtónyitási vizsgálati jelölés. |
| M19 | Meleg radiátor, négy kocsonyás tányér szilárd/megfolyt variánssal, ép adagok és elkülönített hibás adagok. |
| M20 | Halas rongy/csomagolás, tiszta pokróc, törlőeszköz és elkülönített gyűjtőhely. |
| M21 | Mozgatható kerti asztal, abrosz és stabil telefonlerakó-felület; kezdeti/elmozdított/jó kameraállás. |
| M22 | Busz és más által vezetett fuvarjármű utas/rakodó pontokkal, vendégzenekari busz; vezethető járműrendszer nélkül. |
| M23 | Mozgatható székek, padok és várakozóhelyek; székhordó/csukott/lerakott variánsok. |
| M24 | Nyíló ajtó, ellenőrző kapu, falióra, csengő, falra/ajtóra tehető nyíl, aláíró munkafelület. |
| M25 | Hangszersemleges zenekari helyfoglalás, később eldöntendő hangszeres modellek és előadóhelyek; Káel posztja nyitott. |
| M26 | Külön kis előtéri és nagytermi színpad, közönségszegély, alap fény; a két színpad nem ugyanaz más címkével. |
| M27 | Felmosó, vödör, rongy, kézmosási/mosogatási kellék, biztonságos cipelési munkafelületek. |
| M28 | Moduláris épület/udvar/utca/belső tér igénye a 17 helyszínhez, lépcsővel/tetővel és szabad járóutakkal; nincs új település. |
| M29 | Munkavédelmi bakancs, kilógó cipőfűző és leragasztott cipősdoboz; rágott/szabad/visszaadott állapot. |

### 6.2 Animáció, hang, VFX és szöveg

| ID | Típus és igény |
| --- | --- |
| A00 | Alap beszéd, figyelés, rövid gesztus, félreállás, várakozás; minden küldetés. |
| A01 | Tárgy kézbeadása és lerakása: tulajdonos és átvevő összehangolt, megszakítható biztonságos ponttal. |
| A02 | Egyszemélyes cipelés: tál, doboz, kabát, rekesz, szék, tok; formához illő fogás. |
| A03 | Két ember közös emelése/tartása/forgatása: dob, hangfal, tok. |
| A04 | Térdelés, kézi keresés, dobba nyúlás, kötélbontás, hozzáférhető kulcs felvétele. |
| A05 | Huzat kirázása, háttér tartása, sajtófotós beállás. |
| A06 | Papír megfordítása, cédulázás, aláírás, jegy/boríték névellenőrzése. |
| A07 | Hangszersemleges előadói blokk, Tárnok beintése/leintése, közös számvég; hangszeres kiosztás későbbi döntés. |
| A08 | Magnó/telefon használata, lejátszás/visszatekerés, képellenőrzés, hívás. |
| A09 | Kocsi tolása, ki-/bekötés és összeállítás; a kocsi nem motoros jármű. |
| A10 | Mosogatás, felmosás, terítés, adagkiadás, villamosás; rövidíthető ismétlőmunka. |
| A11 | Kutyák átfutása, tacskó fűzőrágása/elengedése; megfogás/harc nélkül. |
| A12 | Guruló állvány kontrollált kitolása és parkolása, kabátonkénti lassú út. |
| A13 | Fülelés, hátról intés, hüvelykujj-jel, párkányütés, érthető visszaéneklés. |
| A14 | Sorba állás, tető alá húzódás, szabadon hagyott munkasáv, taps, visszatapsolás. |
| A15 | Asztalhúzás, abrosz/telefon elfordulása, jó kameraállás beállítása. |
| A16 | Szőnyeg kiterítés/vágás, új dobhely rajzolása, ajtópróba és szék feldőlése. |
| S00 | Régiónként elkülönülő városi/völgyi/parti ambient, beltéri-kültéri váltás; minden küldetés. |
| S01 | Dialógus/VO-igény, változatok és feliratszinkron; VO nélkül is végigjátszható. |
| S02 | Dobban csörgő anyák, pohárborulás, pedálteszt és felületi csúszás. |
| S03 | Rövid Takony-/Kuru-/vendégkoncert-anyag és eleje/vége; jogtisztázandó, végleges zene nincs igazolva. |
| S04 | Kazetta surranása, taps, felvételbeli ajtódörömbölés/csapódás, visszatekerés. |
| S05 | Konyha: mosogató, edény, merőkanál, tál/fedő, terítés; információs és ambient réteg külön. |
| S06 | Klub: nagytermi basszus, előtéri zene, ruhatári csengő, közönség; egymástól állítható. |
| S07 | Rövid kutyás esemény hangja/öklendezésutalás, mérsékelhető, információ felirattal pótolva. |
| S08 | Eső a tetőn és nyitott részen, falusi közönség és érthető refrén. |
| S09 | Rövid tompított visszacsatolásjel, leállás és tiszta próbamondat; nincs fájdalmas hangerőfeltétel. |
| S10 | Nedves rongy/csepp és tokletörlés; szag helyett tárgyi és beszélt visszajelzés. |
| S11 | Telefonos felvétel, hibás/jó videó, hívás és visszahallgatás; UI-jel külön. |
| S12 | Kocsi/állvány kereke, kabátsúrlódás, lépcsős rekeszhordás, asztalmozgatás. |
| S13 | Papír, nyomda és próbanyomat; géphang nem fedi a feltétel felolvasását. |
| V01 | Kosz/nedves felület, törlés, zsíros karika/folt állapotváltása; dekál/variáns elég, folyadékszimuláció extra. |
| V02 | Friss festék átkerülése a fotóra, tiszta/maszatos képvariáns. |
| V03 | Eső/tetőhatár és nedvesebb külső tér; esőintenzitás csökkenthető. |
| V04 | Fotókijelző/képkeret, opcionális vaku; villanás nem szükséges információ. |
| V05 | Krétarajz és ajtóív szemléltetése; nem végleges világban lebegő fejlesztői gizmo. |
| V06 | Visszacsatolás látható kijelzése és mikrofon állapotjelzője; hang nélkül is érthető. |
| V07 | Magnó/telefon felvételi és lejátszási állapotjel, teljes/hiányos anyag megkülönböztetése. |
| T00 | Köznyelvi objektív cél, munkalépés, napló, státusz és hozzáférhető interakcióige; minden küldetés. |
| T01 | Q-lapok stabil `Qxx.D...` dialógussorai és választásai; beszélőnév/irány, visszanézhető felirat. |
| T02 | Tárgyvizsgálati szöveg: tulajdonos, darabszám, hibás/jó állapot, hiányzó feltétel. |
| T03 | Jegy- és ruhatárjog: előtér/nagyterem/cédula/név szerinti vendéghely; szín mellett szó/ikon. |
| T04 | 11/15 óra, határ és előre közölt műveletköltség; egyenlő határidő már késő. |
| T05 | Zenekari szerepek, kazettaoldal és tulajdonosi/engedélyezett másolatcímke. |
| T06 | Plakát/kirakat/műsorlap javított és hibás variánsai, valódi kezdés, látható jegyfeltétel. |
| T07 | Nem beszélt információs hang felirata: csörgés, felvett ajtó, csengő, fütty, refrén. |
| T08 | Kizárási, végleges foglalási és fináléválasztási szöveg, konkrét elvesző lehetőséggel. |
| T09 | Megálló, busz/fuvar célirány, találkozópont, csomag és visszaútjog; munkanév cserélhető. |

**B00 minden B01–B34 kötelező közös alapja:** M00/M28, A00/A01, S00/S01, T00/T01/T02. Az egyedi csomagtábla az ezen felüli igényt sorolja. A VFX hiánya egy sorban azt jelenti, hogy egyedi effekt nem szükséges a legkisebb változathoz. A szöveget a küldetéslap írja, az itt felsorolt T-kód a gyártási tartalomtípus, nem új dialógus-sorszám.

## 7. A 34 prop- és assetcsomag

A táblában a `prop.xx.*` a lokális kellékcsalád rövidítése. Megosztott tárgynál a `shared.*` rekord az egyetlen tulajdonosi/helyállapot-forrás; a lokális név csak használati hivatkozás. A köztes variánsokat a `quest.xx.local` őrzi, a befejezéskor kiosztott facts kizárólag a manifest szerint írhatók. Minden sor B00-val együtt értendő.

| Csomag / qid | Konkrét prop, tulajdonos és állapotváltozat | Visszaállítás, mentés, reuse | Többlet assetigény |
| --- | --- | --- | --- |
| B01 / 01 | `prop.01.jenai_set`: szomszédé; felvett rossz fedő → nem illik → másik fedő → helyes pár visszaadva. Bori füzete saját. | Biztonságos konyhaasztal; a már átadott pár nem másolódik. Két út és két konyha megmarad. | M01/M02/M08; A02/A06; S05; T02. |
| B02 / 02 | `prop.02.drum_hardware`: Betegszar/Tárnok felszerelése; pohárban → dobban szétborulva → tálcába kiszedve; kabát alátét. | Dob és anyák egy jelenetrekord; kieső fizikadarab helyreáll a gyűjtőpontban, kész javítást nem ismétel. | M03/M11; A03/A04; S02; T07. |
| B03 / 03 | `prop.03.backdrop_photo`: helyi függöny/huzat, Nixara telefonja; fekete háttér/rossz kép → kifakult huzat/jó kép. | Jó fotó őrződik, háttér munkapozícióba visszatehető; kép nem fogy el az ismételt nézéstől. | M04; A05/A08; S11; V04; T02. |
| B04 / 04 | `prop.04.sleeves`: bolté/Kecske felvételei; hibás kettős szerep → visszahallgatás → helyes címke; `shared.studio_slot` egy óra. | Pult a visszaállítási hely; címkék és órajog külön, bolti készlet nem Káel tulajdona. | M05; A06/A08; S03; T05/T08. |
| B05 / 05 | `prop.05.office_set`: faluház tálcája, zsíros/tiszta ügyirat, kulcs; külső kutyás baj → felmosás → új aláírt lap/kulcs Kádénál. | Tálca a mosási pontra, irat az asztalra; a két kutya egyszer fut át, régi karcok maradnak. | M12/M13/M27; A10/A11; S05/S07; V01; T04/T09. |
| B06 / 06 | `prop.06.poster_layers`: rendezvények lapjai; téves név+cím → rosszul irányított asszony → visszakísérés → javított réteg. | Kísérő a megálló/utolsó közös ponton, lapok a saját rétegen; 24 nélkül is kész marad. | M07/M09; A02/A06; S13; T06/T09. |
| B07 / 07 | `prop.07.coat_ticket`: vendégé a kabát, előtéri jegy Feri ajánlata; rossz sor/fogas → gazdához vissza → jogosultság elmagyarázva. | Személyhez kötött kabát és sorhely; cédula nem nyit nagytermet. | M09/M10/M24; A02/A14; S06; T03/T07. |
| B08 / 08 | `shared.cart`, `prop.08.cases_blankets`: lakóközösségi kocsi, kölcsön tok/kábel, Ilus pokróca; odacsomózott bélés → bontott kötés → pokróc mosókonyhába. | Kocsi ugyanaz a 21-ben; hiányzó heveder/aljlap még nincs megjavítva. Kábelgazda és pokrócgazda külön. | M06/M11/M27; A02/A04/A09; S12; T02. |
| B09 / 09 | `prop.09.live_take`: Takony-anyag; leintett 60 mp → visszahallgatás → egész 80 mp; közös óra. | Javítási checkpoint a részfelvételnél, teljes jóváhagyás commitja költi az órát és zárja 10-et. | M05/M25; A07/A08; S03; V07; T05/T08. |
| B10 / 10 | `prop.10.raw_tape`: Kecske eredetije; tapsnál levágott másolat → visszatekerés → B oldal vége is mentve. | Eredeti sértetlen; kész másolat a 17 forrása; felvételbeli ajtóhang nem új NPC a szobában. | M05; A08; S04; V07; T05/T07/T08. |
| B11 / 11 | `prop.11.crates_form`: sofőr hat rekesze, Kádé foglalási lapja; megállás → gyalog vagy hordás → időben aláírt / tánccsoporté. | Óra, költségtoken, rekeszszám és lap együtt; pince/út/faluház mindkét kimenetben elérhető. | M12/M16/M17/M22/M23; A02/A06; S12; T04/T08/T09. |
| B12 / 12 | `prop.12.drum_rug`: Tárnok kölcsönszőnyege; villás rothadt vég → kiszakadt rész → vágott ép darab → tesztelt; villa elmosva. | Levágott rész nem kerül vissza; kész szőnyeg a 22 egyik forrása, nem új vásárlás. | M03/M14/M27; A10/A16; S02; V01; T02. |
| B13 / 13 | `prop.13.boot_box`: a kizárt zenész saját bakancsa/doboza; kilógó rágott fűző → kiszabadított bakancs → gazdának vissza. | Varró küszöbe/kinti átadás; a tulaj munkahelyi kárát nem nullázza a visszaadás; kutyajelenet egyszeri. | M07/M13/M24/M29; A02/A11; S07; T06/T08. |
| B14 / 14 | `prop.14.guest_envelopes`: jogosult konyhások jegyei, visszaadott két hely; tévesen összeszedett → gazdák tisztázva → két névre írt boríték. | Jegy–tulajdonos párok mentése; 20 ugyanazokat adja át, nem új jutalom. | M08/M09/M27; A06/A10; S05; V01; T03. |
| B15 / 15 | `prop.15.cloakroom_key`, állványok, átadólap: Feri/Pali munkakulcsa; szakadt zsinór/rés → gyors tolás vagy lassú kabátolás → időben/későn vissza; utána felmosás. | Kulcshely, állványparkolás, költségek, átvétel és takarítás külön mentett. A tartalék saját kulcsa más példány, nem új játékosi jog. | M10/M24/M27; A04/A10/A12; S12; V01; T03/T04/T08. |
| B16 / 16 | `prop.16.photo_terms`: Nixara fotója/Alíz nyomata; tiszta kép + friss hátlap → rányomott félmondat → selejtből ép hátlap/tiszta nagyítás. | A rossz és jó változat külön példány/variáns; jó hátlap a 24 alternatív forrása. | M07; A06; S13; V02; T03/T06. |
| B17 / 17 | `prop.17.cleared_copy`: 10 másolatából engedéllyel készülő Takony-szám; rossz Kuru-címke → ajtómondat alapján tisztázott → külön engedélyezett másolat. | Új hallgatás nem új stúdióóra; eredet/engedély/címke együtt mentődik. | M05; A06/A08; S03/S04; V07; T05/T07. |
| B18 / 18 | `shared.valley_speaker`: helyi asszonyé; udvari próba/hamis koncertbemondás → helyesbítés → házhoz cipelés → kamrában zárva. | Egy tárgypéldány, két helyszín; a bemondás nem szombati foglalás. | M15; A03/A13; S03; T07/T09. |
| B19 / 19 | `prop.19.original_lettering`: Takony eredeti felirata torokcukros dobozon; engedély nélküli név/nyomat → név levéve → eredeti Káelnél. | Eredeti átadása és javított nyomat együtt commit; 20 kizárt marad; a 34 másik ajánlása még élhet. | M07; A06; S13; T06/T08. |
| B20 / 20 | `prop.14.guest_envelopes` használata: két konkrét konyhásé; sorsolásnak látszó lengetés → sor tisztázva → mindkettő név szerint kézbe. | Részátadás nem kész siker; két gazda és átvétel mentve, 19 csak lezáráskor záródik. | M09; A06/A14; S06; T03/T08. |
| B21 / 21 | `shared.cart`, `prop.21.inventory`: lakóközösség; téves nadrágszíj → valódi heveder/kiszáradt aljlap → összeállított kocsi; Bori két vendéghelye külön jog. | Igazolt alkatrészek a kocsihoz, szíj gazdához; jegyek nem fizikai másolatból szaporodnak. | M02/M06/M09; A06/A09; S12; T03/T09. |
| B22 / 22 | `prop.22.drum_layout`: faluházi kréta/szék/lap; ajtóban régi hely → új hely → ajtóteszt → szőnyeg vagy helyi lap; közös hangfal. | Felületforrás és dobhely mentve; végleges igen előtt nincs más foglalás lezárása. | M14/M15/M18/M24; A09/A16; S02; V05; T08/T09. |
| B23 / 23 | `shared.audio_submission`, székek: 09/17 vagy 34 anyag saját eredettel; elbeszélt idő → kapuhoz vitt felvétel → hordás alatt végighallgatva. | A felvétel nem fogy el; bemeneti eredet megőrzött, parti úton 20 teljesítése nem követelt. | M05/M23; A02/A08; S03/S11; V07; T05/T08. |
| B24 / 24 | `prop.24.foyer_program`: Nixara fotója vagy 19 felirata; barna szalag takarja a feltételt → két ember helyreigazítva → új lap látható feltétellel. | Saját kirakatréteg 06 nélkül is; javított kiadás commitja zárja 23-at. | M07; A06; S13; T03/T06/T08. |
| B25 / 25 | `prop.25.start_program`: Nóri műsorlapja; téves nyolcórás üzenet → emberek visszahívva → valódi kezdés fotózva/jóváhagyva. | Híváscímzettek közt a munkáskabátos haver külön; foglalás egyszeri. | M04/M07/M24; A08; S11; T06/T08. |
| B26 / 26 | `prop.26.counter_terms`: Feri feltételei, vendég kabátja/szatyrai; színpadról nem hallott csengő → kabátkiadás/kikísérés → átadható pult leírva. | A kabát gazdánál, pultszabály kész; nem számít automatikus 29-pultátadásnak. | M10/M24/M26; A02/A06; S06; T03/T07/T08. |
| B27 / 27 | `shared.named_guest_places` Bori-forrás; „földszint kettő” → valódi név → két karszalag; szomszéd telefonja csak megőrzésre. | Megálló/kísérő/lista egy út; név szerinti belépés és E4 egyszeri commit, telefon visszaadható személyes tárgy. | M04/M09/M22/M26; A02/A14; S06; T03/T08/T09. |
| B28 / 28 | `prop.28.cases_coat`: Takony-tokok, vendégládák és haver saját kabátja; torlasz → fal mellé rendezve/kabát átvéve → megtartott vagy átadott sáv. | Ládaút helyreállítása mindkét véghez kell; csak explicit E1/E4. Kabát nem lesz elcserélhető ruhatári valuta. | M10/M11/M22/M25/M26; A02/A07; S03/S06; T06/T08. |
| B29 / 29 | `prop.29.arrow_coats`: Nixara nyila, vendégek három kabátja; ajtón rossz nyíl/cédulátlan kupac → falon nyíl/sorszámozott gazdák → pultátadás vagy végig személyes munka. | Cédula–kabát–gazda párok és pultfelelős; E2-nél két későbbi műszak, E4-nél Nixara vendéghelye. | M09/M10/M24/M25/M26; A06/A07/A14; S03/S06; T03/T06/T08. |
| B30 / 30 | `shared.valley_speaker`, helyi felszerelés; eső/közönség hátul → hangfal fordítva → érthető refrén → Kuru és Takony szett kész. | Eső- és közönségfázis együtt; E3, városi koncert nem játszható még utána. | M15/M25/M28; A03/A07/A13/A14; S03/S08; V03; T07/T08. |
| B31 / 31 | `prop.31.clean_case`: Pista kölcsöncucca/tokja; halas rongy → száraz cucc kivéve → üres tok tisztítva → tiszta pokróccal rakva → leadva. | Tiszta/koszos felület és felszereléshely együtt; 31 után 32/33 egyszerre nyílik. | M11/M15/M20/M22/M27; A03/A10; S10/S12; V01; T09. |
| B32 / 32 | `prop.32.food_service`: Marika négy hideg adagja; radiátoron olvadt → félretett/takarított → ép adagok kiosztva/mosogatás kész → saját tányér. | Négy adag nem tűnik el „javításként”; Marika későbbi munkája külön. 33 sorrendfüggetlen. | M08/M19/M27; A02/A10; S05; V01; T02. |
| B33 / 33 | `prop.33.coast_sound`: parti kölcsön, külön völgyitől; túlhangosított mikrofon → leállítva → jó hely/kábelrend → két hallgatópont igazolja. | A jó beállítás marad 34-ben, konyhai kész munka nem nullázódik. | M15; A03/A13; S09; V06; T07. |
| B34 / 34 | `prop.34.video_table`: Marika telefonja/kerti asztal; elfordult takart videó → szabad ajtó/jó kép → teljes felvétel → beszámoló és visszaút. | Hibás és jó felvétel külön; eredet/jog/teljes anyag és két ajánló megőrzött. 24-et nem old fel. | M04/M21/M25; A07/A08/A15; S03/S11; V04/V07; T05/T08/T09. |

### 7.1 Közös reset- és betöltési pontok

| Kockázat | Biztonságos helyreállítás a jogosultság megtartásával |
| --- | --- |
| 01 fedő vagy 13 bakancsdoboz leesik/eltűnik | Ugyanaz a tárgy az utolsó tulajdonosi asztalra/küszöbre kerül, már átadott példány nem kérhető újra. |
| 08/21 kocsi vagy alkatrész beragad | `shared.cart` utolsó igazolt tárolóhelyére áll; a valódi heveder/aljlap állapota marad, nincs második kocsi. |
| 11 rekesz-hordás közben mentés | Rekesz vagy célhelyen vagy kiinduló halomban; a hozzá rendelt 2 perces token pontosan egyszer. Technikai megszakítás új költséget nem kér. |
| 15 kulcs/állvány félúton | Előző érvényes parkolóhely és kulcshely együtt; elfogadott tolás ára nem vonódik le újra. Aláírt átadás után kulcs nem kerül vissza a résbe. |
| 16/19/24 papír elvész vagy ütközik | Saját azonosított levonat vissza az átvételi pontra; eredeti és másolat külön. A programlap tartalma az érvényes jelenethez kötött. |
| 18/22/30 hangfal eltűnik | A `shared.valley_speaker` mentett letéti/udvari pontja, egyetlen példány. A 18 készsége nem követel hátizsákban hordott hangfalat. |
| 20/27/29 félbeszakított név szerinti átadás | Ugyanaz a címzett a szabad átadóponton vár. Részátvétel megőrizhető, de kész jog és jutalom csak teljes commitkor. |
| 28 tokok eltorlaszolják a saját visszautat | Megnevezett tok az utolsó biztonságos lerakópontra, küldetés `recovery`; nincs automatikus E4 vagy új buszkésés. |
| 33/34 mikrofon, asztal vagy kamera elérhetetlen | Utolsó jó jelenetpont, már javított kábelút megtartva. A jó videó nem változik hibássá egy streamingváltástól. |
| NPC navigáció/útvonal hibája | A közös szerződés szerinti átadási helyzet-visszaállítás; ugyanaz az NPC, személyes munka, jutalom nélkül és időlevonás nélkül. |

A helyi visszaállítás nem korábbi történeti mentés betöltése: nem bont `completed`, `failed`, `excluded`, `closed_by_reservation` vagy `endingselected` értéket. A helyszín dekorációja visszarendeződhet, a kimenet jogai nem. Szombati lezáráskor félbemaradt kölcsöntárgy a közös szabály szerinti tulajdonosi letétbe kerül, és ezt a napló megnevezi.

## 8. Teljes térbeli lefedettségi mátrix: 34/34

A helyszínoszlop a manifest `location_ids` készletével egyezik; további busz-/konyhai/háttérkapcsolat nem új kötelező előfeltétel. A pontút a megfelelő helyszínlap `pt.<loc_id>.` előtag utáni rövid pontneveit és a köztük végzett cselekvést mutatja. A B-csomag ugyanannak a sornak teljes assetigénye B00-val együtt. A javítás mindenhol megfigyelhető eredményt ad; a sor nem helyettesíti a részletes Q-lap fázisait.

| qid | Régió | Fő jelenethelyek: változatlan `loc_` készlet | Egyedi pontút és staging / csomag |
| --- | --- | --- | --- |
| 01 | city_slop_city | `loc_city_home` | kitchen → neighbor_table → kitchen → neighbor_table; látható rossz fedőpróba, tényleges második forduló. B01. |
| 02 | city_slop_city | `loc_city_rehearsal_base` | drum_load → drum_repair; kabátra billentett dob, kézzel kiszedett anyák. B02. |
| 03 | city_slop_city | `loc_city_rehearsal_base` | photo_wall/photo_camera → sofa → photo_wall; két piros pontból arcokat mutató sajtókép. B03. |
| 04 | city_slop_city | `loc_city_music_shop` | counter → listening → studio_door; két szerep címkéje, kihúzott szék és fejhallgatós javítás. B04. |
| 05 | village_02 | `loc_valley_village_hall`, `loc_valley_transit` | bus_stop/hall_walk → office/spill → scarred_floor; kutyás irattálca, új példány és régi karc. B05. |
| 06 | city_slop_city | `loc_city_transit` | window_near → misdirected_stop → window_near; utcáról félreolvasott név+cím és visszakísért asszony. B06. |
| 07 | city_slop_city | `loc_city_kettes_kassza` | street_queue → cloak_counter → hall_check → jegysor; előtéri jegyhez rosszul elvett kabát vissza. B07. |
| 08 | city_slop_city | `loc_city_home`, `loc_city_rehearsal_base` | trolley_store → bázis store/gate → entry_wait → laundry; kivehető bélés odakötözve, Ilus pokrócai kézzel kerülnek le. B08. |
| 09 | city_slop_city | `loc_city_music_shop` | studio_door → live_floor → playback → live_floor; első leintés 60-nál, másodiknál Tárnok látható jelére teljes vég. B09. |
| 10 | city_slop_city | `loc_city_music_shop` | deck → playback → deck; taps utáni surranásból ajtóhang és még egy szám kerül elő. B10. |
| 11 | village_02 | `loc_valley_pub`, `loc_valley_pitch_path`, `loc_valley_village_hall`, `loc_valley_transit` | pull_in/roof_view → cellar_drop **vagy** pitch_edge → office; hat rekesz és eleve nyitott ötperces út. B11. |
| 12 | city_slop_city | `loc_city_rehearsal_base` | store → carpet_yard → store; villás vég levágva, kifehéredett téglalapon lábdobteszt. B12. |
| 13 | city_slop_city | `loc_city_basement_venue` | shared_dressing/dog_side → outer_wait → poster_exit; a közös öltözőből kizárt tulajdonos kint kapja saját bakancsát. B13. |
| 14 | city_slop_city | `loc_city_community_venue` | kitchen_sink → tables → cashdesk → konyhások; a dolgozó mellett tévesen felszedett jegy név szerint tisztázva. B14. |
| 15 | city_slop_city | `loc_city_kettes_kassza` | rack_gap → rack_park_a/b **vagy** kabátonkénti út → key_handoff → felmosás; óra és aláírás egy nézetben. B15. |
| 16 | city_slop_city | `loc_city_printshop` | counter → wet_table → rejects → counter; festékes hátlap félmondata a fotón, két tiszta forrás mentése. B16. |
| 17 | city_slop_city | `loc_city_music_shop` | deck/playback → telefonhívás → deck; a felvett „kabátos” mondat elválasztja Kecskét a Takonytól. B17. |
| 18 | village_02 | `loc_valley_village_hall`, `loc_valley_helper_home`, `loc_valley_transit` | courtyard_test → street_hearing → pantry_door/speaker_store; egész utcának helyesbítés, láda ténylegesen kamrába. B18. |
| 19 | city_slop_city | `loc_city_printshop` | original_handoff → proof_view → original_handoff; előbb névlevétel, utána eredeti torokcukros felirat vissza. B19. |
| 20 | city_slop_city | `loc_city_community_venue` | gate_queue → gate_handoff, mindkét gazdához; a nyereménynek látszó borítékok névre szólnak. B20. |
| 21 | city_slop_city | `loc_city_home` | gallery → flat_doors → laundry → trolley_store; nadrágszíj vissza, igazi heveder/aljlap összeállítva. B21. |
| 22 | village_02 | `loc_valley_village_hall`, `loc_valley_transit` | drum_old → kitchen_door → drum_safe/stage_storage; teljes ajtóteszt, szőnyeg vagy helyi lap. B22. |
| 23 | city_slop_city | `loc_city_community_venue` | listening_table → kapu → chair_route; a fecsegést felváltó székhordás közben Nóri végighallgatja az anyagot. B23. |
| 24 | city_slop_city | `loc_city_transit` | window_near → két félreértő ember → window_stop_view; barna szalag alól a feltétel az ár mellé kerül, 06 nélkül is. B24. |
| 25 | city_slop_city | `loc_city_kettes_kassza` | program → hívás/fotó → program; téves nyolcórás meghívás kijavítva, munkáskabátos haver ígérete megőrizve. B25. |
| 26 | city_slop_city | `loc_city_kettes_kassza` | foyer_stage → cloak_counter → vendégbejárat; csengő csak zene után hallható, kabát és szatyrok kivitele. B26. |
| 27 | city_slop_city | `loc_city_transit`, `loc_city_kettes_kassza` | club_stop → ticket_desk → audience; valódi bemutatkozás és két karszalag, telefon megőrzése. E4, B27. |
| 28 | city_slop_city | `loc_city_kettes_kassza` | load_in/case_block → friend_coat → case_wall → main_stage **vagy** audience; két eltérő vég, közös pakolási javítással. E1/E4, B28. |
| 29 | city_slop_city | `loc_city_kettes_kassza` | cloak_door/counter → wall_arrow → foyer_stage **vagy** audience; három kabát gazdája, pultátadás vagy személyes végigvitel. E2/E4, B29. |
| 30 | village_02 | `loc_valley_village_hall` | open_audience → covered_audience/listen_helper → speaker; eső miatt rossz hangirány, érthető refrén és helyi visszataps. E3, B30. |
| 31 | village_01 | `loc_coast_fish_yard`, `loc_coast_community_house`, `loc_coast_transit` | dirty_pack → clean_gear/case_clean → load → delivery; üres tok tisztul, Pista vezet. B31. |
| 32 | village_01 | `loc_coast_community_house` | cool_store → radiator/spill → serving → sink → saját tányér; négy hibás adag után teljes kiszolgálás. B32. |
| 33 | village_01 | `loc_coast_rehearsal_yard` | speaker/mic_bad → mic_safe/cable_route → rear_listen/window_listen; hangerő helyett hely- és kábeljavítás. B33. |
| 34 | village_01 | `loc_coast_rehearsal_yard`, `loc_coast_transit` | table_bad → table_clear → camera_safe/screen_check → playback → pista_pickup; Lali takarása után teljes, ellenőrzött videó. B34. |

## 9. Megosztott térből következő integrációs korlátok

| Érintett feladatok | Ütközés veszélye | Megőrzendő működés |
| --- | --- | --- |
| 02/03/12 és 08 | Egy kapu és raktár, több NPC-munkahely. | Fotószoba, dobjavító pont és szőnyeges udvar eltérő sáv; nyitott feladat témaváltással folytatható. |
| 04/09/10/17 | A bolt és ugyanaz a stúdió elérhető újra. | Egy `shared.studio_slot`; 09/10 csak sikerrel zárja ki a párját, a 17 nem kér második órát. |
| 06/24 | Ugyanaz a kirakat, eltérő sorrend és lapok. | Saját rétegek; 24-hez 16 vagy 19 elég, 06 nem kötelező. Egy másik jelenet javítása nem teljesül visszamenőleg. |
| 07/15/26/29 | Ruhatár ajtaja, pultja és állványai visszatérnek. | A korábbi aláírás, jó jegyfeltétel, nyíl és kabáttulajdonos nem áll vissza véletlen alaphelyzetbe. |
| 19/20 | A két átadópont épületösszevonással túl közel kerülhet. | Nyomda és Nóri kapuja a város két távoli részén; a közös 16:30–16:45 ablak logikai erőforrás, nem harmadik sprintidőzítő. Nincs közös udvar, hátsó ajtó vagy utazási exploit. |
| 14/20 és 21/27/29 | Sokféle papír mind „ingyenjegynek” látszhat. | Forrás+név+jog megőrzése; konyhás hely, Bori vendégjoga, Nixara vendégjoga és előtéri jegy nem cserélhető. |
| 18/22/30 és 31/33 | Hasonló hangfalmodellek két faluban. | Völgyi `shared.valley_speaker` és parti felszerelés külön példány/tulajdonos; nincs mindkét faluban egyszerre ugyanaz a kölcsön. |
| 22/30 | Ajtó biztonságos dobhelye elviheti a színpadot a tetőn kívülre. | Ajtó, új dobhely, tető alatti közönség és forgatható hangfal egyszerre férjen el; nem kell harmadik udvar vagy új tető a baj eltüntetésére. |
| 25/27/28/29 | Azonos épületben több E4 belépési eredet. | Vendégjog eredete megmarad, egyszeres szombati vállalás; dekorációs pultlátogatás nem nyit másik finálét. |
| 32/33/34 | Konyhamunka, hangpróba és kamera közös ajtó/ablak. | 32/33 sorrendfüggetlen; a 34 megtartja 33 jó kábelútját. Asztal elmozdítása egyszeri baj, második felvételnél szabad ajtó. |
| 34/23/24 | Parti videó a városba visszavisz. | 34 önálló ajánlás, de 23 meghallgatás/munka még kell; 24 vagy reservation után nincs újranyitás. |
| 22/25/26/27 és utazás | Két koncertre odaérhető lenne a térkép összenyomásával. | A forrás szerinti foglalás és történeti szombat zárja a többit; a busz/faluközi út a lezárt döntést nem bontja fel. |

**Külön helyszín-összevonási megjegyzés.** Nóri közösségi helye később lehetne a Kettes Kassza másik napi használata, de ez külön alkotói döntés. E csomag a forrásbeli 17 azonosítót és a jelenlegi külön helyet őrzi. Ha összevonás történik, a loc-ID-k funkcionális referenciái, konyha, kapusor és a nyomdától való távolság akkor is maradjon egyértelmű. E dokumentum nem hajtja végre az összevonást.

## 10. Tervezett térbeli elfogadási próbák

Ezek **nem futtatott játéktesztek**; nincs működő jelenet. A dokumentumellenőrzés a következő fejezetben külön szerepel.

| Próba | Konkrét megfigyelhető elfogadási feltétel |
| --- | --- |
| H01 17 helyszín bejárása | Minden megnevezett pont megközelíthető a terület megállója/fuvarpontja felől, a stabil helyszín-ID nem változik. |
| H02 01 két konyhája | Rossz fedő után a játékos tényleg visszamegy, megkülönbözteti a két méretet és helyes párt ad át; tál nem duplázódik. |
| H03 02 és 03 együtt nyitva | Dobpakolás és fotó bármely sorrendben, szabad kapuval; egyik NPC sem tűnik el a másik jelenet indítására. |
| H04 09/10/17 | Mindkét ajánlat nézhető, egy óra költhető; megszakítás nem vesz el új órát, 17 ugyanott új felvételi jog nélkül működik. |
| H05 11 látható választása | Kocsmai pontról felismerhető tető és nyitott gyalogút; gyalog5+aláírás1 siker, ötödik rekesz után bukás. Olvasás/futás sebessége nem változtatja a költséget. |
| H06 15 állványok | Fogantyú és mindkét parkolóhely elérhető; résbeli kulcs látható, de helyben nem hozzáférhető. Gyors út 19:56 átadás, utána felmosás; lassú út késő. |
| H07 Kettes Kassza jegyjog | Előtéri jegy/cédula nem nyit nagytermet. E1 nagytermi színpad, E2 kis színpad, E4 nézőtér azonosítható, egymástól külön. |
| H08 19/20 földrajz | Nyomda és kapu külön távoli terület; személyes átadás sikerét nem lehet gyorsutazással vagy másolatpapírral kétszer commitolni. |
| H09 24 a 06 nélkül | 03→07→16→24 úton saját programlap és feltétel olvasható a megállóból; a 06 aktív/locked állapota nem blokkolja vagy teljesíti a 24-et. |
| H10 22 ajtók | Régi dobhelyet eltalálja a konyhaajtó, új hely minden ajtóval szabad; szőnyeg és kocsi+lap ugyanazt a működő eredményt adja. |
| H11 28 ruha és rakodás | Haverkabát kézbeadása és összes tok fal mellé vitele után a vendégláda útja szabad; technikus/néző nem szorul be, E1/E4 explicit választás. |
| H12 29 mozgó nyíl | Nyíl ajtónyitással a fogasra mutat, falra téve mindkét állásból a kis színpad felé; mindhárom kabát gazdája/cédulája visszakereshető. |
| H13 30 eső | Közönség valóban átmegy a hangfal mögötti fedett zónába; Káel elér az asszonyhoz, hangfal fordítható, refrén némán/felirattal is igazolható. |
| H14 31 tisztítás | Száraz elektronika tiszta helyen marad, csak üres tokot törölnek; Pista vezet, leadás után nincs második csomag. |
| H15 32/33 mindkét sorrend | Konyhai és udvari eredmények nem törlik egymást, Marika ablakreakciója mindkét sorrendben értelmes, 34 csak mindkettő után nyílik. |
| H16 34 kamera | Első asztalhúzás tényleg elfordítja a képet; másodiknál szabad ajtó, Lali a kijelző mögött, banda keretben, eleje/vége hallható. |
| H17 Mentés kritikus pontokon | Kulcs/boríték/hangfal/tok/kamera átadás közben visszatöltve egy példány és egy commit marad, nincs új időlevonás vagy ismételt jutalom. |
| H18 Hozzáférhető végigjátszás | Némítva, nagy felirattal, kameraeffekt nélkül, egyszerűsített cipeléssel minden információ megmarad; nem lesz más ending a segédmódtól. |

## 11. Nyitott alkotói és prototípus-döntések

1. A helynevek véglegesítése változatlanul nyitott. Munkafeltételezés: stabil region/loc-ID, cserélhető táblaszöveg; új ország vagy korszak nincs megadva.
2. Az épületösszevonások jóváhagyásig javaslatok. Munkafeltételezés: 02/03 közös bázis, 06/24 közös kirakat külön jelenetréteggel, Nóri közösségi épülete külön a Kettes Kasszától.
3. A szabad bejárás és utazás bemutatási hossza nincs prototípussal mérve. Munkafeltételezés: felismerhető útvonal, átugorható utazás, a 11 közölt ötperces költsége változatlan.
4. Karakterek részletes kinézete, zenekari létszám és Káel hangszeres szerepe nyitott. Munkafeltételezés: hangszersemleges bandapont és előadói blokk, a végleges képkeretet a valódi szereposztással újra kell mérni.
5. A mikrofon-, ruhatár- és tetőgeometria nincs megépítve. Munkafeltételezés: az itt leírt topológia marad, a méretek a játszható próba alapján módosulnak; nincs láthatatlanul megoldhatatlan megfogás.
6. A parti beszéd pontos erősségét a karaktermodul egyezteti. Munkafeltételezés: szereplői felirat tájszólásos, objektív cél köznyelvi; Pista, Marika, Lali eltérő munkát végez, a falu nem egységes karikatúra.
7. Modellforrás, művészeti stílus, végleges zenei anyag, VO és eszközkeret nincs igazolva. Munkafeltételezés: először geometriával, állapotvariánssal, ideiglenes hanggal és teljes felirattal vizsgálandó; ez a dokumentum nem rendel meg vagy vásárol assetet.

## 12. Végrehajtott dokumentum-önellenőrzés

2026-11-26-án fájlba nem telepített, csak olvasó ellenőrzéssel:

- **17/17** helyszínfejezet, a manifest és az ISLAND.md meglévő azonosítóival; **8 városi + 5 völgyi + 4 parti**. Nem jött létre új `loc_` vagy új nagy földrajzi egység.
- **34/34** egyedi lefedettségi sor és **34/34** B01–B34 assetcsomag. Minden sor régiója és teljes `location_ids` készlete egyezik a FEJLESZTESI_ADATOK.json megfelelő rekordjával; a régióbontás **25 városi / 5 völgyi / 4 parti küldetés**.
- **133** egyedi, névvel deklarált használati pont; duplikált pont-ID nincs. **78** deklarált assetcsalád: 30 modell/környezeti, 17 animációs, 14 hang-, 7 VFX/állapotjelző és 10 szövegcsalád. Minden konkrét M/A/S/V/T-hivatkozás feloldható a jegyzékben.
- Minden statikus helyi Markdown-link létező fájlra mutat. A CANON.json, KULDETESEK.json és FEJLESZTESI_ADATOK.json JSON-ként olvasható. Az itt konkrétan hivatkozott 8 kész fact-kulcs a manifestben szerepel; köztes tárgyállapotot nem írtam új teljesítési factként.
- A kánon darabszámai egyeznek: **1 nagyváros, 2 falu, 1 dombvidék, 2 erdő**. A kertváros nem új falu. Minden új geometria, assetigény és technikai megoldás javaslati státuszú.
- Tartalmi visszaolvasáskor külön ellenőrizve: 06 nem előfeltétele 24-nek; 19/20 távoli, személyes átadás marad; 11/15 a közös diszkrét órát használja; 22 szőnyeg/lap alternatívája megmarad; 32/33 sorrendfüggetlen; 34 nem nyitja vissza a 24-gyel vagy szombati foglalással lezárt utat; a parti próba és völgyi E3 külön tér/idő.

**Az ellenőrzés határa:** nem történt Unity-fordítás, bejárás, collision-/pathfinding-/hang-/kamera-/mentéspróba vagy asset-GUID-ellenőrzés. A H01–H18 próbák megvalósításhoz szükséges későbbi elfogadási feltételek. A párhuzamosan készülő Q-lapok teljes pont-/prop-egyezését az összes lap elkészülte után a koordinátor vizsgálja.

E modul egyetlen szerkesztett fájlja: `MainQuestLine/RESZLETES/HELYSZINEK_ES_ASSETEK.md`. Kánon, állapotnapló, eredeti helyszíntervezet, gráf és más szerző Q-lapja e munkában nem módosult.
