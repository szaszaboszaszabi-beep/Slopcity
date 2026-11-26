# A tíz mellékszál helyszínei

**Állapot: JAVASLAT.** Az SQ01–SQ10 önálló mellékszálak térbeli munkaterve; egyik új épület, munkapont, útidő vagy fuvar sem elfogadott kánon. Alapja a [szigetterv](../docs/story/ISLAND.md), a [kánon](../docs/story/CANON.json) és a [főszál előfeltétel-listája](../MainQuestLine/KULDETESEK.json). A főszál 01–34 azonosítói és függőségei változatlanok. Az SQ-jelölés mindenütt külön névteret jelent.

A meglévő helyek bővítése javasolt; a templom és panzió külön hely, a tisztás, tábor és leshely kisebb munkapont. A bejárhatóság **tervezett**, játékosbejárás és Unity-ellenőrzés nem történt.

## Helyszínmutató és közlekedési alap

| Mellékszál | Stabil helyazonosító | Szülőterület; funkció | Státusz |
| --- | --- | --- | --- |
| [SQ01](SQ01.md) | `loc_city_church` | `city_slop_city`; templom és plébániai ügyintézés | Új hely, JAVASLAT |
| [SQ02](SQ02.md) | `loc_city_guesthouse` | `city_slop_city`; panzió | Új hely, JAVASLAT |
| [SQ03](SQ03.md) | `loc_city_kettes_kassza` | `city_slop_city`; backstage és színpadi kiszolgálás | Meglévő tervezeti hely bővítése, JAVASLAT |
| [SQ04](SQ04.md) | `loc_valley_pub` | `village_02`; kocsma és külön WC-előtér | Meglévő tervezeti hely bővítése, JAVASLAT |
| [SQ05](SQ05.md) | `loc_city_home` | `city_slop_city`; közös mosókonyha | Meglévő tervezeti hely használata, JAVASLAT |
| [SQ06](SQ06.md) | `loc_valley_village_hall` | `village_02`; gyásztermi megemlékezés | Meglévő tervezeti hely új időpontú használata, JAVASLAT |
| [SQ07](SQ07.md) | `loc_forest01_film_clearing` | `forest_01`; ideiglenes filmes munkaterület | Új kisebb hely, JAVASLAT |
| [SQ08](SQ08.md) | `loc_coast_fish_yard` | `village_01`; halfüstölés és elkülönített kóstoló | Meglévő tervezeti hely bővítése, JAVASLAT |
| [SQ09](SQ09.md) | `loc_upland_retreat` | `upland_01`; ideiglenes életmódtábor | Új kisebb hely, JAVASLAT |
| [SQ10](SQ10.md) | `loc_forest02_hide_walk` | `forest_02`; vezetett séta és talajszinti leshely | Új kisebb hely, JAVASLAT |

A gyalogos minősítés teher nélküli tervezési arány: **rövid** helyi séta, **közepes** külön útszakasz, **hosszú** önálló kirándulás. Nem mért percérték. A városi és falusi szakaszokon a már javasolt megállók használhatók: `loc_city_transit`, `loc_valley_transit`, `loc_coast_transit`. A menetrendi járművet mindig az adott járat szolgálatban lévő buszvezetője vezeti; Káel utas. Nem koncertcélú buszjegyvásárlás helyett az SQ-khoz gyaloglás vagy előre megbeszélt, munkával viszonzott fuvar is kell.

## SQ01 — templom és plébániai pult

Út: városi csatlakozás → központi gyalogos utca → templomkapu; rövid séta. A házból indulás közepes. Öt játékpont: **kapu; szék- és térdeplőtároló; kocsiparkoló; paravános ülésrend; oldalsó átjáró**. Lambert az első sornál, Vince a tárolónál dolgozik; a hívek a kaputól a szabad sávon érkeznek.

A bajhoz Káel túlpakolt kocsija a kanyarban ledönti a könnyű adományos paravánt, és székek zárják el a közlekedősávot. Mentés: Vince az oldalsó átjáróhoz tereli a sort, Káel egyenként visszahordja az elemeket, majd tálcával végigpróbálja az új ülésrendet. Belépés a nyilvános kapun; kilépés a végig szabad udvari gyalogkapun is lehetséges. A kifigurázott pap ügyeskedése nem teszi a híveket karikatúrává.

## SQ02 — panziószoba és takarítófolyosó

Út: `loc_city_home` → lakónegyed központ felőli széle → recepció; közepes gyalogút. Öt pont: **recepció; takarítószertár; vendégszoba küszöbe; tágas folyosói állóhely; szabad kerülősáv**. A recepciós a pult mögött ad munkát, Káel a kocsival a fal mellett érkezik. A szobában két felnőtt vendég tartózkodik.

Káel saját téves következtetése miatt a listán nem szereplő BDSM párra nyit. Vera kifelé tereli: a kötelező ruhás ütés–védekezés–fogásszabadulás a küszöbön kívüli széles folyosón történik, a szoba takarásban marad. A kiborult tisztavizes vödör mellett a kerülősáv járható; a kocsi nem torlaszol kijáratot. Ottó szétválasztja őket, az üzemeltető leállítja a jelenetet. Mentés: nedves rész elkerítése, felitatás, paraván helyreállítása engedéllyel. Biztos kilépés a recepció felé; a takarításkor a vendégek a kerülősávot használják.

## SQ03 — másik koncert backstage-e

Út: városi megálló → Kettes Kassza utcai bejárata → engedélyezett kiszolgálóajtó; rövid gyalogút. Öt pont: **beléptetés; ládaraktár; gitárállvány; szerelőasztal; színpad melletti átadó**. A független, kitalált Vakbélműszak gitárosa, Dönci az állványnál, Erna technikus a munkapadnál áll. Erna ládahordásért felügyelt pakolóengedélyt ad; az öltöző nem szabadon járható.

A bajhoz az üres tok és a gitárállvány között beakadhat Káel táskapántja: kezdés előtt három húrt elszakít. A mentéshez Dönci saját tartalékai és a szabad munkapad elérhetők; Erna engedélyezett tartalék gitárhoz is hozzáfér. Káel az előírt holmit hordja, a színpadra vezető járást felszabadítja. Kilépés kísérettel a kiszolgálóajtón; a megszolgált vendéghely külön nézőtéri átvezetést kap. Másik hétköznapi koncert: nem Vakáram vagy 28-as finálé, és nem ad szombati jogosultságot.

## SQ04 — kocsmai kulázóverseny

Út: városi északi útág → `loc_valley_transit` → kocsma; helyben rövid gyalogút. Ingyenes változatban Ilka kocsmáros előre egyeztetett beszerzőfuvarját vezeti oda-vissza. Öt pont: **pult; nézői előtér; első privát fülke; második privát fülke; kézmosó és takarítószertár**. Bögre és Káel külön fülkét kap; a nézők a pultnál maradnak. Az esemény valódi székelőverseny, nem szellentésverseny.

A bajhoz Káel a papírkorona készítésének maradék tekercsét a WC-be dobja, dugulást okoz. A kárenyhítéshez a hibás fülke lezárható, a másik és az utcai kijárat használható marad. Káel száraz eszközt hord és az előteret rendezi; Ilka karbantartója szerel. A verseny megszakítható. Kilépés a fülkéből a kézmosón át; nézők nem állhatnak az ajtóban.

## SQ05 — lakóházi textilszín-keveredés

Út: lakás → lépcsőház → meglévő mosókonyha; rövid járás. Öt pont: **átadó- és válogatóasztal; mosógép; öblítőmedence; szárítósor; udvari próbaasztal**. Lenke az átadónál, a ruhatulajdonosok a folyosói oldalon várnak; Káel az asztal és a gép között dolgozik.

A bajhoz fekete kendő és polgári szertartási díszterítő kerül közös mosásba. A mentéshez külön hely kell a száraz és érintett anyagnak; a gazdák az udvari asztalnál hagyják jóvá a halványított vagy engedéllyel helyettesített terítőt. Belépés a közös használati rend szerint; kilépés száraz sávon a lépcsőházhoz vagy az udvarra. A 08/21 tárgyai megmaradnak, a mosókonyha nem válik fizetős üzletté.

## SQ06 — völgyi gyászterem

Út: északi buszág vagy a virágboltos által vezetett, munkával viszonzott oda-vissza fuvar → falusi megálló → faluház; helyben rövid séta. Öt pont: **gyásztermi beszédhely; koszorúátadó; udvari lapgyűjtő sáv; kocsmai téves leadás; megállói visszaátadás**. Dezső elöl, a gyászolók ülve, Sári az átadónál áll. A lapokat a széllökés a zárt udvarba szórja, nem közútra.

A koszorú a kocsma külön hétköznapi zenei délutánjára jut. Teljes beszédjavítás mellett későbbi koszorú: a szolgálatban lévő buszvezető szabályos megállóban adja vissza, Káel továbbviszi gyalog. Másik prioritás a személyes visszahozás a `loc_valley_pitch_path` útján, rövidített beszéd mellett. Mulasztáskor Sári csokra helyettesít. Nincs azonnali buszos teleport. A teremfoglalás elkülönül a 05/11/18/22/30 alkalmaitól; új temető nem kell. Kilépés a szélfogón és az udvaron át; a lapok fedett asztalnál rendezhetők.

## SQ07 — városközeli filmes tisztás

Út: város → kertvárosi megálló vagy gyalogos perem → erdei bejárat → tisztás; az utolsó szakasz közepes séta. A városi busz nem hajt az erdőbe. Visszafelé a stáb saját sofőrje vezeti az eszközszállítót, Káel engedélyezett utasülést kap. Öt pont: **gyülekező; jelölt műkaki-kellékmező; tiszta eszközasztal mosótálcával; elkülönített gyűjtő; gyalogos kerülő**. Milán rendezőasszisztens a szalagnál, Zsófi kellékes a tiszta oldalon dolgozik.

A bajhoz Káel a valódi ürüléknek hitt műkelléket túl korán lemossa a tálcán. Mentéshez referenciafotó, tartalék díszletanyag és formák elérhetők az asztalon; Zsófi ellenőrzi az új kupacot, vagy Milán kisebb képre áll át. A maradék a gyűjtőbe kerül, nem erdei talajra. Belépés stábtájékoztatás után; kilépés a szabad kerülőn a sétaútra vagy a visszafuvarhoz. Új erdő vagy koncerthely nem létesül.

## SQ08 — parti füstölő

Út: parti útág → `loc_coast_transit` → halasudvar; helyben rövid séta. Ingyenes alternatíva Pista saját beszerzőfuvarja; **Pista vezet**, Káel rakod. Öt pont: **kapu; füstölőajtó; elkülönített kóstolópult; tiszta fedőasztal; szellőző udvarrész**. A füstölős az üzemi oldalon áll, a vendégek a kaputól a pultig jutnak; Káel az átadónál dolgozik.

A bajhoz a túl korán nyitott füstölőajtótól a füst és bűz elérheti a vendégteret. Mentés: személyzeti leállítás, adagok letakarása, szellőztetés és a sor átvezetése a tiszta oldalra. A forró belsőt Káel nem járja be. Biztos kilépés a nyitott udvarkapun; a vendégeknek nem kell a füstölő előtt elhaladniuk. A 31 dobozos balesetét nem ismétli meg, annak kölcsönfelszerelése sértetlen marad.

## SQ09 — dombvidéki életmódtábor

Út: völgyi megálló → meglévő faluközi összekötő → javasolt dombvidéki lehajtó. Gabi szervező vezeti a kisbuszt; Káel munkáért utazik és vesz részt a fizetős programban. A lehajtótól rövid emelkedő séta; a falutól teljesen gyalog hosszú, előre jelzett alternatíva. Öt pont: **fogadópult; napellenzős kör; csendgyakorlat helye; szélárnyékos csomagpont; járműforduló**.

Dénes és a résztvevők a körben ülnek; Gabi a felszerelésnél áll. A kopott csatlakozó elengedésekor szél viszi a könnyű holmit a kerített legelő felé; a mentéshez gyalogkapu és gyűjtősáv kell. Gabi előbb leállít és szélárnyékba terel, utána engedi Káel három gyűjtőkörét. A folytatás kisebb ülőkör vagy záró tea. Kilépés a csomagponttól a fordulóhoz; Gabi visz vissza a völgyi megállóhoz. Nincs szakadék, új buszjárat vagy Káel által fizetett táborjegy.

## SQ10 — távoli erdei csendtúra

Út: völgyi megálló → javasolt erdei bekötő → gyülekező; Lídia túravezető vezeti az egyeztetett kisbuszt. A falutól gyalog hosszú kirándulás, a gyülekezőtől a lesig közepes séta. Öt pont: **gyülekező; jelölt ösvény; talajszinti fedett betekintő; másik csoport jelzőpontja; biztonságos várakozó**. Lídia elöl, Káel középen halad; senki nem kerül létrára vagy magaslesre.

A téves riasztás másik csoport túl korai jelzéséből ered; a pontok hallótávolságban, takarásban legyenek. Lídia a várakozónál tárgyjelekkel számol. Káel Bercellel a jelölt mellékíven visszahoz két várakozót, majd Lídia üzenetét személyesen átadja a jelzőponton. Folytatás az új csendablak vagy rövid visszakör; közeli vadállat nem szükséges. Kilépés a jelölt visszaúton a gyülekezőhöz, onnan Lídia fuvarja a völgyi megállóig. Ez nem város felé vezető rövidítés.

## Földrajzi önellenőrzés és átadás

- Lefedés: **10/10 SQ**, területileg **4 városi + 2 völgyi + 1 parti + 1 dombvidéki + 2 erdei** jelenet. Ez mellékszálmutató; a főszál **25 városi + 5 völgyi + 4 parti = 34** sora változatlan.
- Nagy egységek: **1 nagyváros, 2 falu, 2 külön erdő, 1 dombvidék**. A kertváros SlopCity része. Öt új `loc_` kisebb hely keletkezik, nagy régió egy sem.
- Útkapcsolat: az elfogadott város–parti falu, város–völgyi falu és faluközi út megmarad. A filmes sétaút, dombvidéki lehajtó és erdei bekötő **JAVASLAT**, nem új elfogadott közlekedési tény. A dombvidéknek és a távoli erdőnek nincs közvetlen önálló buszjárata.
- Ütközéspróba: új kapu vagy épületösszevonás nem köti össze a 19-es nyomdát a 20-as átadással; a 09/10 stúdióórája változatlan. Az SQ03 nem a szombati finálé; az SQ06 más foglalás. Egy fuvar vagy erdei ösvény sem teljesíti együtt a 22/25/26/27 vállalásait.
- Azonosítók és állapotok: a meglévő öt főhely ID-je megmarad. A javaslat Főnöki integrálást igényel az ISLAND.md helyszíntábláiba, közlekedési mutatójába és a főszáltól külön SQ-mutatóba; közös iratot ez a modul nem módosít.

Nyitott: a templom és a panzió végleges neve, a helyi eseményablakok pontos hossza, az ingyenes fuvarok találkozási rendje és a térkép gyalogos léptéke. Ellenőrizhető következő munkamenet: feliratozott útvonalrajz, majd tényleges jelenet esetén játékosbejárás és útidőmérés; addig minden bejárhatóság tervezett.
