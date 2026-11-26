# Karakterhang és narratív folytonosság

**Státusz: ügynöki munkaváltozat.** Narratív production brief a 34 részletes küldetéslaphoz; nem új kánon, nem Unity-implementáció és nem kész szinkronkönyv. A hangminták javasolt megszólalások. A szereplők és helyek munkanevei nem váltak elfogadott névvé attól, hogy itt használjuk őket.

**Referencia:** [AGENTS.md](../../AGENTS.md), [rövid állapot](../../docs/story/STATE.md), [kánon](../../docs/story/CANON.json), [Káel](../../docs/story/KAEL.md), [szereplők](../SZEREPLOK.md), [főszál](../README.md), [előfeltételek](../KULDETESEK.json), [01–10](../01-10.md), [11–20](../11-20.md), [21–30](../21-30.md), [31–34](../31-34.md), [helyszínek](../../docs/story/ISLAND.md), [döntések](../../docs/story/DECISIONS.md), [források](../../docs/story/SOURCES.md). A hivatkozások e dokumentum helyéhez képest relatívak. A referenciafájlok változatlanok.

## 1. Amit minden jelenetnek tartania kell

Káel (`char_kael`) egyszerű, buta és fillérbaszó. A Takony (`band_takony`) tagja, de hangszeres szerepe nincs rögzítve. Nem tud zenélni. A jó felvétel itt **teljes, azonosítható és meghallgatható** felvételt jelent; nem bizonyít kivételes tehetséget. A sikeres közös befejezés sem teszi a zenekart hirtelen jóvá.

Káel a kritikát poénra veszi, saját magyarázatához ragaszkodik. A játékos választhat rövid, tárgyszerű javítást is: attól még nem kell vallomásos önismereti monológot mondania. A „rendben, akkor átviszem” nem személyiségcsere. A sértődött elviharzás, a titkos zsenialitás és a kötelező morális megjavulás nem feloldás.

Káel csak a koncertre eljutásra hajlandó pénzt adni, ahhoz is kérhet ingyenes megoldást. A felszerelést, ételt, nyomtatást, helyet, kölcsönt és reklámot szívességgel vagy munkával akarja rendezni. Nem ajánl fel kártérítési pénzt automatikus párbeszédmegoldásként; nem vásárol erősítőt, új szőnyeget, stúdióórát vagy fellépést. Ez nem jelenti, hogy más szereplő költsége eltűnik.

A vállalt munkát a legjobb tudása szerint végzi. A bonyodalom után a kezével is csinál valamit: visszavisz, bont, töröl, igazít, telefonál, megkeres, megvár, helyreállít. A kárenyhítés nem pusztán egy szellemes válasz. A 11/15 végleges bukása után is maradhat elvégezhető rendrakás; az elvesztett foglalást a jó szándék nem nyitja vissza.

Az Exhumed Divinity, Betegszar, Vaginal Reflux és Kuru Káel baráti zenekari köre. Ez nem automatikus fellépési jog, személyes közelség minden egyes taggal vagy politikai besorolás. Nóri és Varró fiktív közege nem rendel ideológiát a megnevezett zenekarokhoz. A mellékszereplőnek akkor is van dolga és határa, ha a jelenetben csak két mondata van.

## 2. Szereplőazonosítók és hangkártyák

**Jelölés:** K = a CANON.json meglévő entitásazonosítója; J = e munkaváltozatban javasolt új azonosító. A K jelölés az ID létezését jelenti: a hozzá írt új gesztus vagy mondat továbbra is javaslat. Bori a meglévő `char_roommate`; tilos mellé második `char_bori` entitást létrehozni. A név nélküli szereplő szerepleírását kell megjeleníteni, nem a technikai ID-jét.

**Zenekari entitások:** Takony=`band_takony`, Exhumed Divinity=`band_exhumed_divinity`, Betegszar=`band_betegszar`, Vaginal Reflux=`band_vaginal_reflux`, Kuru=`band_kuru` mind K azonosító. Vakáramhoz egyelőre J `band_vakaram` javasolható; a munkanév nem tesz valódi zenekart a történet szereplőjévé. A névtelen bandatagok csoportos megjelenése a zenekari ID-hez kötődik; egyedi beszélő kiemelése külön J karakter-ID-t kér, nem találunk ki elfogadott tagságot.

### Főszereplő és a tíz megbízó

| Szereplő, ID és zenekari szerep | Saját cél és nyomás alatti reakció | Szóhasználat, gesztus és határ |
| --- | --- | --- |
| **Káel** · `char_kael` · K. Takony-tag; hangszer és életkor nyitott. | Minden koncerten ott lenni, egyszer nagyobb banda előtt fellépni, a többit ledolgozni. Bajban előbb hibás előnyt talál, aztán nekilát a javításnak. | Rövid, kész megállapítás, majd egy túl magabiztos magyarázat. „Akkor ezt már tudjuk.” A munka közben tovább beszél. Nem ravasz manipulátorként kacsint a játékosra; nem tud mindent jobban ténylegesen. |
| **Bori** · `char_roommate` · K ID, J név. Nincs rögzített zenekari tagsága. | A kölcsönök visszaérjenek, a lakók ne fizessék Káel spórolását. Nyomás alatt előveszi a füzetet és konkrétan kérdez. | „Melyik?”, „kinél?”, „mikor hozod?” A lap szélére teszi az ujját; csak a választ írja le. Segít, de nem ad korlátlan szállást, vendégjegyet vagy felszerelést. Haragja célzott, nem állandó anyáskodás. |
| **Tárnok** · `char_tarnok` · K. **Betegszar dobosa.** | Működő cucc és egy vállalható zenei vállalás. Nyomás alatt lehunyja a szemét, rövidít, majd megmutatja a konkrét teendőt. | Száraz, befásult goregrind-purista; műfaji ízlése saját vélemény. „Egy számot mondtam.” Két ujjal megállít, pedálra néz. Nem ígér nagyszínpadot meghallgatás nélkül; nem nevezhető basszerosnak. |
| **Kecske** · `char_kecske` · K. **Exhumed Divinity basszusgitárosa, Kuru énekese.** | A két banda anyaga és ideje külön maradjon; a közös fellépés végigmenjen. Bajban visszateker, címkét olvas, aztán név szerint kér segítséget. | „Melyik banda?”, „az oldal végét is”. A tokot megfordítja, körmével jelzi a kezdőpontot. A Kuru alatt a mikrofont fogja, az ED szerepét nem vetítjük rá. Egy személy két szerepe nem két automatikus vendéghely. |
| **Kádé** · `char_kade` · K. **Kuru gitárosa.** | A völgyi buli, a helyiek ideje és a visszaút tartható legyen. Előbb káromkodik, aztán megfogja a vödör másik fülét. | Időpont, ajtó, busz, mosás; a munkát kérdezi. Gitárszólót is leállít gyakorlati ügyért. Nem korlátlan mecénás; az Évával kötött feltételeket elfogadja. Nem Kuru-énekes. |
| **Nixara** · `char_nixara` · K. **Vaginal Reflux goth marketingese.** | A banda vállalható képét és a közönségnek tett pontos ígéretet akarja. Nyomás alatt a rossz képet/lapot visszakéri, új példányt tesz mellé. | Képkivágásról és arról beszél, mit lát a néző; nem marketingtankönyvből. Fekete rúzs, vaku, egyenesen tartott telefon. Saját kárán tud nevetni; más megalázását nem adja el automatikusan kampánynak. |
| **Nóri** · `char_nori` · J. Magánszervező; nincs bandatagsága. | A közösségi est és az odaígért helyek tényleg eljussanak az érintettekhez. Elméleti vitát hajlamos túlszervezni, valós kizárásnál személyesen cselekszik. | „Kinek tettük félre?”, „ő mit akar?” Beszéd közben nála maradhat a merőkanál. A nagyterem anyagi kockázata az övé. Nem egyetemes politikai döntőbíró és nem Káel erkölcstanára. |
| **Feri** · `char_feri` · J. Kettes Kassza üzletvezető; nincs bandatagsága. | Működő, olcsón üzemelő előtér, kezelhető tömeg. Feszültségnél előbb lecsendesíti a vendéget, utána bontja külön szolgáltatásra az ajánlatát. | „Benne van”, „addig”, „ezt még egyeztetjük”. Ujjával lefedi vagy megmutatja az apró betűt; rosszullétnél vizet hozat. A két terem jogát nem mossa össze a narrátor; az üzleti csúsztatása számon kérhető. |
| **Varró** · `char_varro` · J. NS-pince fiktív házigazdája; nincs megadott bandatagsága. | Megtartani a rangját és szívességből politikai közelséget láttatni. Nyomás alatt az ajtósra, régi rendre, füzetre hárít. | „Itt az a rend”, „ezt nem én intézem”. Ajtóban előreengedést vár, az ügyirat felé bök. Nem vonzó ideológiai szónoklatot kap; nem ő határozza meg a kárvallott valóságát. A név levétele nem törli a 13 kárát. |
| **Pista** · `char_pista` · J. Parti fuvaros, alkalmi cuccszállító; nem hangmérnök vagy bandatag. | A rakomány és a vállalt visszafuvar rendben legyen. Bajban megállítja a munkát, különválasztja a tisztát és a halast, újrafogást kér. | „Gyüjjé”, „fogd mög”, „a másik végit”. Láda sarkára koppint, tenyérrel leállít. A súlyt ismeri, nem a zenei minőséget. A tiszta pokróc és a sofőrideje nem korlátlan. |
| **Marika** · `char_marika` · J. Parti közösségi gondnok; nem zenei szakértő. | Minden emberre jusson étel, a konyha és a járóút használható maradjon. Nyomás alatt adagot számol és munkát oszt. | „Hány tányér?”, „mosd el”, „oszt gyühetsz”. Tányérhelyet mutat, kendőt ad; a keze dolgozik, miközben beszél. A munkáról hiteles tanú, a zenéről nem ígér minőséget. Nem ugyanaz a hang, mint Éváé. |

### Visszatérő és jelenethez kötött mellékszereplők

Az alábbi ID-k **mind J, javasolt új ID-k**. Az összevonás csak az itt kifejezetten jelölt szerepekre vonatkozik. Új keresztnév egyik névtelen szereplőnek sem szükséges.

| Szereplő és ID | Bandaszerep / motiváció | Nyomás, szóhasználat, gesztus, határ |
| --- | --- | --- |
| **Ilus néni** · `char_ilus` | Nincs. A saját pokrócai és a közös kocsi visszaérjenek. Javaslat: ő a 01 tálgazdája is; az összevonás külön jóváhagyandó. | Hosszan néz, aztán leül a szennyesére. „Az enyémnek ez a teteje.” Pontos kölcsönemlékezet, szelektív tojástartozás. Nem általános ostoba öregasszony. A 01 tálgazdája külön is maradhat: akkor `char_dish_owner`, és a 08-ban Ilusnak saját bemutatkozás jár. |
| **Csipesz** · `char_csipesz` | Betegszar **hangosa**, nem új zenekari tagként rögzítve. Megőrizni és megjelölni a használható hangot. | Címkét tesz az anyagra, egy torz felvételre mutat. „Melyiket kéred, az ordítósat vagy a túl ordítósat?” Nem neveti ki a kárt szenvedő fellépőt; nem automatikus minden stúdiójelenet résztvevője. |
| **Móni** · `char_moni` | Exhumed Divinity **hangosítója**. A helyes emberhez a helyes anyag kerüljön. | Fejhallgató egyik fülét leveszi, konkrét részletre mutat. „Az eleje Kecske. Utána más.” Nyomás alatt visszahallgattat, nem tekintélyeskedik. Nem Kuru-tag és nem kötelező a 17-ben. |
| **Éva** · `char_eva` | Nincs. A faluház mindkét foglalójának tartani a megállapodást. | Órára és aláíráshelyre mutat. „Hatig személyesen.” Szorításban rövidül, nem könyörtelen kedvtelésből. A kutyás ügyet elintézi, de a határidőt nem állítja vissza. |
| **Alíz** · `char_aliz` | Nincs. A jóváhagyott eredeti és nyomat visszakereshető legyen. | Festékes kézzel lap szélét fogja. „Ezt hagytátok jóvá?” Két lapot egymás mellé tesz. Hibát javít, de nem teremt végtelen ingyen újranyomást. A 19-ből is megismerhető 16 nélkül. |
| **Zita** · `char_zita` | Nincs. A vendéghely a név szerinti jogosulthoz kerüljön. | Leteszi a tollat, kivárja a teljes nevet. „Ő jön, vagy te találgatod?” Saját barátjának sem ad másét. Nem automatikusan ismerős a 27-ben, ha 20 kimaradt. |
| **Pali** · `char_pali` | Nincs. Valaki vállalja névvel a ruhatárat, a kabátkulcsok visszaérjenek. | Kulcsot és aláírást együtt ellenőriz. „Ki veszi át tőlem?” 26-ban tíz ujjat mutat. Nem lusta akadály és nem korlátlanul beváró kolléga. |
| **Csatos** · `char_csatos` | Nincs. A pince kulcsfüzete szerint legyen rend; a személyes felelősséget eltolná. | Szépen kihúz egy sort, az ajtó felé nem fordul. „A füzetben már nincs.” Papírjavítása nem semmisíti meg a kizárt ember veszteségét. Nem kell saját új mellékküldetés. |
| **Lali** · `char_lali` | Nincs. Láthatóan hasznos legyen a parti pakolásnál és a gombok körül. | Minden hibánál tekerne, utána szó szerint ért valamit. „A hosszú drótba elfárad.” Gomb fölött tartja az ujját. A 33 végén utasítást követ; a 34 asztalát tényleg elhúzza. Nem titkos szakember, nem gonosz szabotőr. |
| **A dobozt kereső anya** · `char_artist_mother` | Nincs. A fia saját holmija visszakerüljön; ő a 06 útbaigazított asszonya. | „Nem a bulihoz jöttem. A dobozért.” Cím helyett az átvétel személyét kérdezi. Nyomásban rövid és türelmetlen. Nem köteles mosolyogni Káel téves útbaigazításán. |
| **A kizárt roma fellépő** · `char_discriminated_artist` | Saját fellépő; bandanév és hangszer **nincs megadva**. A bakancsát és az elvesztett munka elismerését akarja. | „És azt a fél műszakot ki fizeti ki?” Cipőt ellenőriz, nem a vigasztaló ember kezét szorongatja. Szabad haragudnia vagy lezárnia a beszélgetést. Nem jutalomadó, nem poén és nem Nóri/Varró vitájának néma kelléke. |
| **Zenebolt tulajdonosa** · `char_record_store_owner` | Nincs. A hallgatópult és a kiadványok adatai helyesek legyenek. | Kihúzza a széket, fejhallgatót ad. „Hallgassuk meg.” Pontos visszakérdezéssel bontja le Káel kész véleményét. Nem kell sértődött kereskedővé válnia; nem írhatjuk a CD-k elavultságát narrátori ténynek. |
| **Szódás fuvart adó sofőr** · `char_soda_driver` | Nincs. A saját szódarakományát célba vinni. | A faluház tetejére mutat: „Ott, a pályán túl.” Rekeszenként számol. Nem csaló fuvaros; nem ígéri, hogy Káel helyett meghosszabbítja a foglalást. |
| **Tánccsoport képviselője** · `char_dance_representative` | Nincs. A lejárt előjegyzés után használni a termet és udvart. | Bőrönd fogantyúját fogja: „Ezt ide letehetjük?” Késéskor nem gúnyolódik. Nem lopta el a koncertet, nem lehet fenyegetéssel félreküldeni. |
| **Tartalék ruhatári üzemeltető** · `char_backup_cloakroom_operator` | Nincs. Nyolckor megnyitni az átvett műszakot. | Saját kulccsal nyit, átadási lapot mutat. „Én most átvettem.” Nem háttérből érkező büntetés és nem megvesztegethető új mentőág. |
| **Előtéri jegyes vendég** · `char_foyer_ticket_guest` | Nincs. Eljutni oda, ahová a jegye érvényes; visszakapni a kabátját. | Jegyre mutat: „Ezzel oda mehetek?” 07-ben Káel hibás irányításának szenvedője. Nem szándékosan potyázó ember. A 24 két érdeklődője külön tömegszerep, nem automatikusan ő. |
| **Első konyhai dolgozó** · `char_kitchen_worker_01` | Nincs. A neki ígért belépőt munka után megkapni. | Nedves kezet töröl, saját nevére mutat. A 20-ban a forrás erős visszaszólása övé lehet. Nem türelmetlen ingyenélő; teljesített munkája van. |
| **Második konyhai dolgozó** · `char_kitchen_worker_02` | Nincs. A saját vendéghelyét megtartani, majd időben munkába/haza menni. | Csendesebb, tárgyszerű: „Az enyémet is félretetted?” Egyenként ellenőrzi a szelvényt. Ne legyen az első puszta visszhangja. Nem helyettesíthető egy névtelen sorsolási nyertessel. |
| **Völgyi tombolás segítő** · `char_valley_raffle_helper` | Nincs. Kölcsön hangfalát épségben és használhatóan visszakapni, szöveget érteni. | 18-ban nevet a bemondáson, 22-ben ajtót próbál, 30-ban refrént üvölt vissza. „A szót nem hallom.” Nem parti tájszólású Marika; saját, egyszerű köznyelvi hangja van. |
| **Földszinti szomszéd** · `char_downstairs_neighbor` | Nincs. Műszak után a Vakáramot látni és szabadon ugrálni. | Nevet mond, majd telefonját megőrzésre nyújtja. „Csak tedd el.” Nem új romantikus jutalom. Lakáshelyét Káel ismerheti, személyes nevét 27 előtt nem feltételezzük. A kijelzett név egyelőre szerepnév; a játékhoz kitalált teljes név külön döntés. |
| **Műszakból érkező haver** · `char_shift_friend` | Nincs. Elérni a Takonyt/Vakáramot munka után. | Hangüzenetben időt egyeztet, 28-ban munkáskabátot ad át. Nem a 27 női szomszédja automatikusan. Nem kötelező elérnie a teljes Takony-számot. |
| **Takony zenekartárs** · `char_takony_member_01` | Takony-tag; hangszer, név, nem és pontos poszt nyitott. A saját számát és felvételi engedélyét kézben tartani. | „A végét is játsszuk.” 17-ben a magnót hozó személy hangja lehet telefonon. Nem minden ágban őt kell szerepeltetni és nem ő állapítja meg Káel hangszerét. További taghoz `char_takony_member_02` stb. csak létszámdöntés után. |
| **Vakáram turnéstáb kapcsolattartója** · `char_guest_tour_contact` | A Vakáram stábja; nem rögzített zenekari tag. A késő felszerelést és a beállást célba juttatni. | Ládacímkét és sorrendet mutat. „Előbb a hátsót.” Nem fizetős fenyegető és nem ő magyarázza minden előzmény nélkül a 28 döntését. |
| **Nadrágszíjas lakó** · `char_belt_resident` | Nincs. A saját nadrágszíját visszakapni, a közös kocsit összerakni. | Övtartóra néz: „Akkor én mivel fogjam?” Kivár, amíg Káel lecsatolja. Egyszeri tárgyi tréfa; nem kell hülye lakóközösséggé emelni. |
| **Várakozó kabátos vendég** · `char_waiting_coat_guest` | Nincs. 26-ban a kabátját és szatyrait visszakapni. | Pultra könyököl, időt kérdez, aztán átnyújtja a sorszámot. Nem szidalmazó akadály és nem végtelen türelmű próbabábu. |

**Tömegszerepek:** `crowd_city_poster_readers` (24 két érdeklődője), `crowd_coast_helpers`, `crowd_valley_audience`, `crowd_cloakroom_customers`, `crowd_nori_queue`, `crowd_house_residents`, `crowd_takony_listeners`. Ezek J csoportazonosítók, nem fontos egyedi NPC-k. Mindegyik kapjon tevékenységet, egy világos igényt és legfeljebb két helyzeti barkot. Például a plakátolvasó a jegysor két árát hasonlítja, nem politikai jelszót skandál. Fontos, visszatérő tömegbeszélő kiemelésekor külön J karakter-ID kell; egyik jelenet névtelen nézőjét sem tekintjük automatikusan minden későbbi helyszín tanújának.

**Azonosítási döntés:** Ilus 01/08 összevonása opcionális. Alap biztonságos változatban `char_dish_owner` a 01-ben, `char_ilus` a 08-ban; a konkrét questlapnak jeleznie kell, ha az összevonást választja. A névtelen anya (`char_artist_mother`) és a kizárt fellépő viszonya a 06/13 szövegében megadott anya–fiú kapcsolat; ezt nem bővítjük Káel családjára. A 27 szomszédja, a 25/28 haver és a 07 vendég három külön ember.

## 3. Ismeretség, hallomás és a 34-es ág

Három külön dolog: **látta-e már a játékos az NPC-t**, **bemutatkoztak-e személyesen**, **milyen konkrét munkát látott az NPC**. A zenekari barátság csak alaphangot ad. A szereplő csak azt idézheti közös emlékként, aminek résztvevője volt. Egy telefonon kapott ajánlásnál mondja ki a forrást: „Marika azt mondta”, ne „láttam, ahogy mosogattál”.

A narratív rendszer számára javasolt lekérdezések: `hasIntroduced(a,b)`, `witnessed(npc,questBeat)`, `heardFrom(npc,source,fact)`. Ezek fogalmi interfészek, nem új kötelező rendszerek. Az adatgazda a küldetésmodul. Az eredményt a manifest tényei, a találkozás részletét menthető helyi dialógusmetaadat adja; a dialógus nem állítja ezeket önállóan. Példa: `quest.31.local.dialogue.introduced_char_pista`, illetve a már létező `fact.34.coastal_recommendation_delivered`. A már elhangzott bemutatkozás megismétlése betöltés után sem kötelező. Ez nem bővíti a manifest teljesítési facts-listáját.

**Bemutatkozási sablon:** ismeretlen képernyős szereplőnél egy név és az aznapi szerep, majd azonnal feladat. Ismert szereplőnél egy rövid köszönés és a jelenet tárgya. A „már ismerlek a zenekarból” nem menti fel a jelenetet a néző tájékoztatása alól: egy másik szereplő természetesen megszólíthatja név szerint. Nem kell minden visszatérésnél életrajzot felmondani.

### A 23 három érvényes belépése

| Forráskulcs, kizárólag javasolt érték | Kötelező tényleges előzmény | Ki mit tudhat? | Tiltott rövidítés |
| --- | --- | --- | --- |
| `live09_nori20` | 09 ÉS 20 | Tárnok a 02 és 09 munkáját látta; Nóri a 14/20-at. A 09 teljes Takony-szám. | „Kecske kazettájáról mentettük”, ha 17 nincs; Marika személyes dicsérete, ha 34 nincs. |
| `archive17_nori20` | 17 ÉS 20 | Tárnok a 02-ről ismeri a munkát, a 17 külön engedélyezett Takony-másolatot hoz; Nóri a 20 tanúja. | „Tárnokra vártuk a felvételi jelet” mint 09-emlék: 09 és 10 kizárják egymást. |
| `coast34` | 34, önmagában elegendő | Nóri Marikától/Pistától értesül, Tárnok Nóri által továbbított anyagot hall. Ha csak 03-as előzmény volt, Tárnoknak nincs 02-es közös munkája; Nóri 03-ban legfeljebb bemutatást kapott, nem látta a 20-at. | 02/06/09/14/17/20 automatikus teljesítése; „a mosogatók megkapták tőled” 20 nélkül; „a stúdióban láttam” 09/17 nélkül. |

Ha több érvényes forrás is létezik, a 23 elején a játékos kiválasztja, melyiket adja át; alapértelmezés a legutóbb ténylegesen kijelölt anyag, egyenlőségnél 09 → 17 → 34 technikai sorrend. A választás **nem** teljesít más küldetést. Javasolt, quest által tárolt helyi dialógusmetaadat: `quest.23.local.dialogue.reference_source = live09_nori20 | archive17_nori20 | coast34`. Nem új gráffeltétel vagy manifest-output. A kiválasztott forrás csak a bemutató mondatot és az emlékeket szabja meg; nem ad külön minőségjutalmat. A 34 után is lejátszandó a 23 meghallgatása és székpakolása, a 25 visszaigazolása és a 28 döntése.

### A 19 és 20 időrendje

Mindkét ajánlat megismerhető, de a személyes átadás ugyanazon péntek 16:30–16:45 közé esik, a város két távoli részén. A sikeres 19 végleg kizárja a 20-at; a sikeres 20 végleg kizárja a 19-et. A „gyorsan átugrom”, helyettes küldése, telefonos átvétel és éjfél utáni második átadás nem dialógus-kiskapu. A lezárt pár felől lehet üzenet a következményről; teljesítés és jutalom nincs.

19 után: a Takony neve lekerült, az eredeti felirat Káelnél, a vendégek átadását más oldotta meg. 20 után: a vendégek megkapták Káeltől, a pince téves lapja kijött, Káel szóban tisztázza a fellépés hiányát. 20 nem bizonyítja, hogy Káel a 13-ban visszavitte a bakancsot: 13 opcionális. 34 egyik városi eseményt sem írja át. 19 + 34 után a 23 elérhető maradhat; 24 után nem.

### Szombati tanúhelyek és a finálék

Az ajánlat meghallgatása és a végleges vállalás külön dialóguscsomópont. A választógomb konkrétan nevezze meg a helyet, munkát és kizárt más szombatot. A 22/25/26 sikeres foglalása és a 27 teljesítése lezárja a hétköznapokat, köztük a 31–34-et. A dialógus nem ígér „utána még elmegyünk a másikra” lehetőséget.

| Döntő jelenet | Kötelező helyi tanú / átadási bizonyíték | Csak feltételes további tanú | Mit nem állíthat a későbbi finálé? |
| --- | --- | --- | --- |
| 22 völgyi udvar | Kádé; a `char_valley_raffle_helper` ajtópróbája; a kijelölt hely és a választott 12-szőnyeg vagy 21-kocsi/dobogólap. Éva jelenléte/ellenjegyzése választható, nem új előfeltétel. | Tárnok csak 12 munkájáról beszélhet; Bori csak 21-ről. Kecske lehet még nem látott. | 12 nélkül „ezt a szőnyeget együtt vágtuk”; 21 nélkül „a lakók adták a kocsit”. E3 nem parti falusi koncert. |
| 25 nagyterem | Nóri; a plakát valódi kezdési sora; a 25-ben visszahívott `char_shift_friend`. | Tárnok hallott a vállalásról, de nincs kötelezően a telefonhívás mellett. | 20 nélkül a vendégjegyes átadást dicsérni; 09 nélkül stúdiós első percről beszélni. |
| 26 előtér | Feri és Pali; leírt ruhatári nyitás/átadás; várakozó vendég kabátja. | Nixara jelen lehet a feltételek ellenőrzésére, de a 29 röviden összefoglalhatja neki az átadást. | A nagytermi fellépés visszaigazolásaként említeni; a jövőbeli két műszakot már teljesítettnek mondani. |
| 27 E4 nézőtér | Bori adja a két helyet; Zita nevezi át/ellenőrzi; a szomszéd személyesen bemutatkozik; karszalag. | Bori nem kötelezően megy be; a 20 konyhásai nem kötelező tanúk. | A Takony fellépett; a szomszéd névtelen „földszint kettő” maradt; ez a 28/29 eredménye volt. |
| 28 E1 / E4 | Tárnok és Nóri; a műszakos haver; a 25 sora és a tényleges műsoridő-döntés. | Marika/Pista beszámolója lehet a 23 forrása, de nincsenek automatikusan a városban. | E4-nél Takony-fellépés; E1-nél a nagyobb zenekar tagjaként szereplés; két teljes szombati finálé. |
| 29 E2 / E4 | Nixara; számozott kabátok; E2-nél Tárnok és Kecske **személyes** pultátvétele és két jövőbeli szívesség. E4-nél Káel végigvitt pultja és Nixara vendéghelye. | Tárnok és Kecske első képernyős jelenete is lehet itt; 02/04 nem előfeltétel! Pali jelenléte opcionális, de a 26 átadási szabálya érvényes. | Káel a nagyteremben zenélt; a két műszak pénzzel lett kifizetve; a 15 elvesztett előtere itt feltámadt. |
| 30 E3 völgyi udvar | Kádé, Kecske, tombolás segítő, helyi közönség; a 22 helye és a hangfal tényleges elfordítása. | Kecske első képernyős megjelenése lehet itt, ha 04 kimaradt. | Látták aznap SlopCityben a Vakáramot; a parti videó közönsége automatikusan itt is áll. |

## 4. A 34 jelenet szereplő- és tudásmátrixa

Minden sorban Káel résztvevő. A „biztos korábbi” az előfeltételekből bizonyítható képernyős találkozás, nem a zenekari világ összes korábbi ismeretsége. A 03 a Nóri/Feri bemutatást rövid személyes/telefonos képernyős átadásként kezeli; ha egy questlap ezt csak elérhetőségként valósítja meg, a 06/07/23 első személyes köszönése változatlanul kell. A részletes lapok ellenőrizzék a ténylegesen lejátszott `introduced` állapotot.

| Q | Résztvevők Káel mellett; opcionálisak zárójelben | Biztos korábbi / lehet új vagy ismeretlen | Új, átadható információ |
| --- | --- | --- | --- |
| 01 | Bori, tálgazda | Bori lakótárs; tálgazda új képernyős szerep | Előzenekari rés, két egymás mellé tehető munka. |
| 02 | Tárnok, (Csipesz) | Tárnok képernyőn lehet új, 03 nem biztos | Ledolgozott belépő; Kecske/Kádé elérhetősége. |
| 03 | Nixara, Vaginal Reflux csoport, (Nóri/Feri rövid bemutatás) | Nixara képernyőn lehet új, 02 nem biztos | Vállalható kép; két külön szervező és külön koncertterük. |
| 04 | Kecske, bolttulajdonos, (Móni) | Tárnok ismert 02; Kecske csak ajánlásból ismert lehet | Kecske két pontos posztja; egy közös ingyen stúdióóra, két kizáró használat. |
| 05 | Kádé, Éva | Kádé ajánlásból, Éva új | Hatig személyes hosszabbítás; terem és udvar egy foglalás; karcos padló. |
| 06 | Nóri, anya | Nixara ismert 03; Nóri bemutatás feltételes, anya új | Két összecsúszott cím; a keresett doboz és a konyhai munka. |
| 07 | Feri, előtéri vendég, (Pali) | Nixara ismert 03; Feri bemutatás feltételes | Előtéri/nagytermi jegy külön; ruhatári ajánlat, Nixara ellenőrzési igénye. |
| 08 | Bori, Ilus, lakók | 04 VAGY 07: nem biztos mindkét városi ág | Kézikocsi bélése rögzült; hiányzik heveder/aljlap; lakóházi leltár. |
| 09 | Tárnok, Takony-tag, (Csipesz) | Tárnok 02, Kecske 04 ismert | 10 kizárása; teljes nyolcvan másodperces szám. |
| 10 | Kecske, (Móni) | Kecske 04 ismert | 09 kizárása; a taps nem a szalag vége. |
| 11 | Kádé/Éva kapcsolatban, sofőr, (tánccsoport képviselője) | Kádé/Éva 05 ismert; sofőr új | Gyalog öt perc, szóda túl sok idő; siker VAGY E3 végleges elvesztése. |
| 12 | Tárnok | Tárnok 02 ismert; 11 sikere nem kell | Szőnyeg menthető darabja; tárgyteszt, nem új vásárlás. |
| 13 | Varró, roma fellépő, (Csatos, anya) | Anya 06 ismert; Varró/fellépő új | Tiltott visszalépés, bakancs, fél műszak elveszett; téves Takony-program. |
| 14 | Nóri, két konyhás, (Zita) | Nóri 06 ismert; 13 nem kötelező | Két személyhez kötött belépő; a mosogatás teljesített munka. |
| 15 | Feri, Pali, (tartalék üzemeltető) | Feri 07 ismert; Pali lehet új | Nyolcig név szerinti kulcsátadás; siker VAGY E2 elvesztése. |
| 16 | Nixara, Alíz | Nixara 03 és Feri 07 ismert; Alíz új lehet | Tiszta kép és hátlap; előtérjegy korlátja. |
| 17 | Kecske, Takony-tag telefonon, (Móni) | Kecske 04/10 ismert; Takony-tag beazonosítandó | A szám Takony; külön engedélyezett másolat; 09 nem történt. |
| 18 | Kádé, tombolás segítő, (helyi visszakiáltó) | Kádé 05/11 ismert; segítő új | Hangfal szombatig helyben; Takony még nem foglalt; nyilvános helyreigazítás. |
| 19 | Varró, Alíz, (Csatos) | Varró 13 ismert; Alíz 16 csak lehetséges | Név lekerül és eredeti visszajön; 20 kiesik, 34 még külön út. |
| 20 | Nóri, két konyhás, Zita, sor | Nóri 14/konyhások 14 ismertek; Zita lehet új; 13 lehet kimaradt | Név szerinti átadás; 19 elvész; a téves pinceprogram megjelenik. |
| 21 | Bori, Ilus/lakók, nadrágszíjas lakó | Bori/Ilus 08 ismertek | Kocsi teljes; két nagytermi vendéghely, plusz név még kell. |
| 22 | Kádé, tombolás segítő, (Éva) | 18 biztos; Tárnok 12 VAGY lakók 21 tárgytanúsága | Ajtópróba, dobhely, végleges völgyi vállalás. |
| 23 | Tárnok, Nóri; (Marika/Pista telefonos forrás) | 09+20 VAGY17+20 VAGY34; Tárnok/Nóri előzménye ágfüggő | Egy számra szóló ajánlás; 24 kiesik, nagyterem még nincs lefoglalva. |
| 24 | Nixara, két plakátolvasó | Nixara 03 biztos; 16-os kép/hátlap VAGY19-es saját felirat | Olvasható előtéri korlát; 23 kiesik, 34 sem nyitja vissza. |
| 25 | Nóri, haver telefonon | Nóri 23 biztos; 20 nem biztos | Valódi Takony-kezdés; végleges nagytermi vállalás. |
| 26 | Feri, Pali, kabátos vendég, (Nixara) | Feri 07/15 és Pali 15 biztos | Színpadról csengő nem hallható; írott pultátadás, végleges előtér. |
| 27 | Bori, Zita, földszinti szomszéd | 02/03/21 biztos; Zita 20 nem biztos; szomszéd neve új | Két tényleges vendég; közvetlen E4, Takony nem játszik. |
| 28 | Tárnok, Nóri, haver, turnéstáb, Takony csoport | Tárnok 23/Nóri 25/haver 25 biztos | Késés és tokakadály; E1 saját szám VAGY E4 átadott idő. |
| 29 | Nixara, ruhatári vendégek, (Tárnok/Kecske E2-nél; Feri/Pali) | Nixara 24/Feri 26 biztos; Tárnok/Kecske lehet új képernyős találkozás | Nyíl javítása; valódi pultátvétel és két tartozás VAGY végigvitt pult és E4. |
| 30 | Kecske, Kádé, tombolás segítő, helyi közönség, Takony | Kádé 22/segítő 18 biztos; Kecske 04 nem biztos | Eső miatt megváltozott hallgatási hely; működő hang, E3. |
| 31 | Pista, (Bori átadásban; Marika a végén) | 02 VAGY03 biztos, másik nem; Pista új | Ledolgozott szállítás/visszafuvar, tiszta csomagolás, párhuzamos 32/33. |
| 32 | Marika, (helyi evők, Pista/Lali háttér) | Pista 31 ismert; Marika 31 bemutatása feltételes; 33 nem biztos | Négy adag késik, munkát Káel befejezi; Marika saját tanúsága. |
| 33 | Pista, Lali, Marika ablaknál | Pista 31 biztos; Marika 32 nem biztos; Lali új lehet | Közös hangpróba működik; Káel utasítást követ; 32 még várhat. |
| 34 | Marika, Pista, Lali, Takony, (Nóri telefonon) | 32 ÉS33 biztos; Nóri 06/20 nem biztos | Teljes parti felvétel + két munkatanú; 23 külön alternatívája. |

## 5. Küldetésenkénti hangminták és ágkorlátok

Minden alábbi csomag hat kulcsmondatot tartalmaz. **Nem komplett párbeszéd**, hanem használható, helyzethez kötött mintasor; a választás és visszakérdezés teljes ágait a Qxx-lap írja. A szögletes előadási megjegyzés nem felirat. A forrásból szó szerint átvett fordulatokat a lap végén jelöljük. A mintaszámozás a tervezésben stabil; élesítéskor VO-ID-re kell képezni.

### Q01 · Csak a jénait

**Belépés/hely:** közös lakás → szomszéd; tál és tető nálunk. **Bemutatás:** Bori nem mutatkozik be lakótársként; a tálgazdát Bori megszólítja szerepnéven vagy Ilusként csak a választott összevonásnál. A Vakáram-rést a gazda hallomásként hozza, nem foglalási ígéretként.

1. Bori: „A jénait vidd vissza. Az alját is, a hozzá való tetővel.” [A két tárgyra külön mutat.]
2. Tálgazda: „Ez beleesik. Látod? Nem ez a teteje.” [Felemeli, majd megfogja a beeső fedőt; nem sérül meg.]
3. Káel: „Így legalább egymásba lehet rakni.” [Elégedett bólintás, aztán megfordul a javításért.]
4. Tálgazda: „A szombati Vakáram elé már nincs meg a nyitóbanda. Azt beszélték.” [A tálat közben megtörli.]
5. Káel: „Hát mi pont ráérünk. Ilyen szerencséjük is ritkán van.” [Az odaillő tetőt most tényleg rápróbálja.]
6. Bori: „Tárnok pakolót kér. Nixara két kart. Egyiket a másik után is elbírod.” [Két elérhetőséget ír, külön sorba.]

**Korlát/kilépés:** 02 és 03 nyit; 31 még nem. Nem mondhatjuk, hogy Nóri már kiválasztotta a Takonyt, vagy Bori garantál egy fellépést. A tálcsere javítva történik meg, nem poénra elengedve.

### Q02 · Csörög a lábdob

**Belépés/hely:** városi pakoló/próbahely; Tárnok cucca. **Bemutatás:** első képernyős megjelenésnél „Tárnok, a Betegszar dobosa” névcímke és feladat; a baráti köszönés nem 03-emlék. Csipesz csak akkor beszélhet, ha a jelenet ténylegesen szerepelteti.

1. Tárnok: „Segítesz kipakolni, beviszlek. Az anyákat ne hagyd el.” [Poharat és dobot külön helyre tesz.]
2. Káel: „Beraktam a lyukon. Ott biztos nem viszi el senki.” [A csörgés után is a megoldása előnyét keresi.]
3. Tárnok: „Ha csörgőt szeretnék bele, már szóltam volna.” [Szem becsuk, egyetlen próbáló ütés.]
4. Káel: „Akkor ez most belső pakolás.” [Letérít kabátot, ujjal végigtapintja az elért részt.]
5. Tárnok: „Billentem. Te a kabátra szedd, egyesével.” [Tartja a dobot, nem hagyja Káelre a hangszer szétszedését.]
6. Tárnok: „Kecskének is kell ember. Kádé a faluházhoz keres. Szólok nekik.” [A begyűjtött anyákat megszámolja, utána telefonért nyúl.]

**Korlát/kilépés:** belépő és munkával szerzett ajánlás; nem ingyen dobfelszerelés. Bori automatikus parti üzenete csak ha ez az első teljesített 02/03. Nem ígéri Tárnok a 23 meghallgatását előfeltételek nélkül.

### Q03 · Fekete a feketén

**Belépés/hely:** ablakos közös szoba, sajtófotó. **Bemutatás:** Nixara a saját marketinges szerepében van, nem a banda énekeseként. A többi Vaginal Reflux-tag csoport, nincs rögzített neve/posztja. A végi Nóri/Feri bemutatás két külön emberhez vezet.

1. Nixara: „Tíz perc, két kar. A háttér legyen olyan, amin mi is megmaradunk.” [Telefon képkeretét ellenőrzi.]
2. Káel: „Fekete banda, fekete háttér. Végre valami összeillik.” [Két kézzel széthúzza a függönyt.]
3. Nixara: „A kijelzőn én vagyok az egyik piros pont.” [Cigire, majd ablakbeli tükrére néz.]
4. Káel: „A másik már a közönség.” [Megfordul a világosabb huzatért; nem sértődött.]
5. Nixara: „Ezt tartsd. Az arcok maradjanak benne, a kanapét nem szerződtettük.” [Alulról visszaigazítja a huzat szélét.]
6. Nixara: „Nóri a saját estjét szervezi. Feri az előteret viszi. Két külön ajánlat.” [Külön-külön adja át az elérhetőséget/bemutatást.]

**Korlát/kilépés:** 06/07; első 02/03 teljesítésnél 31 automatikus átadás. A 16 hurkatöltős címlapja ne legyen e sajtóképpel összekeverve: a 03-nak van vállalható kész képe, a későbbi tévedés külön anyag. Tárnok munkájáról nincs emlék 02 nélkül.

### Q04 · Két név, egy torok

**Belépés/hely:** zenebolt hallgatópultja. **Bemutatás:** Kecske ajánlásból érkezett kapcsolat lehet, a tulajdonos új. Kecske két pontos szerepe itt egyszer világosan elhangzik.

1. Kecske: „Exhumed Divinity: basszus. Kuru: ének. A két cédulára két külön sor.” [A tokokat a megfelelő felvétel mellé teszi.]
2. Káel: „Ugyanaz az ember. Minek kétszer megjegyezni?” [Mindkét szerepet mindkettőre írná.]
3. Káel: „CD amúgy is elavult, ki a faszom vesz CD-t ha egy kattintás a telefonomon” [A tokok között magyaráz, saját véleményként.]
4. Tulajdonos: „Akkor hallgassuk meg, hol énekel ezen.” [Széket húz, fejhallgatót ad; nem kezd általános technológiai vitát.]
5. Káel: „Így könnyű. Rá van énekelve, hogy nincs.” [Javítja a cédulát, nem tanulja meg ettől az összes posztot.]
6. Kecske: „Fönt egy ingyenóra van. Tárnok a Takonyt venné. Én kazettát mentenék. Mindkettő nem fér bele.” [Egy ujj, két tok; megvárja a választ.]

**Korlát/kilépés:** nem állítjuk az egyik feladatot már teljesítettnek. A stúdióóra közös erőforrás, nem két külön foglalható óra. A CD-mondatot nem adja vissza narrátori felirat igazságként.

### Q05 · A faluház kulcsa

**Belépés/hely:** völgyi faluház iroda, majd terem. **Bemutatás:** Kádé szerepe gitáros és szervező; Éva a gondnok. Az északi völgyi falu hangja nem a parti falu nyelvjárása.

1. Kádé: „Éva adja a kulcsot. A terem az övé, a koszt a miénk lesz.” [Nyitott tenyérrel jelzi az iroda előtti megállást.]
2. Éva: „Azt a tálcát ne—” [A kutyák után fordul; a félbehagyás az irattálcára vonatkozik.]
3. Káel: „Legalább rákerült, hogy húsos ügy.” [A foltos lapot csak a szélén fogja, aztán felmosóért megy.]
4. Éva: „Tiszta példány kell. Az aláírásnak ide kell férnie.” [Új lapot tesz ki, nem új büntetőfeladatot talál ki.]
5. Kádé: „A két karcot a múltkori lábdob húzta. Most kell alá valami.” [Lábbal nem rugdossa tovább a sérült padlót.]
6. Éva: „Hatig személyesen hosszabbítotok. Ha nem, a terem és az udvar megy a táncosoknak.” [Órát és a két helyet egy lapon mutatja.]

**Korlát/kilépés:** a kutyás rendrakás nem indít rejtett 11-időfogyást. Nem ígér örök kulcsot vagy pénzzel visszavásárolható lejárt foglalást. 11 és 12 külön folytatás, egyik sincs kész.

### Q06 · A kirakat másik oldala

**Belépés/hely:** kirakat, megálló, vissza. **Bemutatás:** Nóri csak 03-beli elérhetőségnél röviden bemutatkozik; a téves címre küldött anya új. Varró a papíron szerepelhet, nincs kötelező személyes találkozás.

1. Nóri: „Kintről nézd. Innen mindkettő jó helyen van.” [A belső lap szélét tartja, Káelt kiküldi elé.]
2. Anya: „A fiam dobozát keresem. Nem azt kérdeztem, hol kezdődik a zene.” [A megálló felé indul, a kapott címet nézi.]
3. Káel: „Jó helyre tetszett jönni. Én küldtem rossz helyre.” [Utánaüget, nyitott kézzel megáll mellette.]
4. Nóri: „Ezen az én estem neve van. Az a másik cím.” [Nem puszta névfelismerést, hanem két külön rendezvényt tisztáz.]
5. Káel: „A két fele külön jó volt. Most már együtt is jó.” [Belül odébb húzza a lapot, kintről újra ellenőrzi.]
6. Anya: „Varrónál maradt. A saját holmiját se adták oda neki.” [A fiát érintő állítást adja, nem a zenekarok politikáját magyarázza.]

**Korlát/kilépés:** 13/14 lehetőség. A bakancs és a fél műszak konkrétumát a 13 bontja ki; Nóri nem állíthatja, hogy Káel már visszavitte. A két cím hiba, nem titkos közös est.

### Q07 · Két kassza, egy ajtó

**Belépés/hely:** Kettes Kassza sor, előtér és nagytermi ajtó. **Bemutatás:** Feri első személyes köszönése lehet; Pali itt csak akkor megismert, ha valóban megszólal/bemutatják.

1. Feri: „A sort viszed, tied egy előtéri vendégjegy.” [A jegytípust megmutatja; a szó feliratban is szerepel.]
2. Káel: „Ugyanilyen? Akkor maga is a rendes sorba áll.” [Elveszi a vendég kabátját, rossz irányt mutat.]
3. Vendég: „Most akkor a kabátom jutott be, vagy én?” [Jegyét és üres kezét egymás mellé tartja.]
4. Feri: „A nagyterem külön. A fogas meg—” [Második szolgáltatást kezdene felsorolni.]
5. Káel: „A kabát visszajár. A jeggyel eddig az ajtóig lehet menni.” [Előbb visszaadja, majd az ajtóra mutat.]
6. Feri: „A ruhatárhoz is kell ember. Azt külön leírjuk.” [Átadási pontot jelez, Nixara számára is elkérhető ajánlattal.]

**Korlát/kilépés:** 15/16 és 08 megnyílhat. Az előtéri jegyért ledolgozott sor nem nagytermi belépő. A 07 vendég ne legyen utólag a 27 szomszédjaként vagy a 25 haverjaként névtelenül újrahasznosítva.

### Q08 · Kölcsön gurul

**Belépés/hely:** városi cuccszállítás → lakóház, mosókonyha. **Bemutatás:** Ilus lehet új; 01-es tálgazdaként csak az előre választott összevonásnál ismerős. 04 és 07 közül csak az egyik kötelező.

1. Bori: „Egy forduló. Utána Ilus viszi a pokrócokat.” [A közös kézikocsira mutat; nem autókulcsot ad.]
2. Ilus: „Nekem nem a kábel kell. Az alja jöjjön ki.” [A kivehető bélést megemelné.]
3. Káel: „Úgy kötöttem, hogy egyben maradjon. Sikerült.” [A csomó közepébe néz, és már bontani kezdi.]
4. Ilus: „Akkor én addig itt vagyok.” [Szó nélkül leül a szennyesre.]
5. Káel: „Elviszem én a pokrócokat. Ez most lábon gurul.” [Ténylegesen felemeli és a mosókonyhába viszi.]
6. Bori: „Az aljlap meg a heveder még nincs meg. A gangon végigkérdezzük.” [Két hiányt ír, nem mindent késznek pipál.]

**Korlát/kilépés:** 21. 04 nélküli úton nincs „a stúdióba vittük”; 07 nélküli úton nincs „Feri jegyéért toltuk”. Semleges „a cuccot vittük” mindkettőn működik.

### Q09 · Egy perc szenny

**Belépés/hely:** stúdió élő felvétel; egyetlen ingyenóra. **Bemutatás:** Tárnok és Kecske a 04-es előzményből megismert kapcsolatok, a Takony névtelen tagját szerep és hang azonosítja.

1. Tárnok: „Ha most játszotok, Kecske kazettája ma nem megy át. Ezt vállalod?” [Ajtó előtt kivár, nem a választás után közli.]
2. Káel: „Ennyit kértél.” [Pontosan egy percnél leint, óráját mutatja.]
3. Takony-tag: „A számnak még van vége.” [Nem indul újra nélküle; a lezáratlan ritmust jelzi.]
4. Káel: „Akkor már ráadásunk is van. Húsz másodperc, meg se kell írni.” [Visszahallgatás közben elégedetten bólogat.]
5. Tárnok: „Az órát tedd el. Akkor hagyd abba, amikor mi.” [Jól látható, egyszerű leállító jelet mutat.]
6. Káel: „Most a végét is odatettem. Ugyanazért az árért.” [Zsebre teszi az órát; a teljes felvétel végét kivárja.]

**Korlát/kilépés:** 10 végleg kiesik, teljes élő anyag van. Nem mondja Kecske, hogy archiváltak, és nincs ingyen ráadásóra. Az utolsó mondat árat említ, de a stúdió itt ténylegesen ingyenes munkaalku, nem vásárlás.

### Q10 · Két banda, egy kazetta

**Belépés/hely:** stúdió kazettamásoló helye. **Bemutatás:** Kecske ismert 04; Móni csak szerepeltetve bemutatott segítő. A szalagon hallott hang nem élő, helyszíni szereplő.

1. Kecske: „Ezzel a másolással elmegy az ingyenóra. A Takonyt ma nem vesszük föl.” [Kétoldalas kazettát letesz; választást vár.]
2. Káel: „Taps. Vége. Legalább ezt már én is hallom.” [Leállít és kabátért nyúl.]
3. Szalaghang: „Valaki engedjen már ki, rajtam a kabát!” [Szalagos hangszín, képernyőn felvételforrás-jelölés.]
4. Kecske: „Most figyeld, mi jön az ajtó után.” [Visszateker, nem elmagyarázza előre a 17 teljes megfejtését.]
5. Káel: „Ez hosszabb búcsú, mint a szám.” [Leveszi a kabátot, a másolást a taps elé állítja.]
6. Kecske: „Az utolsó kattanásig hagyd. Utána megnézzük, ki maradt rajta.” [A teljes oldal végét kivárja.]

**Korlát/kilépés:** 09 kiesik, 17 nyit. A megmentett teljes kazetta még nem azonos a 17 engedélyezett külön Takony-másolatával. Az ajtós hang Kecskéé a későbbi megfejtés szerint; a vágás ezt ne változtassa meg.

### Q11 · A terem estig tart

**Belépés/hely:** völgyi fuvar kocsmai megállása; tíz perc hatig, öt perc gyalog. **Bemutatás:** sofőr új, Éva és Kádé ismert 05. A táncosok bukáskor lépnek elő saját jogosultságukkal.

1. Éva: „Hatkor átadom. Nem telefonon hosszabbítunk, személyesen.” [Telefonhang; az idő látható is.]
2. Sofőr: „A pályán túl van. Öt perc gyalog. Ezt a hat rekeszt még leviszem.” [A tetőre, majd a pincelépcsőre mutat.]
3. Káel: „Ha segítek, hamarabb lesz ingyen fuvar.” [A rekeszek és az óra közt néz; hibás időbecslése világos.]
4. Káel, gyalogos ág: „A papírnak most sétálni kell.” [Elindul a felismerhető gyalogúton, lapját fogja.]
5. Éva, siker: „Ide az aláírást. A terem és az udvar marad.” [A lejáratot ténylegesen meghosszabbítja.]
6. Éva, bukás: „Hat elmúlt. A táncosok már átvették. A bőröndöt még segíthetsz bevinni.” [A másik foglaló felé fordul; nincs gúny.]

**Korlát/kilépés:** 5/6 kizáró ág. A segítség után nem jutalmazzuk titkos gyorsítással; a gyalogút nincs önkényesen lezárva. Siker 18, bukás E3 zárva. Káel a bukást is átkeretezheti („Legalább a szóda leért”), de a veszteség kimondva marad.

### Q12 · A dobszőnyeg alja

**Belépés/hely:** SlopCity raktár/udvar; vidéki felhasználásra mentés. **Bemutatás:** Tárnok ismert 02. A 11 még lehet nyitott, sikeres vagy elbukott; a tárgyat ettől nem kell másik településre tenni.

1. Tárnok: „Porold ki. A dob alá kell, nem az ebéd alá.” [Tekercs sérülő végét megemeli.]
2. Káel: „Ebben már van evőeszköz.” [A száradt villát nézi, majd rosszul támaszt rá.]
3. Tárnok: „A művházas buli. Ott még adtak villát.” [Rezignáltan a kiszakadt részre pillant.]
4. Káel: „Akkor ez a vendéglátós fele volt.” [Letérdel, ép és rohadt rész határát követi.]
5. Tárnok: „Eddig vágjuk. Utána próbáljuk meg a lábdobbal.” [Ő jelöli a vágást; Káel segít és a csúszást figyeli.]
6. Káel: „A villa maradhat? Elmosom. Az még nem szakadt ki.” [Ténylegesen elviszi mosni; nem tekinti a szőnyeget hibátlannak.]

**Korlát/kilépés:** 12 nem falusi küldetéshely, nem szőnyegvásárlás. 11 bukásakor Tárnok nem mondhatja biztosra a 22 koncertjét; „ha még megvan az udvar” vagy „most a szőnyeg legalább használható” ági zárás kell.

### Q13 · Kié a doboz?

**Belépés/hely:** közös öltöző, hátsó folyosó, kinti átadás. **Bemutatás:** Varró és a fellépő első személyes jelenete lehet; anya 06 ismert, jelenléte opcionális. A fellépő etnikuma történeti körülmény, nem hangutánzási utasítás.

1. Varró: „A hátsó folyosóra csak tag jöhet. Vidd ki, ott vár.” [Az ajtós/kulcsfüzet irányába hárít.]
2. Káel: „A cipője nem tag? Akkor az miért jöhetett?” [A dobozból kilógó fűzőt óvatosan kiveszi a kutya szájából.]
3. Fellépő: „Hajnalban hazaküldtek a rakodásról. Ebben kellett volna dolgoznom.” [A bakancs talpát és fűzőjét ellenőrzi.]
4. Káel: „Elmondom a főnöködnek, hogy itt maradt.” [Felajánlást tesz, nem automatikus megoldást jelent be.]
5. Fellépő: „És azt a fél műszakot ki fizeti ki?” [Kivár; nem nevet a poén kedvéért.]
6. Káel: „A bakancsot visszahoztam. A reggelt ettől nem.” [Leteszi elé az épen visszahozott dobozt; a gyakorlati lezárást megvárja.]

**Korlát/kilépés:** a fellépő kérheti, hogy ne telefonáljanak a munkáltatójának; engedély nélkül nincs ilyen akció. Nincs kötelező megbocsátás, ingyenjegyes kárpótlás vagy „csak félreértés” feloldás. A vicc Varró rendjén és Káel hibás leegyszerűsítésén van. A 13 kárát nem törli a 19; a programlap látványa nyitja 19-et.

### Q14 · A támogatói leves

**Belépés/hely:** Nóri konyhája és kasszája, munka az ételért. **Bemutatás:** két konyhai dolgozó név/szerep szerint különbözzön; Zita akkor is bemutatható, ha 20 még nem él. 13 nincs megkövetelve.

1. Nóri: „Aki dolgozott, annak félretettük. Csak azt hozd vissza, amiről a gazdája lemondott.” [Merőkanál a kezében; pontos tulajdonosra kérdez.]
2. Káel: „Asztalon maradt, tehát szabad. Én is így kaptam széket.” [Összeszedné a rossz szelvényeket.]
3. Első konyhás: „A jegyem kint van. A kezem még bent.” [Zsíros vízből emeli ki a kezét.]
4. Második konyhás: „Nekem is kellett volna az, csak elmentem tálért.” [Egyetlen saját igényt mond, nem az első káromkodását ismétli.]
5. Káel: „Akkor végigkérdezem. A gazdátlan nem ugyanaz, mint aki most mosogat.” [Visszaindul a konyhába, borítékot vesz.]
6. Nóri: „Két visszaadott hely, két név. A kapunál személyesen add oda.” [Név szerint ellenőrzi, az átadás még függőben marad.]

**Korlát/kilépés:** 20 nincs kész a borítékolástól. A leves támogató ára létezik, Káel saját tányérja munkával rendeződik. Nóri vitáztatása a szervezési póz poénja, nem a konyhások jogos helyének kigúnyolása.

### Q15 · A ruhatár kulcsa

**Belépés/hely:** ruhatár; tíz perc nyolcig, állványok közé esett kulcs. **Bemutatás:** Pali új lehet, a tartalék üzemeltető csak bukóágon szükséges. A határidő a döntés előtt látszik és elhangzik.

1. Pali: „Nyolckor itt kell a kulcs meg a neved. Ha üres a sor, a tartalék nyit.” [Aláíráshelyet és faliórát együtt mutat.]
2. Káel: „A zsinór ingyen volt. A kulcs azért még megvan. Valahol.” [Elszakadt zsinórt mutat, aztán leguggol.]
3. Feri: „Aki összekerekezi a tiszta követ, fizetheti a takarítást.” [A kitolható állványokra néz.]
4. Káel, tolós ág: „Akkor én mosok föl. Előbb legyen meg a kulcs.” [Kitolja az állványt, vállalja a saját munkát.]
5. Pali, siker: „Kulcs megvan, név megvan. Átvettem.” [Aláír, ellenőrzi a kezet váltó kulcsot.]
6. Tartalék üzemeltető, bukás: „Én már átvettem. A kulcsot Palinak add, az előtér most az enyém.” [Saját átvételi lapot mutat.]

**Korlát/kilépés:** Feri pénzes fenyegetését Káel saját felmosással rendezi, nem vásárol új időt.5/6 külön ág. A kabátonkénti pakolás után a későn megtalált kulcs visszajár, az E2 nem.26 csak a sikeres 15 után.

### Q16 · A címlap hátulja

**Belépés/hely:** Alíz nyomdája; két nyomat és Takony-fotó. **Bemutatás:** Nixara ismert 03, Alíz új lehet. A hurkatöltős anyag a 16 nyomdai ügyének képe, nem kötelezően a 03 vállalható sajtóképe.

1. Nixara: „Ebből lett a címlap. Most már te is látod.” [Káel elé fordítja a képet, nem engedi véletlenül publikálni újra.]
2. Káel: „Akkor a hurkát is el lehet számolni?” [A fotó sarkát fogja; saját ingyenigényén viccel.]
3. Alíz: „Egy ép nagyítás kell. A próbanyomat hátát is hozzátok.” [Két tiszta helyet készít a lapon.]
4. Káel: „Legalább egyszer olvasható leszek egy borítón.” [A homlokára átkenődött feliratot követi az ujjával.]
5. Alíz: „A festék friss. Külön fogd őket.” [Selejtes ívekhez mutat; megkereshető tiszta példány.]
6. Káel: „Csak az előtérbe. A nagyterem ajtajáig elmehetek, azon túl ezzel nem.” [Az ép hátlapot hangosan felolvassa, ajtóhatárt tisztáz.]

**Korlát/kilépés:** 24 anyaga megvan. Ha 19 nincs, nem hivatkozik visszakapott torokcukros eredetire; ha 20 nincs, Nóri ajánlásáról nincs tény. A hibás nyomat ne legyen alternatív nagytermi belépő.

### Q17 · A szalag két vége

**Belépés/hely:**10 után, kazettavisszahallgatás és engedélykérés. **Bemutatás:** Kecske ismert; a magnót hozó Takony-tag telefonon is szerep/név szerint azonosítható, hangszer nélkül.

1. Káel: „Kecske van az elején. Akkor ráírom, hogy Kuru.” [Toll a rossz címke fölött.]
2. Szalag/Kecske: „Valaki engedjen már ki, rajtam a kabát!” [Ugyanaz a felvétel, mint 10-ben, ne új előadásként rögzítsék.]
3. Kecske: „Ez én vagyok. A szám már nem.” [Ajtócsapódás után indítja a zenei részt.]
4. Káel: „Mondtam, hogy te nyitod.” [Az ajtóhangra mosolyog, a címkét közben javítja.]
5. Takony-tag telefonon: „A mi számunk. Külön lemásolhatjátok, ezt a teljes változatot.” [Az engedély tárgya egyértelmű, nem minden régi próbára szól.]
6. Kecske: „Takony. Kezdete: a kabátos mondat után. Így legközelebb is megtaláljuk.” [A másolat tokjára ír, nem a teljes kazettát címkézi át.]

**Korlát/kilépés:** 23 csak 20-cal együtt, vagy független 34-ből. 09-emléket nem idézhet senki. A felvétel engedélye külön beat, nem elhagyható vágás; Nóri vendégeinek átadása még ettől nem teljesült.

### Q18 · A faluban marad

**Belépés/hely:** völgyi faluház udvara → a helyi segítő háza. **Bemutatás:** Kádé ismert 05/11; a tombolás segítő most saját hangfalának gazdájaként jelenik meg. A 12 vagy 21 még nem kötelezően kész.

1. Kádé: „A hangfalat próbáljuk. A szombati fellépést még nem hirdetjük.” [A kölcsönláda felé mutat.]
2. Káel: „Szombaton ingyen Takony!” [A próbabemondást rögtön meghívásnak használja.]
3. Helyi visszakiáltó: „Hánykor?” [Ablakból, hétköznapi érdeklődéssel; nem groteszk tömegkórus.]
4. Káel: „A Takonnyal még én sem tudtam megegyezni. Most a hangfal biztos.” [Újra a mikrofonba mondja, ugyanannak az utcának.]
5. Segítő: „Akkor ezt most hazaviszed hozzám. Szombatig elteszem.” [Kulcsot vesz elő, a saját kamráját mutatja.]
6. Kádé: „A láda itt marad. A dob alját még el kell intéznünk.” [Ha 12/21 már kész: „A dob alja is megvan. Az udvart még vállalnunk kell.”]

**Korlát/kilépés:** a korrekció nyilvános, nem csak Kádénak súgott bocsánatkérés. A hangfal valóban a faluban marad; nem lesz Káel tulajdona. A segítő nem nevezhető Marikának, a 30 Kuru-énekesét még nem kötelezően ismeri Káel személyesen.

### Q19 · A levett név

**Belépés/hely:** Alíz nyomdája, pénteki személyes ablak. **Bemutatás:** Varró ismert 13; Alíz 16 nélkül új lehet. A 13 kárt szenvedő fellépője nincs automatikusan jelen a nyomdában.

1. Varró: „A nevet itt húzzuk le. Az eredetit személyesen adom vissza.” [Az átvételi helyhez áll; nem saját fellépési ajánlatot ad.]
2. Alíz, ha új: „Alíz vagyok. Ezt az anyagot kaptam nyomásra.” [A jóváhagyott példányt külön teszi; ha ismert: „Ezt kaptam nyomásra.”]
3. Káel: „Egyet azért elvinnék. Hogy megmutassam, hol nem játszunk.” [Emléklapot kérne, megint félreérthető példányt gyártva.]
4. Alíz: „Ha ezt újranyomom, ugyanúgy rajta lesztek.” [Nem indítja el a gépet, kivárja a korrekciót.]
5. Káel: „Akkor a régit kérem vissza. A nevünket, nem az estét.” [Visszateszi a lapot, átveszi az eredeti torokcukros feliratot.]
6. Káel: „Nóri kapujába most nem érek át. A két helyet más adja oda.” [A lezárt városi választást állapítja meg, nem telefonnal teljesíti 20-at.]

**Korlát/kilépés:** név ténylegesen levéve + eredeti átadva a siker; utána 20 kizárt. A 13 fél műszakjának nincs automatikus rendezése. A 34 ajánlása továbbra is önálló út lehet 23-hoz; 24 kiadása ezt is lezárja. A6 sor állítás, nem új megkerülő megbízás.

### Q20 · Akiért félretették

**Belépés/hely:** Nóri kapuja, ugyanazon péntek 16:30–16:45. **Bemutatás:** két konyhás 14 ismert; Zita új lehet. A 13 és 19 nincs automatikusan teljesítve; 19 innen már kiesik.

1. Nóri: „A két boríték annak a két embernek megy. A nevük rajta van.” [Személyes átadást kér, a sor előtt ellenőriz.]
2. Káel: „És az első szerencsés…” [Meglengeti a borítékokat, váratlanul sorsolásnak hangzik.]
3. Első konyhás: „Mit sorsolsz, te fasz? Rajta van a nevem.” [A saját borítékra mutat; nem támad rá.]
4. Káel: „Nem sorsolás. Ő mosogatott, ez az övé. A másikat is a gazdája kapja.” [Végigmegy a soron, majd külön átadja mindkettőt.]
5. Zita: „Két név, két átvétel. A sor többi része nem kapta meg helyettük.” [Kipipál, nem újabb névtelen belépőket oszt.]
6. Káel, a pinceprogram láttán: „Mi oda fellépést nem ígértünk. A nevünk került rá.” [Megmutatja az érintetteknek; nem kezdi újra 19 nyomdai átvételét.]

**Korlát/kilépés:** a vendégek jogát nem jóindulatú nyereményként keretezzük. 13 nélkül nincs „a bakancs után már ezt is elintéztem”; 19 nélkül nincs „már levették”. Nóri munkára szóló ajánlása megvan, a 23-hoz 09/17 vagy külön 34 kell. A 20 nem időzített feliratolvasási verseny.

### Q21 · Leltár a gangon

**Belépés/hely:** lakóházi gang → lakások/mosókonyha → kocsitároló. **Bemutatás:** Ilus 08 ismert, a nadrágszíjas lakó új egyszeri szerep. Bori két helyét a neki adott szállásért kapta, nem Káel vásárolta.

1. Bori: „Mindenki azt hozta le, amiről azt hiszi, hogy a kocsié.” [Füzetével sorba rendezi a tárgyakat.]
2. Lakó: „Ha ezt elviszed, én mivel tartom fönt a gatyám?” [A Káelre csatolt nadrágszíjra néz.]
3. Káel: „Legalább kiderült, hogy teherbíró.” [Lecsatolja és visszaadja; nem tartja meg a poén után.]
4. Bori: „A heveder még a kábelnél. Az aljlap a mosókonyhában szárad.” [Külön ellenőrzi a forrást, a kocsi összeállítása még hátravan.]
5. Káel: „Most már a saját alján áll. Nadrág nélkül is.” [A helyes lapot és hevedert felszereli, kocsi-próba.]
6. Bori: „Két nagytermi helyet kaptam a szállásért. Egy a tiéd lehet, a másikhoz még rendes nevet mondunk.” [Vendégjogot mutat, nem karszalagot oszt előre.]

**Korlát/kilépés:** a 21 kocsit adhat 22 alternatívájához; nem teljesíti 12-t. 27-hez 02 ÉS03 is kell, 21 önmagában nem finálé. A szomszéd személyes neve és meghívása 27-ben válik ténnyé.

### Q22 · Udvar lefoglalva

**Belépés/hely:** völgyi faluházi fedett udvar; hangfal 18 óta helyben. **Bemutatás:** Kádé/segítő ismertek. Éva jelenléte opcionális, nem új jogosultságpróba. A választott dob-alap előzményét külön kell kezelni.

1. Kádé: „Ide rajzold. Utána az ajtókat is kinyitjuk.” [Még nem írja ki a bandákat.]
2. Segítő: „A konyhából is ki kell tudnunk jönni.” [Ajtót próbál, a dobosszéket feldöntő mozdulat látható.]
3. Káel: „Akkor a dobos is kapott bejárót.” [Megfogja a széket, két lépéssel odébb viszi a kijelölést.]
4. Kádé: „Most az összes ajtót. Csak utána pakolunk rá.” [Végigjárja a használati útvonalakat.]
5. Káel, 12-es út: „A mentett szőnyeg ide jön.” [Valódi szőnyeget terít.] /21-es út: „A dobogólapot a kocsin hozzuk ki.” [A faluház raktárából gurítják.]
6. Kádé: „Ha most az udvart vállalod, szombaton itt játszunk. A városi színpadok és Bori nézőtéri terve kimarad.” [Kivárja a végleges választást; utána írja ki a két bandát.]

**Korlát/kilépés:** a5 sor csak érvényes forrásával szólhat; mindkettő meglétekor választott tárgy szerint. A helyszínvéglegesítés lezár 25/26/27-et és a hétköznapokat, beleértve 31–34-et. Kecskét nem kell korábbról ismerősnek feltételezni; 30-ban bemutatható.

### Q23 · A vállalható perc

**Belépés/hely:** meghallgatás → Nóri közösségi helyének bejárata és székpakolás. **Bemutatás:** a 3. fejezet három forráskulcsa az irányadó. A tiszta 03→parti 34 úton Tárnok első képernyős találkozása lehet; Nóri is lehet csak elérhetőségből ismert. Rövid, feltételes bemutatás ne vegye el újra a meghallgatási időt.

1. Tárnok, ha új: „Tárnok vagyok, a Betegszar dobosa. Nóri átküldte a parti felvételt.” [Kezével rövid köszönés.] /ha ismert: „Azt az egy számot hallgassuk meg.” [A lejátszóhoz fordul.]
2. Nóri, 20-as forrás: „Az átadást láttam. Most a bandát hallanám.” /parti forrás: „Marika és Pista a munkádról beszélt. A zenét most hallgatjuk meg.” [Egyik esetben sem nevez munkatanúságot zenészi ajánlásnak.]
3. Káel, 09: „Ezt végül végigvettük, nyolcvan másodperc.” /17: „Ez a kazetta végéről van, a mi számunk, engedéllyel.” /34: „Ez a második parti felvétel. Ezen már mi vagyunk a képen.” [Ujja még nem indítja el.]
4. Nóri: „Indulnom kell nyitni. Hozd utánam, de most már a hangot is.” [Feláll, a kijárat felé indul; a baj Káel történetmeséléséből következik.]
5. Káel: „Te hallgasd, én viszem a székeket. A beszédem így nem szól rá.” [Elindítja, ténylegesen beáll pakolni; a teljes szám lemegy.]
6. Tárnok: „A végén egyszerre hagyják abba.” [Rövid bólintás.] Káel válaszváltozat: „Ezt ráadásban is vállaljuk.” [Újabb székért fordul, nem meghatódott felismerés.]

**Korlát/kilépés:** a6 egyetlen rövid válaszváltásként két egymás utáni VO-sort kap. A siker a meghallgatott anyag+munka+jelentkezés rögzítése után zárja 24-et; 25 még vállalandó. A parti forrás nem kap hamis 02/09/17/20 visszaemlékezést. Ha 24 már teljesült, nincs lejátszható 23 vagy új ajánlási commit; udvarias, konkrét elutasítás: „Az előteret már a saját nevetekkel vállaltátok.” Ha 34 és 20 is megvan, Nóri a valóban látott 20-at is megemlítheti, de nem kell minden ajánlást összeadva felmondani.

### Q24 · A saját nevünkben

**Belépés/hely:** utcai plakátkirakat. **Bemutatás:** Nixara 03 biztos; Alíz 16 és Feri 07 nem biztos, mert 19-ből is jöhetünk. A két plakátolvasó új hétköznapi érdeklődő.

1. Nixara: „Ha az előtéri programot a Takony nevével kiadjuk, a nagytermi jelentkezés lekerül.” [A jóváhagyás előtt, nem utólag mondja.]
2. Káel: „A barna szalag ingyen volt. A sarkát legalább megtartja.” [Rányomja a jegykorlátot takaró csíkot.]
3. Első érdeklődő: „Ezzel a Vakáram is olcsóbb?” [Az összefüggést keresi, nem tudatosan akar csalni.]
4. Káel: „Nem. A szalag alatt maradt, hogy csak az előtér. Eddig az ajtóig.” [Utánuk lép, visszamutat a megfelelő térre.]
5. Nixara: „Az ár mellé kerül. A megállóból is el lehessen olvasni.” [Új, tiszta példányt helyez ki.]
6. Káel: „A mi nevünk van rajta, a mi ajtónkig. Ezt adjuk ki.” [A saját 16-képet vagy 19-feliratot ellenőrzi és jóváhagy.]

**Korlát/kilépés:** 19-es út/16 nélkül nincs hurkatöltős képes emlék vagy próbanyomat hordása.16-os út/19 nélkül nincs állítás a levett pinceprogramról. A siker 23-at a 34 útjával együtt kizárja; nem foglalja le még a 26 szombatját. A jegy olcsóbb volta nem Káel felszerelésköltése.

### Q25 · Egy sor a műsorlapon

**Belépés/hely:** nagytermi visszaigazolás, bejárat/programkiírás; haver telefonon. **Bemutatás:** Nóri 23 biztos; a műszakos haver új szerep lehet. Nóri 20-as vagy parti forrása a 23-ban már kiválasztott, nem találjuk ki újra.

1. Nóri: „Egy saját szám. A Vakáram előtt, ugyanazon a színpadon.” [Egyetlen sort mutat a műsorlapon.]
2. Káel: „Nyolcra gyertek, mi is ott vagyunk.” [Hangüzenetet küld, magabiztosan elrontva az időpontot.]
3. Haver: „Akkor műszak után még lezuhanyozom.” [Telefonhang; a következmény rögtön konkrét.]
4. Nóri: „Nyolckor a Vakáram kezd. A Takony sora előtte van.” [A pontos kezdési sort mutatja, nem kötelez fejben kivonásra.]
5. Káel: „Korábban gyere. Ha kabátban esel be, átveszem az ajtónál.” [Egyenként visszahív; a munkáskabát 28 kapcsolata létrejön.]
6. Káel: „Lefotóztam a rendes időt. Vállaljuk a nagytermet.” [A javított plakátot fényképezi, a végleges foglalás előtt megáll a választásnál.]

**Korlát/kilépés:** az egyedi 25-lap pontos Takony-kezdést választ a javasolt menetrendben; ez nem lesz visszamenőleg elfogadott korszak vagy ország. A döntés lezár 22/26/27-et és a hétköznapokat; 28 következik. Nóri nem mondja 20 nélkül, hogy Káel adta át a konyhások helyét. A haver 25-ös ígérete 28-ban tényleges kabátkezelést kíván.

### Q26 · Apró betűs színpad

**Belépés/hely:** Kettes Kassza előtéri színpada és tőle elkülönülő ruhatár. **Bemutatás:** Feri 07/15 és Pali 15 ismertek; a várakozó vendég új. A 15 már sikeres, a 24 jelentkezés már kész.

1. Feri: „Te nyitod a ruhatárat. Játszani akkor mész, ha van, aki átveszi.” [A két munkapontot külön jelöli.]
2. Káel: „Beállás közben ez is meglesz. Úgyis mindenki egyszerre ér ide.” [Színpadra lép, rosszul becsüli a két feladatot.]
3. Pali: „Tíz perce vár.” [Tíz ujjat mutat, a csengőt csak a zene elálltakor halljuk.]
4. Vendég: „A kabátomat kértem. Nem azt, hogy vége legyen a számnak.” [Cédulát tart, szatyrait felveszi.]
5. Káel: „Kiviszem a szatyrot is. A csengőt innen tényleg nem hallani.” [A kabátot kiadja, az ajtóig segít.]
6. Káel: „Leírjuk: én nyitok, aztán személyesen átadom, ha játszani megyek.” [Ferivel elolvassa a lapot, utána vállalja az előteret.]

**Korlát/kilépés:** nincs párhuzamos ruhatár/színpad siker mágikus csengőhallással. A foglalás 22/25/27-et és a hétköznapokat zárja. A két későbbi műszak még nem tartozás itt: azt 29 E2 megoldásában vállalja Tárnoknak/Kecskének.

### Q27 · Plusz egy néző

**Belépés/hely:** Bori kérése → megálló → Zita vendéglistája → nagytermi közönség. **Bemutatás:** Zita 20 nélkül lehet új; a szomszéd lakáshelyét Káel ismeri, személyes nevét csak most kérdezi. A név konkrét írásmódja az egyedi 27-lap javasolt castingadata, nem új kánon.

1. Bori: „A földszinti szomszéd jön műszakból. A másik helyet vele használd.” [Két vendégjogot, nem Takony-műsoridőt ad.]
2. Káel: „Földszint kettőre írjuk. Azt mindenki tudja.” [A listára mutat, de Zita még nem ír.]
3. Zita: „Ha egyedül jön ide, mit kérdezzek tőle? Hány csengő van alattad?” [Leteszi a tollat, teljes választ vár.]
4. Szomszéd: „Most már egymás nevét is tudhatnánk. Egy házban lakunk.” [A megállónál rendesen bemutatkozik; Káel is megteszi.]
5. Káel: „Együtt jöttünk. A saját nevünkre kérjük a két karszalagot.” [Mindketten bemondják a listához a nevüket, a szomszéd önállóan is azonosítható.]
6. Szomszéd: „Csak tedd el, a köpenyemből kiesik, ha ugrálok.” [Telefonját megőrzésre adja, Káel leengedi a videózásra emelt kezét és mellé áll.]

**Korlát/kilépés:** közvetlen E4; lezár 22/25/26 és a hétköznapok. A két vendéghely nem jelent fellépést. A telefon nem felvételi küldetést nyit; a nő nem jutalomkapcsolat. 02 ÉS03 ÉS21 nélkül a 27 ajánlata nem teljesíthető.

### Q28 · Nyolcvan másodperc

**Belépés/hely:** nagytermi pakolóhely, színpad, nézőtér. **Bemutatás:** Tárnok 23 és Nóri 25 biztos; a haver 25-ben visszahívva. A vendégstáb új szereplő, a buszt nem Káel vezeti. A késés külső baj, a tokokkal Káel ront tovább rajta.

1. Tárnok: „Késnek. A beállásból fogy az idő. Ezek a tokok kinek az útjában vannak?” [A ládasorrendre mutat.]
2. Káel: „Előre raktam a mieinket, hogy gyors legyen. Most hátulról gyorsítok.” [Megkezdi a fal mellé hordást.]
3. Haver: „Ez a kabát. A végét még elérem?” [Munkáskabátot nyújt át; Káel 25 ígéretét teljesíti.]
4. Tárnok: „Egy szám még belefér. Vagy átadjátok az időt a beállásukra. Most ezt kell eldönteni.” [A helyreállított útvonal és a maradó műsoridő után kérdez.]
5. Káel, E1: „A saját számot végigjátsszuk. Nyolcvan másodpercig nem pakolok.” [Takony eljátssza; Nóri utána a plakátot adja át.]
6. Káel, E4: „Adjátok oda a beállásra. A kabát gazdájával ma mi is nézzük.” [Átengedi az időt, a haver mellé megy a Vakáramra.]

**Korlát/kilépés:** 5/6 kizáró eredmény, nem két egymás utáni jóváírás. A 28 E4 nem ugyanaz a vendéghely, mint 27 vagy 29; közös befejezésnév, külön történet. A 34-es forrásnál nincs kitalált stúdióemlék, és a partiak nem kerülnek automatikusan a közönségbe. E1 valódi előzenekari saját szám, nem Vakáram-tagság, nem bizonyít kiváló zenélést.

### Q29 · A ruhatár előtt

**Belépés/hely:** ruhatári ajtó/pult, előtéri kis színpad; E4-nél nagyterem. **Bemutatás:** Nixara 03/24 biztos. A tiszta 03→07→15→16→24→26 úton **Tárnok és Kecske is először lehet képernyőn**. A 29-nél nyolc mintasor kell a két rövid bemutatás és mindkét eredmény lefedésére.

1. Nixara: „A nyilat az ajtóra raktad. Ha kinyitják, a koncert a fogasokra mutat.” [Kinyitja, megmutatja, majd leveszi a nyilat.]
2. Káel: „Akkor legalább minden kabát eljött.” [A pultra tett kabátok gazdáihoz fordul, nem elsétál a poén után.]
3. Vendég: „Nekem ehhez nincs cédulám.” [A saját kabátját azonosítja, nem másét veszi el.]
4. Káel: „Aki most tette le, jöjjön vissza. Mindegyik kap számot.” [Egyenként párosít, a nyíl közben a falra kerül.]
5. Tárnok, ha új: „Tárnok, a Betegszar dobosa. A pultot átveszem, de jövő szombaton pakolsz velem.” /ha ismert: „Jövő szombati pakolásért átveszem.” [Csak E2 elfogadásakor valódi átadás.]
6. Kecske, ha új: „Kecske vagyok. A másik szombaton nálam leltározol, én is beállok.” /ha ismert: „Az utána jövő szombat az én leltárom.” [Mai szerepe segítő; nem kell a két bandaposztot ide beszuszakolni.]
7. Káel, E2: „Két szombat, két ember. Ingyen volt, csak tartozom.” [Név szerint átadja a pultot; Takony az előtérben játszik, Nixara fotóz.]
8. Káel, E4: „Én adom ki az utolsó cédulát is. A színpad ma kifut alólam.” [Végigviszi a pultot; Nixara vendéghelyével jut a Vakáramra.]

**Korlát/kilépés:** 5–7 csak E2-csomag, 8 csak E4-csomag; a barátokkal beszélgetést még vissza lehet utasítani a tényleges pultátadás előtt. Nincs 02/04/09/10 emlék ezek teljesítése nélkül. E2-ben két konkrét későbbi szívesség, nem pénz vagy már elvégzett munka; E4-nél nem kapja meg a színpadi eredményt is. A 15 bukásával 29 eleve nem érhető el.

### Q30 · Az udvar hangja

**Belépés/hely:** völgyi faluház udvara, esőben tető alá húzódó közönség. **Bemutatás:** Kádé 22 és a segítő 18 biztos; Kecske 04 nélkül új képernyős fellépő lehet. A nyitás a Kuruban énekesként mutatja, nem basszusgitárral.

1. Kecske, ha új: „Kecske vagyok, ma a Kuruban énekelek. Káel, gyere le egy percre.” /ha ismert: „Káel, gyere le az asszony mellé. Onnan hallgasd.” [A következő számot megállítja.]
2. Segítő: „A gitárt hallom. Te a szádba mondod az éneket?” [Nem érti a hangfal mögött; nem zenei ízlésítélet.]
3. Káel: „Előre játszunk, csak mindenki hátrajött.” [Lemegy mellé, a valódi hallgatási ponton marad.]
4. Kecske: „Fordítsuk feléjük. Te onnan jelezz.” [Két segítő mozgatja; Káel nem rögtönzött hangmérnök.]
5. Segítő: „Na, most ezt is hallom!” [A refrént szóról szóra visszaüvölti; felirat ugyanazt a hallható sort jelzi.]
6. Káel: „Akkor most mi jövünk. Ugyanide, nehogy megint a hátunknak tapsoljanak.” [Kuru szettje után a Takony; a végén valódi helyi ráadáskérés.]

**Korlát/kilépés:** E3, ugyanaz a völgyi szombat; SlopCityben közben lement a Vakáram. A ráadáskérés valós helyi reakció, nem országos siker vagy titkos zsenialitás. A refrén konkrét szövegét az eredeti Kuru névhez ne találjuk ki jogtisztázott létező dalszövegként: helykitöltő nélküli végleges prototípusszöveg külön, javasolt fiktív sor legyen a 30-lapon.

### Q31 · A láda szaga

**Belépés/hely:** parti halasudvar → közösségi ház. **Bemutatás:** Bori üzenete automatikus 02/03 után, Pista új. Marika az érkezéskor bemutatható, de 32/33 sorrendjét ez nem rögzíti. A sofőr Pista, Káel rakodó/kísérő.

1. Pista: „Gyüjjé ki, oszt fogd mög a másik végit. A láda nem mászik föl magátúl.” [A tényleges emelési pontot mutatja.]
2. Káel: „Puha, ingyen van, és még illata is van.” [A halas rongyot a kölcsöntokba tenné; az egyszeri baj látszik.]
3. Pista: „Én mondtam, hogy halas. Te mondtad, hogy puha.” [A hideg cseppre néz, tenyerével megállítja a további pakolást.]
4. Káel: „Legalább a tok eredete bizonyítható.” [Kiveszi az ép, száraz felszerelést; külön rakja a koszos rongyot.]
5. Pista: „A tisztát ide. A tokot töröld mög. Az udvarrúl is szödd föl.” [Tiszta pokrócot ad, de a munkát nem végzi el helyette.]
6. Pista: „Na. A háznál Marika vár. Ott konyha is van, mög láda is. Hazafelé beviszlek.” [A rendes szállítmányt vezeti, a 31-ben ledolgozott fuvarígéretét tartja.]

**Korlát/kilépés:** 32 és 33 együtt nyílik, egyik nem lesz kötelező első. 02 nélkül nincs lábdobos emlék, 03 nélkül nincs fotós emlék; a Bori-kapcsolat elég. A halas tok javítható konkrét baj; nincs szükség új felszerelésvásárlásra vagy Káel vezetésére.

### Q32 · A kocsonya nem leves

**Belépés/hely:** parti közösségi konyha, radiátor, étkező és mosogató. **Bemutatás:** Marika 31-ben már látható lehet, máskülönben „Marika vagyok, itt én osztom a tányért” rövid nyitás. Lali 33 nem előfeltétel. Az összes helyi ugyanazt a kitalált parti beszédet használja; Marika adagokban gondolkodik.

1. Marika: „Négy tányér, négy ember. A kocsonyát a hűvösre tedd.” [Négy helyet mutat, nem absztrakt pontszámot.]
2. Káel: „Amit én ingyen kapok, az ne legyen már hideg.” [A radiátorra tett adagokkal bekövetkezik a történeti hibája.]
3. Marika: „Te a rezgőset főzted mög? Az mán eccer mög vót!” [Az elfolyt adagot nézi; nem nevet, mert négy ember ételére vár.]
4. Káel: „Akkor ez most duplán házi.” [Mosoly közben már leveszi a tányérokat és kendőért nyúl.]
5. Marika: „Ezt hagyd rám. Az épet vidd ki, oszt mosogass. A szád attúl még szabad.” [Félreteszi a sérült adagot; Káelnek konkrét munkát ad.]
6. Marika: „Na, a tiéd most gyün. A többinek mán kivitted.” [A végén adja oda Káel saját tányérját.]

**Korlát/kilépés:** a megolvadt négy adag nem válik azonnal újra kiosztott étellé vagy el nem történt kárrá. A félretett adagot Marika intézi, Káel az ép adagokat viszi és végigmosogat. 33 nélkül nem mondja, hogy kész a hangosítás; 34 csak mindkettő után. Nincs új ételvásárlásos kerülőút.

### Q33 · Mög ne tekerd

**Belépés/hely:** parti udvari próbahely, konyhaablak. **Bemutatás:** Pista 31 ismert, Lali új lehet; Marikát 32 nélkül az ablakból röviden azonosítjuk, nem emlegetjük a kocsonyát megtörténtként.

1. Lali: „Fölfelé köll a gomb. Arra gyün ki a hang.” [Mutatóujja a gomb fölött; saját hibás elméletét mondja.]
2. Pista: „Mög ne tekerd, mer elég lesz az!” [Tenyérrel leállítana; Káel a hátsó kiabálásra mégis hangosít.]
3. Káel: „Na, most már onnan is visszaszóltak.” [A konyhai merőkanál csörrenésére büszkén néz, aztán engedi a leállítást.]
4. Pista: „Most csönd. A mikrofont ide visszük. A drótot a járásbúl szödd ki.” [Megmutatott, végrehajtható lépéseket ad; Káel cipel és rendez.]
5. Marika: „A szót mondjad! A füttyöt idáig is érteni!” [A párkányra üt, nem végtelenül kiabál a zaj fölött.]
6. Lali: „Most jó. Nem fáradt el a hosszú drótba.” [Pista jelére próbál; Káel a hátsó hallgatási pontról int.]

**Korlát/kilépés:** rövid, tompított visszacsatolás; nem tényleges fájdalmas hangerőre épül a cél. A végén közösen működő beállítás van, Lali tanult egy konkrét utasítást, Káel nem hangmérnök. 32 nélkül nincs „evés után felvesszük most rögtön”: előbb a még nyitott helyi munka, utána 34.

### Q34 · A kamera mögött

**Belépés/hely:** parti udvar ugyanazon asztallal és telefonnal; hétköznapi próba. **Bemutatás:** Marika/Pista/Lali 32/33 biztos; Nóri 06/20 nem biztos. A telefonos kapcsolat Marika saját ismert kölcsönkapcsolata, nem Káel kitalált korábbi együttműködése.

1. Marika: „Egy számot nyomjatok. Nórinak is mögmutatom, aztán pakolunk.” [Telefont az asztalra állít; egyértelmű hétköznapi időhelyzet.]
2. Marika: „Lali, a seggöd mögött van a kamera!” [A visszanézésnél a nadrágos eltakarást mutatja; nincs meztelenség.]
3. Lali: „Akkó jó, mer én nem mozogtam.” [A maga változatában stabil kamerának tartja a fenekét.]
4. Káel: „Élőben is nagyjából ezt a visszajelzést kapjuk.” [Utána minden zenekartársat belemutat a képbe, Lalit a kijelzőhöz hívja.]
5. Marika, Nórinak: „Én a zenéjit nem értem. Azt láttam, hogy a szarját fölmosta, oszt nem szökött mög.” [A második, teljes szám elejét és végét együtt ellenőrzik, csak utána telefonál.]
6. Pista: „A pakolás is mögvót. Viszem vissza, ahogy mondtam.” [Vállalt városi fuvar; a videót Nóri továbbítja Tárnoknak.]

**Korlát/kilépés:** hanganyag+Marika/Pista munkatanúság; nem szombati koncert, foglalás vagy közvetlen E1. A 20 nincs visszamenőleg kész; a 19-ben választott út története megmarad. 24 teljesítése vagy végleges 22/25/26/27 után nincs új 23. Ha a 34 után a 23 már közvetlen kizárás miatt zárt, Nóri fogadóreakciója a lezárt állapotot mondja ki, nem ígér új meghallgatási jogot. A parti felvétel attól érvényes, hogy az egész szám és a játszó banda azonosítható, nem attól, hogy jó lett.

## 6. A visszatérő humor és a parti beszéd gyártási szabályai

### Káel poénja mozogjon, ne ugyanaz a sor térjen vissza

| Poéncsalád | Első alak / változatok | Váltás és leállítás |
| --- | --- | --- |
| Az ingyen árát nem számolja | 08: kocsibélés; 11: szódahordás; 15: ingyen zsinór; 29: két későbbi szombat | Mindig más valódi ár: tárgykötés, idő, kulcskeresés, jövőbeli munka. Az „ingyen volt” szó szerinti fő visszatérése 29 E2-re maradjon. |
| A hiba szerinte plusz szolgáltatás | 02: belső pakolás; 09: már kész ráadás; 16: olvasható homlok; 31: bizonyítható tok-eredet | A tárgy változik, a hibás logika felismerhető. Utána rögtön konkrét munka. Ugyanazon javítási próbánál ne ismételje újra a teljes poént. |
| A név helyettesíti az embert | 04: két bandaposzt összecsúszik; 17: felvételen hallott ember=zenekar; 19: név=vállalás; 27: lakás=személy | A tétek fokozódnak: címke, engedély, program, vendégjog. 27 után a szomszédot már ne hívja tovább lakásszámon. Ez helyi rutin, nem teljes morális átformálódás. |
| A vég nem ott van, ahol gondolja | 09: egy perc; 10: taps; 17: ajtó utáni szám; 28: nyolcvan másodperc | 09 és 10 ugyanabban a történetben nem történt meg, ezért nincs mindkettőt számon kérő visszautalás. A 28 a választott forrásból idézhet, vagy semlegesen mondja: „A saját szám végéig.” |
| Kép és tárgy mást mutat | 03: a feketébe öltözött zenekar helyett piros pontok; 16: olvasható homlok; 24: takart feltétel; 29: ajtóval mozgó nyíl; 34: Lali nadrágja | A következmény mindig más feladat. 34-ben ne ismételjük a 03 két piros pontját akkor, ha 03 nincs meg. A 34 nadrágkép egyszeri, utána használható képkivágás. |

Az NPC nem köteles minden sorra frappáns választ adni. Az Ilus-féle csend, Tárnok becsukott szeme, Pali tíz ujja vagy a fellépő kivárása teljes reakció. Káel önbizalma és a külső tény között maradjon rés; a narrátor nem ad neki igazat csak azért, mert a mondat vicces.

### Parti mini-nyelvkönyv

Egyetlen **kitalált helyi regiszter**: rövid mondat, konkrét tárgy, ritkán két összetett tagmondat. Alapszavak: „mög”, „vót”, „gyüjjé”, „eccer”, „oszt”, „köll”, „mer”, „magátúl”. Nem kell minden magánhangzót torzítani; ugyanazon szó azonos alakban térjen vissza. Valós tájegység nevét, származási magyarázatot vagy véletlenül váltakozó regionális szóviccet nem teszünk bele.

- **Pista** igével és iránnyal kezd: „Fogd mög”, „ide”, „másik végit”. Rakomány, forduló, pokróc, visszaút. Ha hülyeséget mond, a hasonlata a rakodásból jön. Nem tart hosszú színpadi tanmesét.
- **Marika** számol és kioszt: „Négy tányér”, „a tiéd a végin”, „mosd el”. Étellel és emberrel mér, nem decibellel. Haragja az ellátásra váró négy ember miatt van; a mosogatótál átadása a válasza.
- **Lali** kijelent egy hibás okot: „fölfelé gyün”, „elfáradt a drót”, „én nem mozogtam”. Előbb állít, utána piszkálna. Pista leállítását elfogadhatja, de a 34-ben új tárgyi helyzetet ért félre. Nem ugyanolyan bölcs népi ellenpont, mint minden más helyi.

A feladatnapló köznyelvi: „Vidd arrébb a mikrofonállványt Pista jelöléséhez.” A játékosnak nem kell tájszólásból visszafejtenie határidőt vagy műszaki lépést. A feliratban a hangalak megmaradhat; opcionális köznyelvi értelmező sor a naplóban legyen, nem minden mondat mellett dupla feliratként. A tájszólás erőssége szinkronpróbán csökkenthető érthetőségért, az egyszerű és szó szerinti gondolkodást akkor is tartjuk.

## 7. Dialógus-, choice-, VO- és feliratazonosítók

A [közös szabályok](KOZOS_SZABALYOK.md) helyi névterét használjuk; a [manifest](FEJLESZTESI_ADATOK.json) az eredménykimenetek gazdája, a [szerzői brief](SZERZOI_BRIEF.md) az egyedi lapok szerkezete. Itt nincs második küldetésgráf.

| Elem | Alak és példa | Kezelés |
| --- | --- | --- |
| Jelenetfázis | `Q23.P03` | A questlap fázistáblájára mutat; nem új név a `23` küldetés helyett. |
| Kimondott/feliratozott sor | `Q23.D012` | Egyszer kiosztott száma marad; beszúrás új számot kap. Két beszélő két sor. A 23 mintájának utolsó válaszváltása tehát két D-ID. |
| Választás | `Q23.C02` | Stabil jelentés; külön `label_hu` a tényleges játékosi mondat. Például „Vidd utánad a felvételt, én hozom a székeket.” Nem `select_coastal_recovery`. |
| Ismeretségi/forrásvariáns | `variant = coast34_first` / `coast34_known` / `live09_nori20` / `archive17_nori20` | Ugyanazon sor helyettesítő változata; nem fut mind egyszerre. Minden változat saját feltételt és VO-assetet kap. A feltétel nem ad új küldetésjogot. |
| Tartalmi változat | `content_variant = full` vagy `mild` | Azonos játékbeli cselekvés, külön elmondott és feliratozott szöveg; nem csak kisípolás felirateltérés mellett. |
| Feliratkulcs | `sub.hu.Q23.D012.coast34_first.full` | A beszéddel azonos tartalom, beszélő/forrás külön mezőben. Név nélküli szereplőnél „Fellépő”, „Szomszéd” stb. |
| VO-fájl javasolt neve | `VO_hu_Q23_D012_char_tarnok_coast34_first_full.wav` | Megrendelési név, nem meglévő hangfájl. A kanonikus karakter-ID-t megőrzi. |
| Helyzeti bark | `Q15.B003` | Teljes sorrekord feltétellel, prioritással, ismétlési és leállítási szabállyal. Nem dialógusválasztás és nem teljesítési jel. |
| Nem beszélt hang felirata | `Q33.SFX01` | Például `[visszacsatol a mikrofon]`; az információ szöveges megfelelője, nem kód vagy kizárólag hangból megfejtendő cél. |

Minden végleges sor rekordjához kell: ID; beszélő stabil ID; hallgató/címzett; fázis; feltétel; tiltófeltétel; szó szerint kimondott szöveg; beszéd/felirat változat; érzelmi szándék; gesztus; térbeli hely; kezdet/vég megszakíthatósága; egyszeriség; következő csomópont vagy kilépési igény. A fontos infó ne csak gesztusban szerepeljen. A nyers animációs instrukció, „kamera most közelít”, illetve a flag neve nem a kimondott/feliratozott mondat része.

**Kilépési szerződés:** a dialógus `request_accept(id)`, `request_phase(id,phase)`, `request_suspend(id)` vagy `request_complete(id,choice)` logikai kérést ad a questvezérlőnek. Ezek itt fogalmi interfésznevek, nem új nyilvános eseménytípusok. A quest ellenőrzi az előfeltételt, a bajt/javítást és a commitot; csak ő bocsátja ki az `evt.quest.<id>.accepted`, `.phase_changed`, `.trouble_started`, `.recovery_completed`, `.completed` eseményt, illetve 11/15-nél `.failed`-et. A mondat elhangzása vagy VO vége nem teljesítés. A facts-kimenetek a manifesttel egyeznek; a dialógus közvetlenül nem ír `endingselected`-et sem. A 27/28/29/30 választott kimenete után a quest ad `evt.story.ending_selected`-et.

Visszautasításnál legyen konkrét visszaút: „Most nem vállalom” → elérhető ajánlat marad; „Most máshová megyek” → a folyó javítás szünetel; „Még befejezek más munkát” → nincs foglalási commit. Visszatéréskor az NPC egyetlen fázishű mondattal indít: Pali például „A kulcsot keresed még, ott vannak az állványok”; nem ismétli meg a zsinór elszakadását. A 11/15 időkezelése a közös szerződés szerint működik: a felirat olvasása és a válasz átgondolása nem fogyaszt percet.

Mentéskor a `quest.<id>.local.dialogue` alá javasolt menteni a lejátszott bemutatkozásokat, a kiválasztott 23-forrást és a lezárt egyszeri poénokat. A még le nem zárt, kritikus átadási mondat biztonságos csomóponttól folytatható; a már commitolt jutalom vagy befejezés nem játszható újra más eredménnyel ugyanazon történetben. A beszélgetésnapló visszaolvasása nem küld eseményt.

## 8. Barkok, ismétlés és előadás

**Javasolt prioritás:** maradandó döntés/tét → aktuális cél és hozzáférhetőségi jelzés → jelenetesemény → helyi segítő bark → hangulat. Két történeti sor ne fedje egymást. A 33 füttyének jelzése lehalkítja a zenét, de nem teszi érthetetlenné Pista következő utasítását.

Javasolt alap gyakoriság: egy hangulatbark után ugyanattól az NPC-től legalább 45 másodperc csend; ugyanaz a mondat látogatásonként legfeljebb egyszer, küldetésfázisonként legfeljebb kétszer; legalább három különböző bark között ne legyen azonos poén. Ezek hangolási javaslatok, nem valós idejű küldetéshatáridők. A játékos által kért „Mi a dolgom?” ismétlés bármikor olvasható naplóválasz, nem véletlen környezeti bark.

| Fázis / példa | Lejátszási feltétel és legnagyobb ismétlés | Azonnali leállítás |
| --- | --- | --- |
| 02 anyakeresés · Tárnok: „A kabátra. Ne vissza a dobba.” | Javítás aktív, játékos újra rossz lerakópontra közelít; egyszeri segítő jelzés. | Az anyák begyűjtve; a dobot már átadták; dialógus indul. |
| 08 bogozás · Ilus csendes szusszanása | Első hosszabb tétlen pillanatban egyszer; ne legyen folyamatos türelmetlen nyögés. | Káel pokrócot emel, Ilus elindul, fázisváltás. |
| 11/15 határidő · tárgyszerű emlékeztető | Csak új döntési helyzet előtt; nincs minden percben fenyegető kiabálás. | Választás/felirat olvasása, siker, végleges bukás. Bukás után a fenyegető bark nem szól tovább. |
| 14 konyha · Második dolgozó: „Az enyémet is nézd meg.” | Saját jegye még hibás helyen, egyszer. | Saját boríték megvan; 20 átadásra váltottunk; a szereplő nincs helyben. |
| 22 ajtópróba · Segítő: „Ezt is ki kell nyitni.” | A még nem próbált ajtó mellett; egyszer/ajtó, konkrét jelöléssel. | Minden ajtó próbálva, foglalás rögzítve, elhagyott udvar. |
| 29 ruhatár · Vendég: „Ehhez még nincs szám.” | A saját kabát cédula nélkül; egyszer/kabáttulajdonos. | Cédula átadva, pult átadva, E2/E4 kiválasztva. |
| 32 mosogatás · Marika: „Azt a tálat is, fiam.” | Még hátralévő tálhoz kötve; egy segítő ismétlés, játékos által kért célfelidézés külön. | Mosogatás kész; saját tányért megkapta; 33/34-en vagyunk. |
| 33 próba · Lali: „Most hozzányúljak?” | Gombhoz visszatérő játékosnál egyszer, a hang már leállítva. | Kábelút kész és próba elfogadva; emberek visszaengedve; 34 indul. |
| 34 kamera · a nadrágos poén | Csak az első hibás felvétel visszanézésekor egyszer. | Képkivágás javítva; második felvétel, meghallgatás vagy ajánlás. A jó videóra nem mondja újra senki. |

Távolodáskor a bark ne teleportáljon a játékos fülébe. A naplóban a szükséges cél továbbra is olvasható. Eltűnt, más feladathoz foglalt vagy nem jelen levő NPC nem beszél szellemhangként, hacsak a forrás nincs kifejezetten telefonként/felvételként jelölve. Befejezés után csak a kiválasztott E-változatnak megfelelő lezáró bark marad, másik finálé utólagos dicsérete nem.

**Előadási minimum:** tárgyra mutatás; kézben tartás/átadás; rövid bólintás/fejrázás; Tárnok szemlehunyása; Nixara telefonos keretezése; Pali tíz ujja; Marika táladása; Lali gomb fölötti ujja; Káel cipelése/törlése. Ugyanez a cselekvéskészlet tömegre is használható. Ezek gyártási igények; a brief nem igazol kész mocap-, VO- vagy animációs assetet. Statikus póz + egyértelmű felirat esetén is érthetőnek kell maradnia a minimális jelenetnek.

## 9. Hozzáférhető tartalmi alternatívák a tét megtartásával

A közös szerződés tartalomflag-jeit használjuk: `strong_language`, `gross_food`, `vomit_reference`, `animal_disruption`, `ideological_extremism_depicted`, `racist_exclusion_depicted`, `loud_music`, `feedback_sound`, `smoking_depicted`. „Gore” itt többnyire Tárnok ízlésére és ételes/testi undorra utal; **nincs kötelező véres erőszak vagy új erőszakjelenet**. Külön gore-játékrendszert ez a dokumentum nem kér. Csak ténylegesen megjelenő tartalom kapjon jelzést.

| Opcionális beállítás | Javasolt hang/kép/szöveg csere | Ami történetileg megmarad |
| --- | --- | --- |
| Enyhébb beszéd | Káel CD-sorának külön `mild` változata: „CD amúgy is elavult, ki vesz még ilyet, ha egy kattintás a telefonomon?” A teljes, felhasználói fordulat `full` változatban megmarad.20: „Mit sorsolsz? Rajta van a nevem.”34: „A kosztját fölmosta, oszt nem szökött mög.” | A CD-vélemény hibás gőgje; a konyhás jogos felháborodása; Marika konkrét munkatanúsága. Nem általános jóember-bizonyítvány. A zenekarnevek azonosítók, nem automatikusan átnevezett káromkodások. |
| Kevesebb undorközeli kép/hang | 05 kutyás közeli helyett Éva reakciója és `[a kutya összekoszolja az irodát]`; 12 száradt étel részletének rövidítése; 31 csepegés közeli nélkül rongy/tok-állapot; 32 fél fül közeli nélkül megolvadt adagok és kifolyt lé. | Ugyanaz a foltos irat, sérült szőnyeg, büdös tok és négy késő étel. Ugyanazt kell kitakarítani vagy menteni; nincs ingyen kihagyott munka. A kutyák nem beszélnek. |
| Visszafogott hangdinamika | 33 rövid tompított hang, jelzőműszer, Pista leállító tenyere és SFX-felirat; koncertzene és beszéd külön szabályozás. | A visszacsatolás megtörtént, mikrofon/kábel újraállítás kell. A 30-ban a refrén érthetővé válását szöveges „hallható innen” visszajelzés is igazolja. |
| Nincs villanás/kevesebb kameramozgás | 03 vaku helyett álló fény; 34 keretezési segédvonal és álló visszanézés; 28–30 koncertkamera fix nézetből. | Kép hibája és javítása ugyanaz, a forrásfelvétel és tényleges fináléválasztás nem változik. A záró koncertjelenet átugorható a döntés megtartásával. |
| Könnyebb olvasás és hallásfüggetlen támpont | Név+irány+forrás a feliraton, szüneteltethető sor, napló; 17 felvételhangja „Kazetta – Kecske”; 26 csengőhöz pultjelzés; 30 ének/hallhatóság explicit állapota. | A játékos felismeri a rossz címkét, megkésett kiszolgálást és hangfalirányt halláspróba nélkül. A 11/15 óráját olvasás és válaszgondolkodás nem viszi. |
| Érthető parti utasítás | A hang lehet erős tájszólású, az objektív cél köznyelvi és tárgyhoz kötött. Igény esetén egyszerűsített napló-visszafogalmazás. | Pista, Marika és Lali külön hangja; nem válik a falu általános köznyelvűvé, és nincs dialektusértési vizsga. |
| Előzetes jelzés a kirekesztést ábrázoló jelenetről | A 13 előtt rövid tartalomjelzés; hosszan kitartott megalázó reakcióközeli helyett tárgy és következmény. A tények és felirat maradnak. | A saját holmi visszatartása, a kizárás és az elveszett fél műszak valós kár. Nem változtatjuk „véletlen dobozcserévé”, és a sértett nem köteles hálásnak lenni. |

A beállítás nem ad „könnyebb” vagy „rosszabb” történeti értékelést, nem zár be finálét. Az enyhébb sor saját feliratot és VO-t kap, így nem hallunk egy szót, miközben mást olvasunk. A kritikus választásoknál a következményhez tartozó szöveg semmilyen tartalomszűrővel nem tűnhet el.

## 10. Önellenőrzés és integrációs átadás

### Elvégzendő és e briefen elvégzett szerzői ágellenőrzés

Az alábbiak **dokumentum-alapú folytonossági ellenőrzések**, nem futtatott játéktesztek. A gráf és a manifest gépi ellenőrzését a koordinátor közös ellenőrzése egészíti ki. A dialógus-, audio- és animációs futás csak megvalósítás után vizsgálható.

| Ellenőrzött történeti helyzet | Elvárt, a briefben átvezetett eredmény |
| --- | --- |
| 01→03→31→32→33→34→23→25→28 | Tárnok nem emlékszik 02-re; Nóri nem emlékszik 20-ra. A 34 videó és Marika/Pista beszámoló elég 23 belépéséhez. E1/E4 választás megmarad. |
| Ugyanez 33→32 sorrendben | Marika 33-ban nem hivatkozik még 32 kocsonyájára; Lali 32-ben csak lehetséges háttér.34 mindkettőt ismeri. |
| 02→04→09 +03→06→14→20→23 | Élő 09-forrás, Tárnok valós 02/09 emlék, Nóri valós 20 emlék.10/17 nincs. |
| 02→04→10→17 +03→06→14→20→23 | Archivált 17-forrás és külön engedély.09-emlék, órajelre leintett felvétel nincs. |
| 03→06→13→19 +parti 34→23 |19 elveszi 20-at; a bakancs és névlevétel megtörtént, a vendégátadás nem Káelé.34 ettől független ajánlás. |
| 19→24, utána 34 | A parti munka eredménye megmaradhat, de 23 a 24 közvetlen kizárása miatt nem nyílik újra. |
| 03→07→15→16→24→26→29 | Tárnok/Kecske bemutatkozása szükséges lehet. E2-ben nincs hamis stúdiós közös múlt. E4-nél nincs két műszakos tartozás kiosztva. |
| 02→05→11→18 +12→22→30, 04 nélkül | Kecske 30 első képernyős fellépő lehet, Kuru-énekesként azonosítva. A völgyi segítő nem Marika. |
| 22 a 12 vagy a 21 tárgyi alternatívájával | A sor, gesztus és tanú a tényleges tárgyat nevezi. Nem teljesül mindkét ág automatikusan. |
| 11 és 15 végleges bukása, majd 21/27 vagy 34/23 | Az E2/E3 vesztesége megmarad; Bori vagy a parti ajánlás még használható a saját forrásfeltételeivel. Nincs vigaszként visszanyitott foglalás. |
| 22/25/26/27 véglegesítése | Az előző hétköznapi és parti ígéretek lezárulnak. Nem ajánl fel később egy bark új 34-et vagy második szombati koncertet. |
| 27, 28E4, 29E4 | Közös E4 cím, három külön tanú/partner/jogosultság. A zárómondat nem cseréli fel őket. |

### Konkrét folytonossági csapdák a Q-lapok szerzőinek

1. **Ismerős zenekar ≠ minden taggal lejátszott találkozás.** A 23/29/30 feltételes bemutatása nem hagyható el a barátságra hivatkozva.
2. **03 átadásának erőssége.** Ha Nóri/Feri csak elérhetőséget kap, az `introduced` flag nem állhat igazra; a 06/07/23 első személyes köszönése maradjon. A 03 szerzője ezt egyértelműen rögzítse.
3. **Azonosságok.** Bori=`char_roommate`; az Ilus=tálgazda összevonás csak jelzett választás; a 07 vendég, 27 szomszéd és 25/28 haver külön személy. A két konyhás két helyet kap, nem két névtelen nyertes.
4. **23 forrása nem puszta címke.** Más a szöveg 09/17/34-nél, más a munkatanú 20/34-nél. A questforrást és a valódi tanúhelyet együtt kell kiértékelni.
5. **19/20 nincs egymás után.** A kézben maradt példány, telefon, későbbi meglátogatás nem ad második személyes sikert. A 20 nem bizonyít 13-at.
6. **Kecske posztja jelenethez igazodik.**04-ben két szerepet különít el; 30-ban Kuru-énekes; 29-ben ruhatári segítő. Kádé Kuru-gitáros, Tárnok Betegszar-dobos, Nixara VR-marketinges marad.
7. **Ajánlás ≠ foglalás ≠ finálé.**34 nem 23-siker; 23 nem 25; 24 nem 26; 21 nem 27. Az ajánlat meghallgatása nem lezáró commit.
8. **Tárgyak tulajdona.** Szőnyeg/kocsi/hangfal/tok kölcsön, nem jutalomként elkölthető vagyon. Káel nem vezet; a kocsi 08/21-ben kézikocsi. A 31 visszafuvar Pista dolga.
9. **A 13 kára a névlevétel után is kár.** Ne tegyen hozzá egy zárómondat elfeledett bérkifizetést, kényszerű hálát vagy politikai zenekari besorolást.
10. **A 32 kár és a 34 videó javítása tényleges munka.** Nem elég a bemondott poén. A kocsonya nem áll vissza a sor végére varázsütésre; a második videót elejétől végéig ellenőrzik.

**Átadási igény a többi modulnak:** a questlap rendelje a hat/nyolc mintasort konkrét D-ID-khez és állapotfeltételekhez, írja meg a teljes választásokat és a visszatérést; a helyszínmodul biztosítson olvasható tanúhelyet és járóutat; az audio/animációs lista ezeket megrendelésként vegye föl. Közös új eszköz javaslata a mentett, két személyre és konkrét beatre lekérdezhető találkozás-/tanúság-metaadat, amely nem hoz új főszálas előfeltételt.

**Nyitott alkotói adatok:** az Ilus/tálgazda összevonás; a 27 szomszéd teljes neve; a 25 pontos Takony-kezdés; a 30 fiktív refrénsor; a Takony színpadi létszáma és Káel hangszersemleges blokkolásának végleges formája; a parti tájszólás szinkronpróbán érthető erőssége. A munkafeltételezés a meglévő szerepleírás, pontos szerepnév és köznyelvi feladatcél; ezek egyike sem állítható már elfogadott ténynek.

**Szó szerint őrzött forrásfordulatok:** Káel CD-véleménye a KAEL.md/CANON F028 szerint; 01 „Hát mi pont ráérünk…”; 09 „Ennyit kértél”, „Akkor már ráadásunk is van…”; 12 „A művházas buli…”; 13 fél műszakos kérdés; 17 kabátos felvételmondat és „Mondtam, hogy te nyitod”; 18 „Szombaton ingyen Takony!”; 20 „És az első szerencsés…” és a konyhás visszaszólása; 23 Tárnok közös végre tett mondata; 27 telefonmegőrző kérés; 31 Pista indító és halas visszaszólása; 32 kocsonyás váltás; 33 „Mög ne tekerd…” és Káel büszke mondata; 34 Lali/Marika/Káel kamera-váltása és Marika munkatanúsága. A többi itt írt mondat új ügynöki javaslat; az eredeti szó szerinti sorok enyhébb változatai külön, opcionális tartalmi alternatívák.

**Elvégzett statikus dokumentumellenőrzés, 2026-11-26:** 34/34 egyedi Q-fejléc, az eredeti JSON-nal egyező cím; 34/34 tudásmátrix-sor; minden küldetésnél belépés, 4–8 számozott mintapont és tiltott/kilépési feltétel; 17/17 működő helyi Markdown-hivatkozás. A CANON.json, KULDETESEK.json és FEJLESZTESI_ADATOK.json sikeresen olvasható; a manifest 34 rekordja 25 városi, 5 völgyi és 4 parti jelenet. Ez a modul kizárólag ezt a karakterbriefet módosította. A teljes párbeszédágak, VO-fájlok és futó jelenetek továbbra is a következő gyártási munka, nem elkészült assetek vagy lefuttatott játéktesztek.
