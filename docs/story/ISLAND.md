# A sziget — alapelrendezés és küldetéshelyszínek

Állapot: a délkeleti öbölváros, a két vidéki útág és a falvak közötti összekötő elfogadott alapelrendezés. A nevek, megélhetési formák, konkrét helyszínek, tereprészletek és méretek továbbra is javaslatok. Ez nem teljes világterv vagy főtörténet. A stabil azonosítók a névválasztástól függetlenek.

A helyszínjegyzék a [34 küldetés](../../MainQuestLine/README.md) jelenetvázlataiból következő térigényeket gyűjti össze. A források az [01–10.](../../MainQuestLine/01-10.md), [11–20.](../../MainQuestLine/11-20.md), [21–30.](../../MainQuestLine/21-30.md) és [31–34. küldetés](../../MainQuestLine/31-34.md); az előfeltételek mérvadó listája a [KULDETESEK.json](../../MainQuestLine/KULDETESEK.json). A „szükséges” itt azt jelenti, hogy a jelenlegi történeti javaslat működéséhez kell. A parti falu saját, jobb befejezéshez is vezető ága és a helyiek erősen falusias hangja már felhasználói követelmény; a konkrét küldetések, helyszínek és nevek továbbra is munkaváltozatok. A városrészekhez rendelés és több funkció közös épületbe szervezése külön területi javaslat. Az alábbi új `loc_…` azonosítók a tervezet követését szolgálják, nem új kánonbejegyzések.

## Rögzített felhasználói tények

A világ szabadon bejárható, GTA-szerű térbeli szabadsággal, fegyverek, rablások és lövöldözős játékmenet nélkül. A játék szándékosan poénos; lakói ettől még alapvetően hétköznapi emberek. A szigeten (`island_main`) pontosan egy nagyváros van, **SlopCity** (`city_slop_city`), hozzá tartozó kertvárossal (`district_suburb`); ezenfelül pontosan két falu (`village_01`, `village_02`), egy hegyesebb vagy dombosabb térség (`upland_01`) és két külön erdő (`forest_01`, `forest_02`). A kertváros városrész, nem harmadik falu. A SlopCity írásmód rögzített; a többi hely direkt fura nevet kap, de az alábbi konkrét nevek még választásra várnak.

Káelnek nincs jogosítványa: busszal és tarhált fuvarokkal közlekedik. Zenei érdeklődése és információgyűjtése indokolja a helyszínek történeti kapcsolatait. A dokumentum nem rögzít városon belüli lakóhelyet vagy előtörténetet. Az ország, a korszak és a méret nyitott.

## Elfogadott alapelrendezés

SlopCity a délkeleti öbölnél fekszik. Egyik útága délnyugatra, a parti faluba vezet, a másik északra, a dombvidék lábánál fekvő faluba. A falvak közötti külön út elkerüli a várost. Ezt az elrendezést a felhasználó elfogadta; a korábbi parti körút és központi város változata nem aktuális.

## Névjavaslatok: három eltérő irány

1. **Egységes angolos abszurd.** Például Wrongbay vagy Oopswood, SlopCity nyelvéhez igazítva. Egységes világot adna, de magyar párbeszédben távolibb, az eltérő helyek hasonló szóviccnek hangozhatnak.
2. **Elrontott hivatali földrajz.** Például Alsóideiglenes vagy Kijelölt Erdő: mintha hibás térképeket tettek volna hivatalossá. Száraz humor, jó táblafeliratok; viszont az egész sziget egyetlen bürokratikus poént ismételhet.
3. **Vegyes, tárgyilagosan használt képtelenség — ajánlott.** Magyarul jól mondható, eltérő szerkezetű nevek SlopCity mellett. Tárgy, hangutánzás és elcsúszott helynév egyaránt belefér. A lakók természetes helynévként mondanák őket, külön magyarázkodás nélkül.

Az alábbi **teljes ajánlott névsor javaslat**, nem elfogadott kánon. A további szakaszok ezeket kizárólag munkanévként használják.

| Stabil azonosító | Javasolt név | Indok, hangulat |
| --- | --- | --- |
| `island_main` | **Lötty-sziget** | Kissé méltatlan, jól mondható; illik a SlopCity hangulatához. |
| `city_slop_city` | **SlopCity — rögzített** | A felhasználó által megadott városnév és írásmód; nem új névjavaslat. |
| `village_01` | **Zoknifok** | Parti helynévritmus, oda nem illő tárggyal. Rövid, jól bemondható. |
| `village_02` | **Alsósehol** | Közönséges falunévnek indul, majd elfogy alóla a földrajz. Nem feltételez további települést. |
| `upland_01` | **Púposhát** | Majdnem hihető dombvidéknév, enyhén sértődött hangzással. Visszafogottabb ellenpont. |
| `forest_01` | **Papucsos** | Otthonos, kissé nevetséges név a városközeli erdőnek. |
| `forest_02` | **Nyekk-erdő** | Száraz hangutánzás, jól megkülönböztethető a Papucsostól. |

Beszédpróba: „Zoknifokra megy ez?”, „Alsósehol, községháza következik”, „A Papucsosnál kiteszlek.” A buszsofőrnek nem kell rájátszania a névre. Ezek használati példák, nem végleges megállónevek. A városrészek egyelőre leíró megnevezést kapnak.

## Földrajz és lépték

A további részletek javaslatok az elfogadott alapelrendezésen belül. SlopCity öbölpartja lapos lenne. Nyugati peremén kezdődne a kertváros, majd a Papucsos; délnyugatra, ugyanazon parti út mentén feküdne Zoknifok. Alsósehol északon, egy tágabb völgyben helyezkedne el. Tőle nyugatra emelkedne Púposhát, északkeletre húzódna a Nyekk-erdő. A két erdő között legelők, kisebb művelt földek és nyitott lejtők biztosítanának valódi különállást. Ezek tájelemek, nem további települések vagy önálló nagy régiók. Az itt szereplő új nevek munkanevek.

A part menti és a völgyi főút a városból indulna. A falvak közötti mellékút a dombvidék déli nyergén haladna át; ez teremtene a várost elkerülő kapcsolatot. A tenger természetes határ és mindennapi látvány. Ebből nem következik hajóvezetés, tengeri küldetés vagy bejárható másik sziget.

Tervezési feltevésként a szereplők egy néhány tíz kilométeres kiterjedésű szigetként beszélhetnének otthonukról. A város és a parti falu közötti buszút képzelt, hétköznapi ideje 25–35 perc, az északi falué 40–55 perc lehetne. Ezek hangulati viszonyítások, nem menetrendek vagy tényleges sebességmérések. A későbbi játszható térkép tömörítheti a távolságokat: néhány felismerhető útszakasz, megálló és tájváltás is közvetítheti ezt a földrajzot. Nem indokolt ezekből Unity-métereket vagy hatalmas terepet levezetni.

## SlopCity és belső körzetei — részletjavaslat

**Öböl menti központ (`district_center`).** Üzletek, ügyintézés, piac és buszcsatlakozások sűrűsödnének ide. Eladók, tanulók, takarítók és nyugdíjasok járnának itt, eltérő napi ritmussal. Egy lemezbolt és kisebb klub kapcsolódhatna a zenéhez. Történeti szerepe az információk találkozása: plakát, félbehallott beszélgetés, ismerős felbukkanása. A járókelők többsége a saját dolgára figyelne.

**Műhelynegyed (`district_workshops`).** Raktárak, javítóműhelyek és kisebb üzemek adnának munkahelyeket. Szerelők, csomagolók és irodai dolgozók mellett zenélő emberek bérelhetnének próbatermet, amely nem automatikusan koncerthelyszín. Egy fuvar szervezése vagy a megfelelő kapu megtalálása elég történeti helyzetet adhat; nem kell veszélyesnek lennie a környéknek.

**Sűrű lakónegyed (`district_housing`).** Bérházak, iskola, élelmiszerbolt, udvarok és buszmegállók adnák a város hétköznapi hátterét. Itt a zajnak szomszédai és következményei vannak: valaki másnap korán dolgozik, más éppen örül egy délutáni próbának. A zene jelen lehet lakásokból kiszűrődve, de a körzet elsődlegesen otthon. Nem jelöl ki lakást Káelnek vagy a Takony tagjainak.

**Kertváros (`district_suburb`).** Kertes házak, kisebb társasházak és helyi szolgáltatások alkotnák SlopCity nyugati szélét. A lakók jelentős része bejárna dolgozni, mások otthon dolgoznának vagy gyereket nevelnének. Egy garázsban tartott próba elképzelhető, de ugyanilyen fontos a vendégség, a szívesség és a fuvarhoz való alkalmazkodás. A kertváros a városi sűrűség és az első erdő közötti átmenet, nem külön falu.

## SlopCity szükséges küldetéshelyszínei — munkaváltozat

A városi helyszínek visszatérő, hétköznap is használt terek lennének. Nem kell mindegyik megbízónak külön klub: Kecske a bolt és a stúdió, Tárnok a zenekari bázis, Nixara a fotóhely és a nyomda között mozoghat. A konkrét városrészi elhelyezések az alábbi javaslat részei; Káel lakásának pontos címe és körzete nincs rögzítve.

| Helyszín és tervezeti azonosító | Mi kell hozzá a jelenetek alapján? | Küldetéskapcsolat és javasolt elhelyezés |
| --- | --- | --- |
| **Káel és Bori lakóháza** · `loc_city_home` | Közös lakás konyhával, a tál gazdájának szomszédos lakása, több további lakás, gang, lépcsőház, földszinti várakozóhely és mosókonyha. Kell hely a közös bevásárlókocsinak, a hevedernek és a kivehető aljlapnak. | **01, 08, 21**, a **27** szomszédja is itt lakik. A sűrű lakónegyed illik hozzá, de ez új elhelyezési javaslat. A gangon a lakók össze tudnak gyűlni, a mosókonyhába valóban el lehet vinni Ilus pokrócait. |
| **Zenebolt és a fölötte működő kis stúdió** · `loc_city_music_shop` | Lemezeket is tartó bolt hallgatópulttal, fejhallgatóval, tokokkal és cédulákkal; az emeleten élő felvételre és kazettamásolásra használható helyiség. | **04, 09, 10**. A **17** visszahallgatását is ide javasoljuk, új stúdióóra vagy új terem nélkül. A központ üzletutcájába illik. A 09 és 10 ugyanazt az egyetlen ingyenórát használja. |
| **Zenekari próba- és raktárbázis** · `loc_city_rehearsal_base` | Pakolható próbahely, a Betegszar felszerelésraktára, udvar a dobszőnyeg kiterítéséhez, valamint egy ablakos közös szoba kanapéval, málló fallal és felakasztható háttérrel a sajtófotóhoz. | **02, 03, 12**; a **08** egyik lehetséges cuccfelvételi pontja. A műhelynegyedbe javasolt. A raktár és az udvar a 12-ből következik; a 02 pakolásának és a 03 fotójának idehelyezése, illetve a közös épület javaslat. Ez nem jelöl ki állandó Takony-próbatermet vagy tulajdonost. |
| **Alíz kis nyomdája** · `loc_city_printshop` | Átvételi pult vagy munkaasztal, próbanyomatok, fotónagyítások, selejtes ívek, az eredeti anyag visszaadásának helye és a nyomtatás munkatere. | **16, 19**, a **24** programlapjának előkészítéséhez kapcsolódva. A műhelynegyed központtól távolabbi oldalára javasolt. Nóri 20-as átadási kapujától a város másik végén kell lennie, ahogy a 19-es jelenet előírja. |
| **Nóri közösségi estjének helye** · `loc_city_community_venue` | Konyha nagy mosogatóval, étkezőasztalok, jegyeket kezelő kassza és név szerinti borítékok; rendezvényterem mozgatható székekkel, utcai kapu és sorban állásra alkalmas bejárat. | **14, 20, 23**. A központ lakónegyed felőli oldalára javasolt. A pénteki közösségi helyet külön épületként kezeljük a szombati nagyteremtől; ez összevonható részlet, ha a két est később közös helyet kap. Nóri személyes lakóhelye ebből nem következik. |
| **Varró pinceestjének épülete** · `loc_city_basement_venue` | Az NS-kör által használt pince, egy másik rendezvényterem, közös öltöző, hátsó folyosó, ellenőrzött ajtó és kinti átadási hely. | **13**; a **06** innen maradt dobozra utal, a **19** ügyintézése viszont a nyomdában történik. A műhely- és lakónegyed határára javasolt. A 13 térbeli alapja, hogy valaki a másik teremben felléphetett, a közös öltözőbe mégsem engedik vissza. |
| **Kettes Kassza koncerthely** · `loc_city_kettes_kassza` | Közös utcai bejárat, kétféle jegyet elkülönítő pénztár, előtér kis színpaddal, ruhatár, külön ellenőrzött nagytermi ajtó, nagytermi színpad és nézőtér, valamint felszerelésmozgatásra alkalmas kiszolgáló rész. | **07, 15, 25, 26, 27, 28, 29**. A központ és a műhelynegyed találkozásához javasolt. Az előtér és a Vakáram nagyterme egy épület két eltérő jogosultságú koncerttere; a 07, 16, 26 és 29 értelmét ez a kapcsolat adja. A név munkanév. |
| **Utcai tájékozódás és közlekedés** · `loc_city_transit` | Központi buszcsatlakozás, helyi megállók, fuvarra alkalmas felvételi pontok és az utcáról olvasható plakátkirakat. | **06, 24, 27**, valamint a vidéki utak. A 06 és 24 kirakatát a zenebolt közös plakátfelületének javasoljuk; mellé megálló kell a visszakíséréshez és a távoli olvashatósághoz. A 27 megállója a Kettes Kassza közelében lenne, hogy Káel elémehessen a szomszédnak. |

### A Kettes Kassza belső elrendezése

A bejárat után legyen hely a sor rendezésére és a jegytípusok tisztázására. Az előtérből elérhető a ruhatár és látható az előtéri kis színpad. A nagyterembe innen külön ellenőrzött ajtó vezet. Így Káel a 07-ben valóban rossz sorba állíthat valakit, a 26-ban pedig a színpadról nem hallja a ruhatári csengőt. A ruhatárban két guruló állvány között elgurulhat a kulcs; a falióra, az átadás helye és a váltás ideje jól látszik. A Takony irányjelzője először a nyíló ajtóra, utána a mellette álló falra kerülhet.

A nagyterem színpada mellett kell egy szűkebb pakolóhely, ahol a Takony tokjai útját állhatják a vendégzenekar ládáinak. A kiszolgáló bejárathoz járművel oda lehet állni a késő vendégek felszerelésével. Ez a 28-as jelenet helyigénye; nem ad Káelnek vezethető járművet. A nézőtérre a fellépés után vagy a vendéghely rendezésével lehet átjutni. Az előtéri jegy önmagában továbbra sem jogosít a nagyteremre.

Egy épületen belül válik láthatóvá az **E1** nagytermi fellépése, az **E2** előtéri koncertje és az **E4** nézőtéri befejezése. Az E4 három útja ugyanoda érkezik: Bori vendéghelyével, a nagytermi műsoridő átadásával vagy Nixara vendéghelyével. Ehhez nem kell harmadik városi koncertépület.

## A két falu

**Zoknifok, parti falu (`village_01`, munkanév).** Halászat, kisebb élelmiszer-feldolgozás és mérsékelt belföldi vendégforgalom tarthatná fenn. Egész évben laknának itt dolgozó családok, boltosok és idősek. A saját, kötelezően megnyíló küldetéság és a nagyon vidékies helyi hang rögzített felhasználói irány. A jelenlegi javaslatban Pista fuvarja a halasudvarról a közösségi házhoz vezet, ahol Marika közös evést készít elő, Pista és Lali pedig a hangosítást állítja. A négy munka után egy hétköznapi Takony-próba felvétele és a munkáról szóló ajánlás visszavezet SlopCity nagytermi lehetőségéhez. Ez nem az E3 völgyi koncertjének másolata és nem új szombati fináléhely.

A helyiek beszéde tájszólásos, egyszerű, gyakran bután szó szerinti. A „mög”, „gyüjjé”, „vót” és „oszt” az új mellékalakoknál is visszatér; a fuvar, a mosogatás, a kocsonya és a háztáji dolgok adják a hasonlataikat. A külön jellemeket a [szereplőlap](../../MainQuestLine/SZEREPLOK.md) írja le. A hang kitalált helyi nyelv, nem egy megadott valós tájegység másolata. A vegyesbolt és a parti sétahely továbbra is háttérjavaslat.

**Alsósehol, völgyi falu (`village_02`, munkanév).** Kertészet, kisebb gazdaságok, javítás és dombvidéki erdőgazdálkodáshoz kapcsolódó munka adhatná a megélhetését. A falu központja ellátóhely lenne a környező földeken dolgozóknak. Lakói között ugyanúgy akadna városba ingázó fiatal és helyben dolgozó szakember. A jelenlegi küldetésekben ez a vidéki fő helyszín: Kádé itt szervezi a faluházi bulit, Éva kezeli a foglalást, egy helyi asszony pedig a tombolához használt hangfalat adja kölcsön. Nem kell hozzá állandó underground klub vagy külön hangtechnikai üzlet. A faluházat a tánccsoport és a többi helyi rendezvény is használja; a koncert ezek közé érkezik.

## A parti falu szükséges küldetéshelyszínei — munkaváltozat

| Helyszín és tervezeti azonosító | Szükséges részletek és térbeli kapcsolat | Küldetések |
| --- | --- | --- |
| **Halasudvar és rakodóhely** · `loc_coast_fish_yard` | Pista fuvarjának indulópontja, külön tárolt halas csomagolás és tiszta kölcsönfelszerelés, rakodókapu, az üres tok letörlésére és szellőztetésére alkalmas munkafelület. | **31**. A játékos a kísérő és rakodó; Pista vezet. |
| **Közösségi ház konyhája és étkezője** · `loc_coast_community_house` | Marika munkatere, mosogató, terítő- és edénytárolás, az adagok hűvös tárolóhelye, a félreértéshez használt meleg radiátor, valamint közös étkezőasztalok. | **31** érkezése és **32**. A tányérért vállalt munka a próbahely használatához is kapcsolódik. |
| **A közösségi ház udvari próbahelye** · `loc_coast_rehearsal_yard` | Kölcsön hangfal, mikrofonállvány, rendbe tehető kábelút, hallótávolságban lévő konyhaablak. A konyhaajtó mellett mozgatható kerti asztal áll a videózó telefonnak. | **33, 34**. A 34-ben Lali asztalmozgatása elfordítja a telefont; ugyanott megismételhető a rövid szám. |
| **Parti megálló és fuvarpont** · `loc_coast_transit` | A városi parti útág buszmegállója, gyalogkapcsolat a halasudvarhoz és a közösségi házhoz; Pista rakodó- és visszafuvarjának találkozópontja. | **31–34** közlekedési háttere. Busz és ledolgozott fuvar, új kötelező vásárlás nélkül. |

A közösségi ház, a halasudvar és a megálló a falu hétköznapi útvonalán lenne egymáshoz közel. Az épületek közötti utat Káel gyalog is megteheti; a felszerelést Pista viszi. Az udvari próba a szombati foglalások előtti hétköznapra kerülne, ezért az új ág és a nagytermi fellépés egymás után teljesíthető. A völgyi faluba vezető meglévő összekötő megmarad, de a parti ághoz nem kell előbb a völgyi ágat végigjátszani.

## A völgyi falu szükséges küldetéshelyszínei — munkaváltozat

| Helyszín és tervezeti azonosító | Szükséges részletek és térbeli kapcsolat | Küldetések |
| --- | --- | --- |
| **Faluház** · `loc_valley_village_hall` | Éva irodája kulcs- és iratátadással, közösségi terem a korábbi dobkarcokkal és a tánccsoport felszerelésével, fedett udvar, az udvarra nyíló konyhaajtó, valamint raktár az érdes dobogólapnak. A terem és az udvar foglalása együtt veszhet el. | **05, 11, 18, 22, 30**. |
| **Kocsma szódás pincével** · `loc_valley_pub` | Az út mellett megállhat a fuvaradó, a rekeszeket egyesével kell levinni a pincébe. Innen látható a faluház teteje. A kocsma a 11-ben rakodási kitérő, nem új koncerthely. | **11**. |
| **Focipálya melletti gyalogút** · `loc_valley_pitch_path` | A kocsmai megállás helyétől a pálya mellett körülbelül öt perc alatt elérhető a faluház. A gyalogút és az iroda iránya felismerhető; Káel eldöntheti, hogy tovább vár a fuvarra vagy elindul. | **11**. A bukást a szódahordásra fordított idő okozhatja, nem egy utólag kitalált lezárt kapu. |
| **A hangfalat őrző helyi segítő háza** · `loc_valley_helper_home` | A faluháztól gyalog elérhető lakóház zárható kamrával. A hangfalat a próba után tényleg ide viszik el szombatig. Az udvar és a közeli utca között áthallatszik Káel bemondása. | **18**, a hangfal innen kerül vissza **22–30** helyszínére. |
| **Falusi buszmegálló és fuvarpont** · `loc_valley_transit` | A városi ág felől elérhető, a faluháztól gyalog megközelíthető megálló; a sofőrök a kocsmánál vagy a faluháznál megállhatnak. A kapcsolat ne követeljen saját autót. | A **05, 11, 18, 22, 30** oda- és visszaútjához szükséges közlekedési háttér. A pontos megállóhely új javaslat. |

A faluház **egyetlen visszatérő épülete** vinné végig a vidéki ívet: az irodában kezdődik a szívesség, a teremben látszik a korábbi kár, az udvaron készül el az új dobhely, végül ugyanott szólal meg a Kuru és a Takony. A 22-ben a nyitott konyhaajtó beleér az eredeti dobhelybe, ezért kell az egész felállást odébb tenni és minden ajtót kipróbálni. A raktárból kigurítható dobogólap a szőnyeges megoldás valódi alternatívája.

A fedett udvaron a tetőnek legyen széle és előtte nyitott rész: a 30-ban az eső elől behúzódók a hangfal mögé kerülnek, és a hangfal elfordításával visszakaphatják az éneket. A hangszeres hely és a közönség közel marad egymáshoz, így Káel le tud menni a tombolás asszonyhoz fülelni. A vidéki finálé az **E3**; nem a parti faluban vagy egy erdei fesztiválon történik.

## Dombvidék és két külön erdő

**Púposhát, északnyugati dombvidék (`upland_01`, munkanév).** Nyitott gerincek, legelők és az összekötő út alakítanák. Gazdálkodók és útfenntartók számára munkaterület, másoknak kirándulóhely. Zenei kötődése közvetett: utazás közbeni beszélgetés, egy zenekari kép felismerhető háttere, közös megállás. Nem igényel hegyi fesztivált. A szintkülönbség és a kanyarok földrajzilag indokolják, hogy a rövidebbnek látszó kerülő sem mindig gyorsabb.

**Papucsos, városközeli erdő (`forest_01`, munkanév).** Gondozott sétautak, futók, kutyások, családok és karbantartók használnák. Hétköznapi funkciója a kikapcsolódás és a kertvárosi perem elválasztása a vidéktől. Zenei szerepe lehet egy koncert előtti csendes találkozás vagy informális beszélgetés; nem szükséges színpadot építeni bele.

**Nyekk-erdő, északkeleti erdő (`forest_02`, munkanév).** Nagyobbnak érződő, kevésbé gondozott, részben kezelt erdő lenne, amelyhez a völgyi falu felől vezetnek utak. Erdészeti dolgozók és ritkább kirándulók használnák, a munkaterületeknek felismerhető határuk lenne. A városi zenészközeghez személyes munkakapcsolat vagy egy régi fotó helyének azonosítása köthetné. Titkos koncert és rejtélyes közösség nélkül is adhat külön hangulatot.

A 34 jelenet jelenleg egyik erdőben és a dombvidéken sem ír elő küldetést. A tájak bejárásához javasolt helyek: a városközeli erdő kertvárosi bejárata és sétaútjai, a távoli erdő völgyi falu felőli útelágazása és elkülönülő munkaterülete, valamint a dombvidéki összekötő egy biztonságos megállóhelye. Ezek területi háttérjavaslatok, nem új feladatok. Nem indokolt csak a térkép kitöltéséért további klubot, fesztivált vagy települést elhelyezni bennük.

## Közlekedésből következő helyzetek

A sűrűbb városi járatok és a két ritkább vidéki ág eltérő tervezést kívánnának. Lehetne olyan nap, amikor két rövid ügy között érdemes gyalogolni; máskor a megfelelő csatlakozás miatt előbb kell bevásárolni. Egy tarhált fuvar csak a műhelynegyedig menne, valaki munkakezdéshez igazodna, másnak csomagjai miatt kevés hely maradna. A falvak közötti közvetlen kapcsolat elkerülhetné a városi átszállást, de kevesebb indulást kínálhatna. A fuvaradó szívessége nem jelent szabadon rendelhető taxit. Ezek változatosságot adnak anélkül, hogy minden jelenet az utolsó busz lekésésére épülne.

A küldetésekhez négy térbeli viszonyt kell megtartani:

1. **Lakóház–zenekari bázis–városi koncerthely.** A 08 és 21 kocsija a lépcsőház közös, kézzel tolt bevásárlókocsija. Ezek között legyen hihetően gyalog bejárható kapcsolat. A falusi dobogólapot a 22-ben helyben, a faluház raktárából gurítják ki; a kocsi faluba juttatását buszon vagy vállalt fuvarral lehet egyeztetni, új küldetésfeltétel nélkül. Bori nem ad Káelnek vezethető autót.
2. **Nyomda–Nóri kapuja.** A 19 és 20 azonos, személyes jelenlétet kérő negyedórája maradjon valódi választás. A nyomda és a közösségi hely a város két távoli részére kerülne; rövid átjáró vagy közös udvar ellentmondana a megírt jelenetnek.
3. **Város–völgyi falu.** Az iroda nyitvatartása és a fuvaradó saját dolga a 11-ben látható következménnyel jár. A 05, 18 és 22 többi látogatása ugyanahhoz a faluházhoz vezet. A 12 szőnyeges munkája viszont városi raktári előkészület a vidéki ághoz.
4. **Kettes Kassza–faluház szombaton.** Az egymást kizáró vállalások és az E3-ban kihagyott Vakáram a két külön településen tartott koncerthez kötődnek. Az út nem ad kiskaput két finálé teljesítésére. A falvak közötti elfogadott összekötő megmarad, de a jelenlegi főszál nem követeli meg a használatát.

Káel a helyszíneken belépőért, kölcsöncuccért vagy más szívességért dolgozik. A felsorolás nem tesz fizetős felszerelésvásárlást, stúdióbérlést vagy fellépésvásárlást kötelező megoldássá. A boltban a címkézés, a nyomdában az anyagok mentése, a raktárban a pakolás és a faluban a helyrehozás adja a helyszín történeti funkcióját.

## A 34 küldetés helyszínmutatója

Az alábbi hozzárendelés a fenti területi munkaváltozatot követi. A „javasolt” jelölés olyan jelenethelyet jelent, amelynek pontos épületét a jelenetvázlat még nem adta meg. Az útvonalak nem írják át a küldetésadatok előfeltételeit, határidőit vagy kizárásait.

| Küldetés | Helyszín és szükséges mozgás |
| --- | --- |
| **01** · Csak a jénait | SlopCity: közös lakás és a szomszéd lakása, oda-vissza út a lakóházban. |
| **02** · Csörög a lábdob | SlopCity: javasoltan a zenekari bázis pakoló- és próbahelye. |
| **03** · Fekete a feketén | SlopCity: javasoltan a bázis ablakos, kanapés közös szobája. |
| **04** · Két név, egy torok | SlopCity: zenebolt hallgatópultja, kapcsolat a fölötte működő stúdióhoz. |
| **05** · A faluház kulcsa | Völgyi falu (`village_02`): faluházi iroda, majd a karcos padlójú terem. |
| **06** · A kirakat másik oldala | SlopCity: utcai plakátkirakat és közeli megálló; javasoltan a zenebolt előtt. |
| **07** · Két kassza, egy ajtó | SlopCity: Kettes Kassza bejárata, pénztára, ruhatára és nagytermi sora. |
| **08** · Kölcsön gurul | SlopCity: cuccszállítás a kézikocsival, majd a lakóház földszintje és mosókonyhája. |
| **09** · Egy perc szenny | SlopCity: a zenebolt fölötti stúdió élő felvételi helye. |
| **10** · Két banda, egy kazetta | SlopCity: ugyanennek a stúdiónak a kazettamásolásra használt része. |
| **11** · A terem estig tart | Völgyi falu: kocsmai fuvarmegállás, szódás pince vagy focipálya melletti gyalogút, végül Éva irodája. |
| **12** · A dobszőnyeg alja | SlopCity: Betegszar-raktár és a hozzá tartozó udvar; vidéki előkészület, városi jelenet. |
| **13** · Kié a doboz? | SlopCity: Varró épületének közös öltözője, hátsó folyosója és a kinti átadás. |
| **14** · A támogatói leves | SlopCity: Nóri közösségi estjének konyhája, étkezője és kasszája. |
| **15** · A ruhatár kulcsa | SlopCity: Kettes Kassza ruhatára, guruló állványai és kulcsátadási pontja. |
| **16** · A címlap hátulja | SlopCity: Alíz nyomdája, próbanyomatok és selejtes ívek. |
| **17** · A szalag két vége | SlopCity: javasoltan a zenebolt fölötti stúdió visszahallgató- és másolóhelye. |
| **18** · A faluban marad | Völgyi falu: faluházi udvar, hallótávolságban lévő utca, a helyi segítő háza és kamrája. |
| **19** · A levett név | SlopCity: Alíz nyomdája és az eredeti anyag személyes átvétele; nem a pince. |
| **20** · Akiért félretették | SlopCity: Nóri közösségi helyének kapuja és az előtte várakozó sor. |
| **21** · Leltár a gangon | SlopCity: lakóházi gang, lakások, mosókonyha és a kocsi tárolóhelye. |
| **22** · Udvar lefoglalva | Völgyi falu: faluházi fedett udvar, nyíló konyhaajtó, raktár és új dobhely. |
| **23** · A vállalható perc | SlopCity: Nóri meghallgatási találkozója után a közösségi hely bejárata és székpakolása; a találkozót is ide javasoljuk. |
| **24** · A saját nevünkben | SlopCity: utcai plakátkirakat a megállónál; javasoltan a 06-ban használt felület. |
| **25** · Egy sor a műsorlapon | SlopCity: Nóri nagytermi visszaigazolása; javasoltan a Kettes Kassza programkiírásánál és bejáratánál. |
| **26** · Apró betűs színpad | SlopCity: Kettes Kassza előtéri kis színpada és tőle elkülönülő ruhatári pult. |
| **27** · Plusz egy néző | SlopCity: a Kettes Kassza közeli megállója, vendéglista a bejáratnál, majd a nagytermi közönség. **E4.** |
| **28** · Nyolcvan másodperc | SlopCity: Kettes Kassza nagytermi pakolóhelye, színpada és nézőtere. **E1 vagy E4.** |
| **29** · A ruhatár előtt | SlopCity: Kettes Kassza ruhatári ajtaja, pultja, előtéri kis színpada, szükség esetén a nagyterem. **E2 vagy E4.** |
| **30** · Az udvar hangja | Völgyi falu: a faluház udvarának nyitott és fedett része, a hangfal előtti és mögötti közönségtér. **E3.** |
| **31** · A láda szaga | Parti falu (`village_01`): halasudvar, rakodóhely és szállítás a közösségi házhoz. |
| **32** · A kocsonya nem leves | Parti falu: közösségi házi konyha, meleg radiátor, étkező és mosogató. |
| **33** · Mög ne tekerd | Parti falu: udvari próbahely a konyhaablak előtt, hangfal, mikrofon és kábelút. |
| **34** · A kamera mögött | Parti falu: ugyanaz az udvari próbahely, mozgatható kerti asztal és videózó telefon; utána Pista városi visszafuvarja. |

## A tíz mellékszál külön helyszínmutatója — javaslat

A [SideQuestLine](../../SideQuestLine/README.md) tíz önálló mellékszálat ad. A négy kért alaphelyzet felhasználói követelmény; az alábbi konkrét helyek, útvonalak és további témák munkaváltozatok. A [részletes tércsomag](../../SideQuestLine/HELYSZINEK.md) tartalmazza az érkezést, munkapontokat, mentési teret és kijáratot. A főszál 34 sorát ez a külön mutató nem számozza át.

| Mellékszál | Terület és helyazonosító | A szükséges térbeli bővítés |
| --- | --- | --- |
| [SQ01 · Papok és az első sor](../../SideQuestLine/SQ01.md) | SlopCity · új `loc_city_church` | Templom és plébániaudvar, szék- és térdeplőtároló, kordonozott ülőhelyek, felborult rakomány mellett megnyitható oldalsó átjáró. |
| [SQ02 · Panziótakarítás és verekedés](../../SideQuestLine/SQ02.md) | SlopCity · új `loc_city_guesthouse` | Recepció, takarítószertár, vendégajtók, takarásban maradó magánszoba, a küszöbön kívül ruhás dulakodásra alkalmas tágas folyosórész. |
| [SQ03 · Húrszakadás a backstage-ben](../../SideQuestLine/SQ03.md) | SlopCity · meglévő `loc_city_kettes_kassza` | Másik, hétköznapi koncert backstage-e, gitárállvány, elérhető saját cserehúrok és engedélyezett tartalék hangszer, szabad munkapad és színpadi átadó. |
| [SQ04 · Kocsmai kulázóverseny](../../SideQuestLine/SQ04.md) | Völgyi falu · meglévő `loc_valley_pub` | Két privát WC-fülke, kívül maradó bíró és nézők, kézmosó, lezárható hibás rész és működő utcai kijárat. |
| [SQ05 · Elszínezett díszterítő](../../SideQuestLine/SQ05.md) | SlopCity · meglévő `loc_city_home` | Közös mosókonyha külön válogatóasztallal, kosarakkal, öblítőmedencével és szárítósorral; nem új üzlet. |
| [SQ06 · Falusi búcsúztató](../../SideQuestLine/SQ06.md) | Völgyi falu · meglévő `loc_valley_village_hall` | Más időpontú gyásztermi használat, védett beszédasztal és lapgyűjtő udvar; gyalogkapcsolat a koszorú téves kocsmai leadásához és a megállóhoz. |
| [SQ07 · Erdei reklámforgatás](../../SideQuestLine/SQ07.md) | Városközeli erdő · új `loc_forest01_film_clearing` | Ideiglenes filmes tisztás, műkaki-kellékmező, tiszta munkaasztal, gyűjtő és szabad gyalogos kerülő. |
| [SQ08 · Félresikerült halfüstölés](../../SideQuestLine/SQ08.md) | Parti falu · meglévő `loc_coast_fish_yard` | Füstölő és külön kóstolótér, friss levegős várakozó, lefedhető tiszta adagok; az üzemi ajtót a személyzet kezeli. |
| [SQ09 · Életmódguru a szélben](../../SideQuestLine/SQ09.md) | Dombvidék · új `loc_upland_retreat` | Ideiglenes napellenzős tábor, csomagpont, szélárnyékos menedék, biztonságosan gyűjthető szétszórt holmik és fuvarforduló. |
| [SQ10 · Téves riasztás a csendtúrán](../../SideQuestLine/SQ10.md) | Távoli erdő · új `loc_forest02_hide_walk` | Jelölt erdei ösvény, talajszinti les, másik túracsoport jelzőpontja és közös létszámellenőrző várakozó. |

Az eloszlás **4 városi + 2 völgyi falusi + 1 parti falusi + 1 dombvidéki + 1 városközeli erdei + 1 távoli erdei = 10 mellékszál**. Két új városi épület és három kisebb külterületi munkapont szerepel a javaslatban. A földrajzi egységek száma továbbra is **egy nagyváros, két falu, két erdő és egy dombvidék**.

Káel a városban gyalog is eljut a munkákhoz; a vidéki feladatoknak a pénzköltési alaphoz illő, munkával viszonzott fuvarjuk is van. A fuvarautót vagy kisbuszt az adott megbízó vagy kijelölt vezető vezeti. A dombvidéki táborhoz és a távoli erdőhöz javasolt bekötő a meglévő északi útágból vagy faluközi összekötőből ágazik ki; külön közvetlen buszjárat egyikhez sincs rögzítve. Az SQ03 koncertje és az SQ06 teremhasználata másik időpont, mint a főszál érintett eseményei. Ezek a helyek nem rövidítik le a főszál döntési útjait.

## Kockázatok és nyitott döntések

A jelenlegi 34 fő küldetésből **25 városi, 5 völgyi falusi és 4 parti falusi helyszínű**; a 12 vidéki célja ellenére SlopCityben játszódik. A parti falu hiányát a felhasználó által kért új ág tölti ki. A dombvidék és a két erdő az SQ07/SQ09/SQ10 javaslatával külön mellékfeladatot kapott; a főszálban továbbra sem szerepelnek. A kertváros az erdei forgatás megközelítési útja, saját külön küldetése nincs. A két falu eltérő főszálbeli szerepe megmarad: a parti falu a városi lehetőséghez vezető hétköznapi kerülő, a völgyi falu az E3 szombati koncertjének helye.

1. Maradjon-e az ajánlott névsor: Lötty-sziget, Zoknifok, Alsósehol, Papucsos, Nyekk-erdő és Púposhát? A SlopCity már rögzített.
2. Milyen országot, korszakot és éghajlatot idézzen a hétköznapi környezet? A vegyes névvilág önmagában nem dönti el ezeket.
3. Inkább néhány sűrűn kidolgozott útvonal vagy hosszabban elnyúló, szemlélődő utazás adja a bejárás élményét? Ez a játszható tömörítésről szól, nem a sziget végleges kilométereiről.
4. Maradjon-e a zenebolt kirakata a két plakátos jelenet közös felülete, illetve a zenekari bázis a pakolás és a sajtófotó közös helye? Ezek az összevonások most területi javaslatok.
5. Nóri pénteki közösségi estje maradjon külön épületben, vagy legyen a Kettes Kassza másik napi használata? A nyomdától való távolságot és a konyhát mindkét változatnak biztosítania kell.
6. Milyen erős legyen a parti tájszólás a hosszabb párbeszédekben? A vidékies, egyszerű, bután szó szerinti hang követelmény; a konkrét szóalakok és Pista, Marika, Lali jellemei javaslatok.
7. Megfelel-e a dombvidék és a két erdő SQ07/SQ09/SQ10 mellékszála? A konkrét történetek és megközelítések javaslatok; a főszál módosítása külön döntés lenne.
