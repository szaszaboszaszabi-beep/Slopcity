# SlopCity — tíz önálló mellékszál

**Állapot: részletes történeti és játékmeneti JAVASLAT.** A felhasználó tíz mellékszálat kért, négy megadott alaphelyzettel: papok kifigurázása, panziótakarítás közbeni rányitás és verekedés a domina nővel, koncert előtti backstage-húrszakadás, kocsmai kulázóverseny. Ezeket a [kánon F059 követelménye](../docs/story/CANON.json) és a [forrásszöveg](../docs/story/SOURCES.md) rögzíti. A további hat történet és minden új név, hely, jelenet, időérték, jutalom és minijáték megvitatandó munkaváltozat.

A csomagot a küldetés-, helyszín- és karaktermodul közösen dolgozta ki; a Főnök a tényleges lapokat illesztette össze. Ez dokumentáció, játszható jelenet vagy Unity-megvalósítás még nincs.

## A tíz történet

| Azonosító és teljes részletezés | Mi indul ártatlanul, és mi romlik el? | Eltérő játékhelyzet |
| --- | --- | --- |
| [SQ01 · Első sor a mennyországba](SQ01.md) | Káel pogácsáért és egy orgonabemutató nézői helyéért segít az adománygyűjtésen. A pap az ingyenes áldás köré elsőbbségi csomagot épít, Káel pedig felborítja a térdeplőhalmot a VIP-sor előtt. | Átjárónyitás, stabil ülésrend kialakítása, döntés a kordon és a közös első sor között; az atya kénytelen kimondani, miért is kér adományt. |
| [SQ02 · Ne zavarj, felmosok](SQ02.md) | Egy díjmentes mosásért vállalt takarítás közben Káel rányit a felnőtt BDSM párra. A kifelé terelésből, kocsitolásból és kidőlő paravánból folyosói balhé lesz. | Kötelező, ruhás, nem halálos verekedés Verával: ütés, védekezés, fogásból szabadulás. Utána a harc eredményétől függetlenül rendbe kell tenni a folyosót. |
| [SQ03 · Három húr a kezdésig](SQ03.md) | A kitalált Vakbélműszak beengedi Káelt a backstage-be. A táskapántja a gitárba akad, és közvetlenül kezdés előtt három húr szakad el. | Hatperces közös javítás saját cserehúrokkal; sikertelenségnél engedélyes kölcsöngitár, késés és elvesző koncertidő. Káel adogat, a zenész hangol. |
| [SQ04 · A porcelán bajnoka](SQ04.md) | A völgyi kocsmában egy ismeretlen részeg kihívja Káelt. Az ingyen nevezéstől elragadtatott főhős a verseny után a saját papírtrófeájával tömíti el a WC-t. | Két zárt fülkés, valódi székelőverseny abszurd pontozással; utána helyiséglezárás és takarítás. A győzelem sem oldoz fel a rendrakás alól. |
| [SQ05 · Fehéren, feketén, lilán](SQ05.md) | A közös mosókonyhában Káel egyetlen mosásba sűríti a külön kezelendő textileket. A polgári szertartás világos díszterítője elszíneződik. | Szétválogatás, elkülönített kezelés és tulajdonosi engedélyhez kötött pótlás; a megmaradt folt nem tüntethető el egy ügyes hazugsággal. |
| [SQ06 · A búcsúbeszéd előzenekara](SQ06.md) | Egy széllökés szétszórja a búcsúbeszédet, és kiderül, hogy a család koszorúja a kocsmai zenei délutánra jutott. | Lapgyűjtés és ellenőrzött sorrend, a koszorú visszahozása, szükség esetén a hozzátartozó által jóváhagyott rövid búcsú. Káel nem találhat ki életrajzot. |
| [SQ07 · Ez a szar szerepelt volna](SQ07.md) | Káel a városközeli erdőben túl alaposan takarít: eltünteti azt a műürüléket is, amelynek még a következő felvételben szerepelnie kellene. | Kellékrekonstrukció a folytonossági fotó alapján, szűkülő forgatási lehetőség és a végén valódi takarítás. A tisztaság itt előbb kár, aztán feladat. |
| [SQ08 · Füstbe ment a kóstoló](SQ08.md) | Káel az ingyen kóstoló reményében segít a parti füstölőnél, majd a tiltás ellenére kinyitja az ajtót. Füst és halszag tölti meg a vendégteret. | Vendégek kivezetése, fedett adagok mentése és rendezett újranyitás. A feladat a helyi kóstolóhely megmentése, külön a főszál 31-es szállításától. |
| [SQ09 · Engedd el, de előbb fogd meg](SQ09.md) | A dombvidéki fizetős elvonuláson a rossz csatlakozót elengedi a szél. A guru mindenáron spirituális folyamatként magyarázza a széteső tábort. | Szélárnyékba költözés, szétszórt holmik mentése és a program helyének kiválasztása; a tényleges munkát a szervező és Káel végzi. |
| [SQ10 · Csendszolgálati közlemény](SQ10.md) | A távoli erdőben egy másik csoport rosszkor adott jelzése felborítja a csendtúrát. A leghangosabban a csend megszállottja tiltakozik. | Létszámellenőrzés, jelzések tisztázása és a csoport összerendezése; döntés a folytatás és a közös visszatérés között. |

## Hogyan illeszkednek a főszálhoz?

Az alábbi működés **szerzői javaslat**, nem utólag elfogadott főszálmódosítás. Mind a tíz munka a főszál 02 **vagy** 03 első teljesítése után válik felvehetővé. Nem kell hozzájuk az új parti 31–34 ág vagy egy másik mellékszál. A nyitányban az 01 utáni két megbízás így megmarad. A térképen látható feladat nem jelent egyszerre tíz elvállalt műszakot: a játékos az adott helyen külön mond igent a munkára.

A 22, 25, 26 vagy 27 bármelyikének teljesítése lezárja a hétköznapi SQ-kat is. A még fel nem vett feladat egyszerűen elérhetetlenné válik. A félbehagyott helyzetnél az illetékes NPC átveszi a megmaradt munkát, és a napló a tényleges részteljesítést rögzíti. Nem teleportál vissza Káel, és a főszál fináléja sem vár végtelenül egy félkész felmosásra. A végleges vállalás előtt ezt előre közölni kell.

Az SQ-k egymástól függetlenek; egyet sem kell végigvinni valamelyik másikért. Egyetlen siker, kudarc vagy helyi konfliktus sem írja át a [főszál 34 küldetésének előfeltételeit, kizárásait és négy befejezését](../MainQuestLine/KULDETESEK.json). A helyi koncertvendég-helyek csak a saját, korábbi eseményre érvényesek. Nincs mellékszálból származó Vakáram-belépő, Takony-ajánlás, kész demó, szombati fellépési hely vagy visszanyitott kizárás. A 11 és 15 kemény határidejét a mellékszál nem fogyasztja rejtett globális időként.

## Közös írói és játszhatósági szabályok

- Káel a munkát tényleg megpróbálja elvégezni. Hét bonyodalom saját rossz döntéséből ered; az SQ06, SQ09 és SQ10 külső eseménnyel indul. A konkrét bajt mind a tíz esetben kötelező kárenyhítés követi.
- Nem vásárol felszerelést, cserehúrt vagy bocsánatot. Minden szükséges pótlás a tulajdonos engedélyével, kölcsönnel, meglévő tartalékból vagy munkával hozzáférhető. A vidéki eljutáshoz munkával viszonzott fuvar is van; az autót más vezeti.
- A kínos végeredmény nem teszi sértődötté vagy hirtelen bölccsé. Káel a kritikát poénra fordítja, ragaszkodik a saját magyarázatához, közben tovább dolgozik.
- Minden lap tartalmaz konkrét célokat, minijáték-bemenetet és visszajelzést, segített változatot, három helyi kimenetet, egyszeri jutalmat, párbeszédet, checkpointot, félbehagyási szabályt és elfogadási próbát.
- Az egyszeri jutalmat és a már megtörtént bajt menteni kell. Újratöltés nem termel második jutalmat, végtelen cserehúrt vagy újabb teljes versenynevezést. Hiányzó kötelező kelléket a jelenetgazda pótol, illetve mindig elérhető egy részleges átadás.
- A papos és gurus jelenet konkrét szereplői pózokon nevet. A hozzátartozók, segítők, vendégek és lakók gyakorlati célokat követnek. A világban továbbra sincs beszélő állat, szörny vagy természetfölötti megoldás.

## Kapcsolódó csomagok és nyitott döntések

A [helyszíncsomag](HELYSZINEK.md) tíz útvonalat és munkateret ír le: négy városi, két völgyi, egy parti, egy dombvidéki és két külön erdei feladat. A [szereplőcsomag](SZEREPLOK.md) a motivációkat, beszédmódokat és további választható sorokat tartalmazza. A [géppel olvasható mutató](KULDETESEK.json) az azonosítókat, főszálkapukat és lokális kimeneteket rögzíti. Az [ellenőrzési jegyzőkönyv](ELLENORZES.md) különíti el a dokumentáció ellenőrzését a későbbi játékpróbától.

Elbírálásra vár a tíz történet pontos lefolyása, az új nevek, a minijátékok nehézsége, a helyi időkeretek, a falusias beszéd erőssége és a jutalmak mértéke. A következő értelmes lépés a tíz teljes lap tartalmi elbírálása; utána készülhet jelenetenként gyártási terv. Az eredeti főszál nyitott döntései a [rövid állapotban](../docs/story/STATE.md) megmaradnak.
