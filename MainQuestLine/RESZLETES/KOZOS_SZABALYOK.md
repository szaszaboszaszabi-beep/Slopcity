# A 34 küldetés közös fejlesztési szerződése

**Státusz: részletes, enginefüggetlen fejlesztési javaslat; nem implementáció és nem új kánon.** A történeti tények mérvadó forrása a [CANON.json](../../docs/story/CANON.json), a 34 csomópont előfeltételeinek és kizárásainak egyetlen mérvadó forrása a [KULDETESEK.json](../KULDETESEK.json), az ágak emberileg olvasható magyarázata a [README](../README.md). Ez a szerződés azok működtetésére tesz konkrét javaslatot. A számozott jelenetvázlatok és az új Q-lapok továbbra is történeti munkaváltozatok. E dokumentum minden új idő-, interakció-, adat-, kamera-, hang- és tesztmegoldása **javaslat**, akkor is, ha az egyértelmű végrehajthatóság kedvéért kötelező módban fogalmaz.

A kapcsolódó [FEJLESZTESI_ADATOK.json](FEJLESZTESI_ADATOK.json) 34 rekordos manifest, nem második küldetésgráf. Egy Q-lap `Q01.md` alakú fájlnévvel kapcsolódik a forrásbeli `"01"` azonosítóhoz. A manifest `graph_ref.quest_id` alapján kell kikeresni az eredeti rekordot; abban marad a `requires`, `excludes`, `hardFail` és `final`. A `giver` és a kezdő nullás quest id változatlan. A `region` stabil entitásazonosító: `city_slop_city`, `village_02` vagy `village_01`; egy falunév sem válik ettől elfogadottá. A 17 `loc_` helyszín forrása az [ISLAND.md](../../docs/story/ISLAND.md), ezek tervezeti azonosítók.

## 1. Az egyedi Q-lap átadási szerkezete — javaslat

Minden lap a saját küldetését teszi játszhatóvá, az alábbi konkrét tartalommal. A [SZERZOI_BRIEF.md](SZERZOI_BRIEF.md) egységes 13 fejezete a kötelező szerkesztési keret; az alábbi pontok tartalmi lefedettséget írnak elő, nem második fejezetszámozást. A közös részt hivatkozás váltja ki; egyedi helyzetekben azonban névvel meg kell adni a visszaállítandó tárgyat, NPC-t, fázist és naplóüzenetet.

1. Alapadatok, státusz, forrásjelenet, változatlan id/cím/giver, `graph_ref`, helyszínek; becsült játékidő kizárólag munkaráfordítási adatként.
2. Káel célja, a vállalt munka és a tényleges tét; mit kap szívességért, és kinek miért éri meg ezt adni.
3. NPC-, tárgy- és interakciópontok helyszínenként; bejárható kapcsolatok, megközelíthetőség, közös tárgy használata és tulajdonosa.
4. Elfogadás, visszalépés és minden maradandó választás előzetes, konkrét figyelmeztetése.
5. Fázistábla: `phase_id`, belépési feltétel, játékoscél, tényleges interakció, érzékelhető változás, kibocsátott esemény, következő fázis és checkpoint. A „beszélgetés” önmagában nem játékoscél: derüljön ki, kihez, miről és milyen eredményért kell szólni.
6. Egy konkrét baj, forrása (`kael`/`external`), Káel helyrehozási kísérlete és megengedett alternatívák. Kötelező a baj utáni munka; a választás nem ugorhatja át jutalomért.
7. Végigjátszható jelenetdialógus, stabil sor- és választásazonosítókkal, feltételezett ágakkal és az elutasítás/visszatérés szövegével. A helyieknek saját feladatuk és határuk van.
8. UI, konkrét naplóbejegyzések, figyelmeztetés, felirat és érthető tárgyjelzés.
9. Kimeneti események és facts, jutalom, kizárás/foglalás/finálé globális hatása és deduplikációja.
10. Mentés, checkpoint, távozás/visszatérés, újrapróba, elvesző vagy felcserélt tárgy, elérhetetlen NPC és félbeszakított átadás pontos helyi kezelése.
11. Assetigény, hang, animáció és kamera; ez megrendelési lista, nem létező asset igazolása.
12. A küldetéshez tartozó hozzáférhetőség és tartalomflag-ek.
13. A szerzői brief szerint 6–12 **küldetésspecifikus** elfogadási próba, köztük a konkrét baj és legalább egy megszakítás/visszatérés ellenőrzése. A páronkénti kizárásoknak és fináléknak saját negatív próbájuk is legyen.
14. Nyitott alkotói döntések, becslések és másik modulra váró egyeztetések.

Legalább néhány érdemi táblázat kell, ahol a fázisok, dialóguságak vagy tesztek ettől jobban ellenőrizhetők. Egy másik küldetés tárgyneveinek kicserélése nem tekinthető részletes kidolgozásnak.

## 2. Állapotmodell és azonosítók — javaslat

Egy küldetés állapota `quest.<id>.status`, helyi lépése `quest.<id>.phase`, javítási újrapróbája `quest.<id>.attempt`. Az id két számjegy, szövegként tárolva. Egy fázis helyi azonosítója például `Q15.P03`, egy dialógussoré `Q15.D012`, választásé `Q15.C02`; a meglévő világentitásokat ezek nem nevezik át. Új prop helyi tervezeti kulcsa `prop.15.cloakroom_key`; közös tárgy a közös erőforrásjegyzékben kap egyetlen referenciát, nem küldetésenként külön példányt.

| `status` | Pontos jelentés | Megengedett továbblépés |
| --- | --- | --- |
| `locked` | A forrásbeli előfeltétel még nem teljesült. A napló külön megmondja, ha egy előfeltétel már végleg lehetetlen. | `available`; közvetlen kizáráskor `excluded`; szombati lezáráskor `closed_by_reservation` |
| `available` | Az előfeltétel teljes, nincs végleges tiltás. Az ajánlat meghallgatható, aktív munkák mellett is. | `active` elfogadással; `excluded`; `closed_by_reservation` |
| `active` | Elfogadott, folyamatban levő munka. A játékosnak egy követhető célja van. | Konkrét bajkor `recovery`; teljesítés csak a baj és a javítás bizonyított végrehajtása után; csak 11/15 lehet `failed` |
| `recovery` | A baj már megtörtént, Káel a kár enyhítésén dolgozik. Ez nem büntető pontszám és nem bukás. | Sikeres javításkor `active` a lezáró fázissal, vagy ugyanazon tranzakcióban `completed`; csak 11/15 lehet `failed` |
| `completed` | A vállalt munka a jelenetben meghatározott módon befejeződött. A `requires` kizárólag ezt számolja sikernek. | Terminális az adott mentési történetben. |
| `failed` | A 11 vagy a 15 látható határideje lejárt; az eredeti lehetőség végleg elvész. | Terminális; a későbbi udvarias kárenyhítés nem módosítja sikerre. |
| `excluded` | Egy sikeres másik csomópont forrásbeli `excludes` listája ezt kizárta. | Terminális; az okot és kiváltó id-t megőrzi. |
| `closed_by_reservation` | Másik végleges szombati vállalás lezárta a hátralevő munkát/finálét. | Terminális; megőrzi a kiválasztott foglalás id-jét. |

A `suspended` nem kilencedik státusz. Távozáskor az `active` vagy `recovery` megmarad, mellé `suspended=true`, a jelenet és a cél megőrződik. Visszatéréskor a flag törlődik. Az ajánlat visszautasítása `available` marad, nem `failed`. Az elfogadás utáni „most máshová megyek” szüneteltet. Egy még következmény nélküli előkészítést kifejezett „előkészítés visszaállítása” vihet vissza `available` állapotba; baj után kizárólag helyi checkpointból ismételhető a javítás. E visszaállítás nem törölhet már megkapott globális eredményt.

Minden küldetésben kötelező nyom: `trouble_started` és utána `recovery_completed`; a teljesítési ellenőrzés elutasítja az ezeket megkerülő beszélgetést. A konkrét baj lehet rövid, egy fázisnyi esemény. Nem kell minden hibát ügyességi minijátékká alakítani. Az `external` azt jelöli, honnan indul a fő baj; a 28 például külső késéssel indul, de Káel a rossz pakolással tovább ront rajta. A 12-nél Káel villára lépve szétszakítja a szőnyeget, a rossz anyagállapot a körülmény, ezért a manifestben `kael`.

**A kötelező baj aktiválója egyszeri, világosan megadott jelenetesemény.** A játékosnak nem kell szándékosan rossz fedőt keresnie, jegyet elrontania, kocsonyát melegítenie vagy a visszacsatolást felhangosítania ahhoz, hogy a történet továbbengedje. Egy rendes célinterakció — például „előkészítem a tálalást” — belépteti a jelenetet, Káel történeti melléfogása láthatóan megtörténik, majd irányítható helyrehozás következik. A lap megnevezi a belépési eseményt és egyszeri kulcsát; betöltés vagy helyi újrapróba a kárt állítja helyre, nem ismétli és halmozza az újabb károkozást. A játékos mozgástere a megközelítés, a javítás és az elköteleződés. A vázlat valódi választásait — különösen 11/15 és 28/29 — nem válthatja ki automatikus rossz döntés. A 11/15-ben a baj egyszer bekövetkezik, az arra adott döntés sikert vagy látható bukást hoz; 28/29-ben a kijavított helyzet után a játékos választja az endinget.

**Kiértékelés sorrendje:** már terminális állapot megőrzése → ugyanazon tranzakció közvetlen `excludes` hatása → szombati lezárás → forrásbeli előfeltétel → átmeneti interakció-/erőforrás-foglalás. Ettől egy befejezett 02 nem lesz utólag „lezárt”, a végleg elbukott 11 nem válik „kizárttá”, és egy közvetlenül kizárt 25 oka sem vész el a szombati általános lezárásban. Egy zárt leszármazott nem kap mesterséges sikert vagy bukást: például `11.failed` mellett a 18 és 22 marad `locked`, `lock_reason=failed_prerequisite:11`; később a szombati vállalás ezeket lezárhatja. Nem kell minden távoli leszármazottat a forrásbeli `excludes` listába felvenni.

## 3. A gráf kiértékelése — a meglévő jelentés végrehajtási javaslata

`requires=[]` a nyitány. Máskor a külső lista **VAGY**, egy belső lista **ÉS**. Kizárólag `completed` számít; az aktív, elbukott, kizárt, csak felajánlott vagy foglalással lezárt feladat nem. Képletként: `any(all(status[p] == completed for p in group) for group in requires)`. A vizsgálatot a forrásrekordon kell elvégezni, nem a manifest facts listáján és nem a Q-lap prózáján.

- A 08-nál a 04 **vagy** 07 elég; nem kell mindkettő.
- A 22-höz 18 **és** (12 **vagy** 21) kell. A kocsi alternatívája nem ad automatikusan 12-sikert.
- A 23-nál a 09+20, a 17+20 vagy a 34 bármelyik teljes csoportja elég. A 34 nem igényli utólag a 09-et, 17-et vagy 20-at.
- A 26-nál 15 **és** 24 kell; a 27-nél 21 **és** 02 **és** 03. Az egyik kapcsolatuk önmagában kevés.
- A 34-nél 32 **és** 33 kell. A 32 és 33 egymást nem előfeltételezi.

A kizárás mindig a kizáró küldetés **sikeres teljesítésének** része. Ajánlat meghallgatása, elfogadás, próba, helyszínre lépés, tárgy kézbevétele vagy soft hiba önmagában nem zárja le a párját. A 11 és 15 bukása csak saját leszármazottaik sikerfeltételét teszi elérhetetlenné; a parti ág és Bori vendéghelye megmarad. A gráfban nem szereplő „jó hírnév”, pénzegyenleg, hangszeres ügyesség, tájszólás megértése vagy rejtett udvariassági pont nem kerülhet új `requires` feltételként a rendszerbe.

## 4. Események, facts és egyszeri jóváírás — javaslat

Eseménytípus: `evt.quest.<id>.<verb>`, például `evt.quest.02.completed`, `evt.quest.15.trouble_started`, `evt.quest.34.recovery_completed`. Közös események: `unlocked`, `accepted`, `phase_changed`, `trouble_started`, `recovery_completed`, `completed`, továbbá kizárólag 11/15 esetén `failed`. A globális események: `evt.story.coastal_unlocked`, `evt.story.reservation_committed`, `evt.story.ending_selected`. A Q-lap rövid aliasa csak akkor használható, ha mellette megadja e közös eseményre a megfeleltetést.

Egy esemény minimális adata: `event_id`, `type`, `playthrough_id`, `quest_id` vagy null, `phase_id`, `attempt`, `sequence`, `transaction_id`, `payload`. A `sequence` monoton nő egy mentési ágon; a rendszeróra csak technikai hibakeresési metaadat, játékszabály nem. `event_id` egyszeri példányazonosító, a `type` ismétlődhet helyi újrapróbában. A terminális teljesítés deduplikációs kulcsa mentési ágon belül `quest.<id>.completion`; egy 31-feloldásé `quest.31.unlocked`.

Eredménykulcs: `fact.<id>.<snake_case>`. A `fact.<id>.completed` csak a `status=completed` tükrözött, újraszámítható eredménye, nem második sikerforrás. A konkrét eredmény például `fact.21.cart_restored=true`; a manifest felsorolja a befejezéskor kiosztandó kimeneteket. Fázis közben használt darabszámok és ideiglenes letétek a `quest.<id>.local` alatt élnek; nem szabad korán kiadni velük egy teljesítési factet. Feltételes fináléfacts csak a választott kimenetre íródnak.

**Teljesítési tranzakció:** az előfeltétel, fázis, konkrét baj és javítás ellenőrzése → küldetés `completed` → eredményfacts és jutalomledger → közvetlen kizárások → speciális globális hatás → új elérhetőségek → egyetlen menthető commit. Ha bármi hibázik, az egész marad a commit előtti állapotban; a párbeszéd a lezáró mondat előtt folytatható. Nem maradhat olyan mentés, ahol a jutalom megvan, de a küldetés nem teljesült. A `reward_ledger[quest.<id>.completion]` tartalmazza a már kiosztott vendégjogot, tárgyjogosultságot vagy szívességet; ismételt NPC-megszólítás és esemény-visszajátszás nem duplázza ezeket.

A hanganyag, programlap és vendégjegy történeti **jogosultság**, nem szabadon sokszorozható gazdasági valuta. A másolat nem még egy fellépési jog. Egy koncertre eljutás költsége megengedett; sem felszerelést, sem stúdióidőt, sem fellépést nem kell vagy lehet kötelező pénzes megoldásként megvenni. A 29 két későbbi műszakja E2-ben megőrzött szívességtartozás, nem automatikusan új küldetés és nem pénzbüntetés.

## 5. A három páros döntés — javasolt commitpontok

| Pár, közös erőforrás | Mit lehet párhuzamosan megtenni? | Végleges commitpont és hatása | Megszakítás/baj kezelése |
| --- | --- | --- | --- |
| 09 / 10; `shared.studio_slot` | Mindkét ajánlat és anyag megtekinthető. A közös órába egyszerre csak egy felvételi jelenet léphet. | A kiválasztott anyag használható mentése és jóváhagyott átadása: választott feladat `completed`, slot `spent_by=09` vagy `10`, párja `excluded`. | Félbehagyott felvétel nem fogyaszt második órát és nem bukás. Ugyanazt a helyi munkát folytatják/ismétlik. A 10 után a 17 visszahallgatásához nem kell új ingyenóra. |
| 19 / 20; `shared.friday_handoff_window` | Mindkét hely, időpont és ajánlat megismerhető. Az eredeti feltételek szerint feloldható mindkettő. | A 19-ben a név tényleges levétele és az eredeti visszaadása; a 20-ban mindkét névre szóló átadás lezárása. Siker kizárja a másikat. | A pénteki 16:30–16:45 történeti ablak választási tét; nem valós idejű sprint. Félbeszakított, részleges átadás még nem teljesítés. A második megbízást a játék nem végzi el és nem jutalmazza meg helyette. |
| 23 / 24; `shared.city_application` | Mindkét ajánlat meghallgatható, a források bemutathatók. | 23: meghallgatás és munka után a nagytermi jelentkezés tényleges rögzítése. 24: a javított előtéri programlap jóváhagyott kiadása. A másik `excluded`. | A 23 lejátszás előtti fecsegése vagy a 24 hibás ragasztása soft baj. A pár nem záródik le a helyrehozás előtt. |

Mindhárom esetben az utolsó interakció előtt külön, konkrét szöveg mondja meg a másik id-t és elvesző lehetőséget. Példák: „A megmentett kazettára használjuk az egyetlen ingyenórát. A 09 élő felvétele ezután nem készülhet el.”; „Az előtéri jelentkezés kiadása lezárja a 23 nagytermi jelentkezést, a parti ajánlással együtt.” A „folytatod?” önmagában kevés.

A foglalási token nem egyenlő kizárással. A kiválasztott jelenet közben az ellenoldal státusza továbbra is `available` lehet, de az azonos erőforrásra a UI ezt jelzi: „A közös stúdióban a 09 előkészítése folyik; befejezés vagy az előkészítés visszaállítása szükséges.” Baj után a jelenet biztonságosan félbehagyható; az átmeneti tárgyi lefoglalást el kell engedni, a logikai jelenet-intent és a fázis megmarad. Másik ág véglegesítéséhez a folyó jelenet lokális, jutalom nélküli előkészítési checkpointját kifejezetten vissza kell állítani. Ez erőforráskezelés, nem új gráfelőfeltétel és nem második ingyenóra. Nem lehet egyszerre két jelenet befejezetlen fizikai tárgyát ugyanarra a tárgyra írni.

A 19 sikere csak a 20-ból jövő ajánlást veszi el. Ha a 24 még nincs teljesítve és szombati vállalás sincs, 34 továbbra is nyithatja a 23-at. A 24 sikere ezt az alternatívát is lezárja. Másik településre átutazás vagy két programlap megőrzése nem kerüli meg a kizárást.

## 6. Visszafordíthatatlan szombati foglalás — javaslat

A globális `reservation` értéke kezdetben null, utána pontosan egy a `22`, `25`, `26`, `27` értékekből. Csak a kiválasztott feladat **teljesítése** írja, nem az ajánlat vagy az elfogadás. Az ajánlatok előkészíthetők, a bajok helyrehozhatók a végleges igen előtt. A választás utáni finálé: 22 → 30; 25 → 28; 26 → 29; 27 azonnal E4. Nem új függőséglista: ez a forrásgráf és a `semantics.reservation` gyakorlati következménye.

**A commit előtti képernyőn/naplóban:** választott koncerthely és pontos szerep; a vállalt munka; a többi elérhető és még zárt szombati ajánlat neve; az összes lezáruló, befejezetlen hétköznapi küldetés id-je; a parti 31–34 is; a kiválasztott finálé; a „még visszamegyek dolgozni” lehetőség. Ha a 27-et választja, a szöveg azt is kimondja, hogy ezzel a játék E4-gyel véget ér. A lista olvasható marad, a megerősítés nem időzített.

**Egyetlen atomi tranzakció:**

1. Még mindig null-e a `reservation`, teljesül-e a választott küldetés eredeti előfeltétele, megvolt-e a baj és javítás, nincs-e közvetlen kizárás? A UI korábbi állapotát nem szabad igaznak feltételezni.
2. A választott küldetés teljesítése, `reservation=<id>`, a forrásbeli `excludes` szerinti három másik foglalás kizárása, jutalmak egyszeri rögzítése.
3. Minden további, még nem terminális küldetés `closed_by_reservation`, kivéve a választott foglalás saját fináléját. Ez lezárja a 01–21, 23–24, 31–34 maradék munkáit és a nem választott 28/29/30-at is. A már `completed`, `failed` vagy `excluded` rekordok érintetlenek maradnak. Megkezdett hétköznapi munkák tárgyai biztonságos tulajdonosi letétbe kerülnek, a helyi NPC-/prop-foglalások felszabadulnak; ezt a napló felsorolja.
4. A választott finálé elérhetőségének kiértékelése. A 27-nél `endingselected=E4`, a két karszalag és a nézőtéri jelenet kimenete ugyanebben a commitban rögzül, további feladat nem nyílik.
5. `evt.story.reservation_committed`, automatikus mentés és egyetlen érthető naplóösszefoglaló. Ismételt kattintás vagy újraküldött esemény ugyanazt a commitot adja vissza.

Commit közbeni kilépés után vagy a teljes régi, vagy a teljes új állapot töltődik be. A 22 kiválasztása után nem lehet „csak még egy parti munkát” befejezni; a 25 után nem lehet 27-tel megkerülni a 28-at. Korábbi kézi mentés betöltése új alternatív történetet tesz játszhatóvá, az aktuális történeten belüli visszavonó gomb nincs.

## 7. A parti ág biztos nyitása — javaslat

A 02 vagy 03 **első sikeres** teljesítési tranzakciójában ellenőrizni kell: létezik-e már a `quest.31.unlocked` deduplikációs kulcs? Ha nincs, rögzítése mellett a 31 elérhetőségét kiértékeljük, Bori üzenetét a naplóba írjuk és `evt.story.coastal_unlocked` eseményt adunk. Ez akkor is megtörténik, ha Bori nincs a közelben vagy éppen más NPC beszél. Az üzenet az aktuális dialógus után jelenik meg, de a feladat elérhetővé válása nem vár a hang lejátszására. A 02+03 párhuzamosan sorba állított sikeres eseménye sem küldhet két üzenetet.

01 teljesítése önmagában kizárólag 02-t és 03-at nyitja. A 31 feloldásához nincs extra boltlátogatás, Pista-találkozás, elfogadott faluházi foglalás vagy véletlen telefonhívás. A 31 teljesítése szabad döntés. Sikerére 32 és 33 együtt elérhető; bármelyik előbb teljesíthető, a másik aktív maradhat. 34 csak mindkettő után elérhető. 34 sikerének kimenete a teljes felvétel **és** a személyes ajánlás; a videó puszta felvétele még nem helyettesíti a munka lezárását.

A 34 a 23 harmadik alternatív előfeltétel-csoportját elégíti ki. Nem állítja `completed`-re a 09/17/20-at, nem adja vissza a 11/15 elbukott helyét, nem törli a 24 kizárását, és nem bont fel szombati vállalást. Ha 23 már kizárt, a 34 helyi munkája a szombati foglalás előtt még befejezhető, de a nagytermi jelentkezés lezártságát előre jelzi a napló. Az ajánlás megérkezése ilyenkor nem hamis új feladatértesítés.

## 8. Explicit fináléválasztás: `endingselected` — javaslat

A forrás `final` mezője **megengedett kimenetek halmaza**, nem utasítás minden felsorolt vég automatikus kiosztására. Egy globális `endingselected` mező létezik: kezdetben null, lezáráskor pontosan egy `E1`, `E2`, `E3`, `E4`. Mellé `ending_source_quest` és a választásazonosító kerül. Az első érvényes, finálét lezáró tranzakció írja; egy másik ending ismételt callbackje nem írhatja felül.

| Küldetés | Végső választás és előzetesen közölt ár | Lezáró adat |
| --- | --- | --- |
| 27 | A szomszéd kísérése, név szerinti belépés és közönség választása a fellépések helyett. | A 27 foglalásával és teljesítésével együtt `endingselected=E4`. |
| 28 | A tokok rendberakása után „megtartjuk az egy saját számot” vagy „átadjuk a sávot a vendégek beállásának”. Mindkét út munkával előkészített döntés. | Előbbi `E1`, utóbbi `E4`; a beállítás és a kiválasztott zárójelenet befejezésekor egyetlen commit. |
| 29 | A kabátok és jelzés rendezése után „a barátok átveszik a pultot, két következő műszakot vállalok” vagy „személyesen végigviszem a pultot, a Takony idejét elengedem”. | Előbbi `E2` és pontosan két megőrzött szívességtartozás, utóbbi `E4` és Nixara vendéghelye. |
| 30 | A közönség és hangfal elrendezésének megmentése, a helyi koncert végigvitele. Az eső nem ad külön bukást. | `E3`; a városi Vakáramot ezen a történeti ágon kihagyják. |

A 28/29 a választás előtt nem `completed`, és az E4 nem ügyességi hibáért kiosztott vigaszdíj. A játék nem következtet arra, hogy a játékos milyen jó zenész, milyen gyorsan olvas, vagy hány mellékmunkát végzett. Egy sikertelen pakolási kísérlet `recovery` állapotban tartja a jelenetet, nem választ helyette végkifejletet. A kiválasztott végső jelenetet akadálymentesített bemutatás vagy átugrás ugyanazzal a kimenettel fejezi be.

## 9. Időkezelés és a két hard fail — konkrét javaslat

Nincs rejtett faliórás, gépsebességhez, FPS-hez, játékidőhöz vagy offline eltelt időhöz kötött büntetés. Az idő **jelenethez kötött, diszkrét szimulációs idő**. A történeti órák a helyzetet magyarázzák; nem egy folyamatosan ketyegő, minden küldetést egyszerre lejárató naptár részei. A szabadsorrendű hétköznapi munkák között nincs rejtett napváltás. Szombatra a végleges vállalás commitja léptet.

Csak a 11 és 15 rendelkezik bukást okozó számlálóval. Az ajánlat meghallgatása közli a zárást, a számláló a konkrét baj kezdetén rögzül. Az aktív munkán belül csak **előre jelzett költségű és jóváhagyott cselekvés** változtatja; a cselekvés motorikus végrehajtási sebessége nem. Határidőre a név szerinti aláírás/átadás már legyen kész: a zárás időpontjával egyenlő vagy későbbi állapot bukás. A megerősítés ezt a határesetet is elmondja.

| Jelenet | Kezdet, határ, konkrét javasolt költség | Biztos sikerpélda | Tájékozott bukáspélda és látható kár |
| --- | --- | --- | --- |
| 11 | Fuvarmegálláskor 17:50; zárás 18:00. Gyalogút 5 szimulációs perc, aláírás 1. Rekesz lehordása 2/rekesz, 6 rekesz; továbbutazás 2, aláírás 1. | Gyalog indul → 17:55 érkezés → 17:56 aláírás → `completed`. | Előre „6 rekesz, legalább 12 perc; így nem érsz oda zárás előtt”. Az ötödik rekesz után 18:00-kor `failed`; a táncosok átveszik a termet és az udvart, 18/22/30 sikerlánca és E3 elvész. A további udvarias segítség nem adja vissza. |
| 15 | Kulcs leesésekor 19:50; váltás 20:00. Állványok eltolása 2 perc, kulcs keresése 3, név szerinti átadás 1. Kabátonkénti lassú út legalább 12, utána átadás 1. | Állványok eltolása → kulcs → 19:56 átadás; a határidő teljesült, a számláló leáll. Káel ezután felmos, és a munka `completed`. | Előre „a kabátonkénti út túlmegy a váltáson”. 20:00-kor a tartalék saját kulccsal átveszi a ruhatárat, `failed`; 26/29 és E2 elvész. A kulcs ettől még visszakerülhet a tulajdonoshoz. |

E számok **hangolási becslések**, nem valós útvonalból vagy animációból mért adatok. A hatperces sikerutak kényelmesen az ablakon belül vannak; a későbbi tér- és animációterv ezt a döntési különbséget őrizze meg. Ne legyen olyan motoros teszt, ahol a megfelelő megoldás lassabb végrehajtása miatt bukik a játékos. A 11-nél a megállás és a késés veszélye maga a konkrét baj; a döntés a helyrehozás módja. A 15-nél az ingyenes zsinór szakadása a fő baj, az állványos megoldás a vállalt javítás.

**Szünet, szövegolvasás, utazás, checkpoint:**

- Menü, térkép, napló, feliratolvasás, párbeszédválasz, hozzáférhetőségi beállítás, alt-tab, mentés, betöltés és cutscene nem fogyaszt szimulációs percet. Ismételt megvizsgálás sem fogyaszt, ha nincs külön közölt időigényes művelet.
- Egy művelet ára a kijelzett választás része, nem a tárgy megérintésének mellékhatása. Megerősítés után a költség egyszer vonódik le; animáció- vagy belépési callback nem számolhatja újra.
- A hétköznapi busz/fuvar a földrajzi kapcsolatot mutatja. A parti/völgyi hangulati útbecslések nem a 11/15 számlálójának költségei. Nincs váratlan „utolsó busz” bukás. A 11 konkrét, ötperces gyalogútja viszont kijelzett művelet, ezt egy utazás-átugrás sem teszi nullává.
- Az aktív határidős helyszínről távozás szünetelteti annak **helyi** szimulációját; a napló megőrzi a hátralevő perceket. A játék világosan írja: „Felfüggesztve: visszatéréskor 7 szimulációs perc marad.” Másik munka nem rejtett időadó ezen a vignettán. Ez tudatos játszhatósági javaslat, nem egy új történeti útvonal.
- Checkpoint visszaállításakor a helyi óra, az elköltött művelettokenek és a tárgyállapot együtt áll vissza. Normál mentés/betöltés az aktuális értéket tartja, nem tölt új tíz percet. Elbukás után a jelenet helyi újrapróbája nem nyitja vissza az ágat; korábbi külön mentés tölthető be.
- A 19/20 történeti negyedórája csak közös átadási erőforrás; nincs harmadik, globális, járkálástól kiváltott hard fail. A 28 beállási kapkodása és a 29 eltelő sávja szintén elbeszélt tét; a végkimenethez explicit döntés kell.

## 10. Párhuzamos munka, NPC és közös tárgy — javaslat

Több quest lehet egyszerre `active`/`recovery`. A UI egy követett célt mutat nagyban, a többit a naplóban; a cél átkapcsolása sem időt, sem jutalmat, sem kizárást nem okoz. Az NPC nem válik két példánnyá azért, mert két munkában érintett. Párbeszéd elején egy interakciós foglalás jár az adott NPC-re; ha több munkája nyitott, választható feladatmenü jelenik meg, a megerősített témához kapcsolt jelenet folytatódik.

A találkozásjelző külön bemutatási adat, nem új főszálas előfeltétel. A már létező stabil azonosítók változatlanok, Borié `char_roommate`, Tárnoké `char_tarnok`, Kecskéé `char_kecske`, Kádéé `char_kade`, Nixaráé `char_nixara`; az új mellékalakok azonosítója csak megjelölt tervezeti javaslat lehet. Az `encountered.<actor_ref>` dönti el a bemutatkozó vagy visszatérő megszólítást. A 03 → parti34 → 23 úton Tárnok és Nóri személyes ismeretsége nem feltételezhető; a 29-ben Tárnok/Kecske, a 30-ban Kecske szintén megjelenhet először. Bemutatkozásuk nem kér visszamenőleges küldetést.

| Erőforrás | Jogosult használat és megőrzött adat | Ütközés feloldása |
| --- | --- | --- |
| `shared.cart` | A 08-ban kölcsönkapott, 21-ben helyreállított **ugyanaz** a kézikocsi. Tulajdonos a lakóközösség, nem Káel. 22-ben a helyi dobogólap mozgatását segítheti. | A 08 folyó állapota és a 21 eredménye egy tárgyrekordot használ. 22 csak a forrásbeli 21-siker alternatíváján keresztül kapja e jogosultságot. 12-sikerrel a kocsi helyett a szőnyeg használható. |
| `shared.studio_slot` | A 04 hozta egyetlen ingyenóra; 09/10 közös felhasználás; 17 nem új felvételi óra. | Előkészítési intent és egyetlen commit; két kérésnél az első érvényes commit nyer, a második értelmes kizárási választ kap. |
| `shared.valley_speaker` | 18 végén a helyi segítő kamrájában, 22/30-ra rendelkezésre álló kölcsön hangfal. | Nem kell Káel hátizsákjában lennie a `18.completed` tényhez. A 22-höz a rögzített tulajdonosi letétből adják át. |
| `shared.audio_submission` | 09 élő anyaga, 17 tisztázott másolata vagy 34 teljes felvétele, mindegyik saját eredettel és engedéllyel. | A 23 az elégséges forráscsoportot használja, nem fogyasztja el az eredeti fájlt. Egy másolat sem adhat sikert a másik forrásküldetésnek. |
| `shared.named_guest_places` | A 20 konyhás borítékjai, a 21/27 Bori-féle helyek és a 29 Nixara-féle helye külön jogosultságtípusok. | Név+forrás+felhasználási jog megőrzése. Előtéri jegy, ruhatári cédula és nagytermi vendéghely nem cserélhető fel. |
| `shared.friday_handoff_window`, `shared.city_application`, `reservation` | A fent leírt személyes vállalások, a tárgyaktól külön tárolva. | Fizikai másolat vagy gyors utazás nem bontja fel a már sikerrel rögzített választást. |

Rövid NPC-/prop-lease-t megszakítás, távozás vagy jelenetbetöltés elenged. A tartós történeti jogosultság ettől megmarad. A foglalások kérése egységesen NPC → helyszíni prop → globális választási erőforrás sorrendű; ha bármelyik nem adható, az addig kért rövid lease-eket el kell engedni, a cél állapota nem változik. A játék ne várakozzon láthatatlanul: például „Pista most a 33 hangpróbáján segít; témaváltással a 31 átadása folytatható.” Ezzel nincs örökös NPC-holtpont.

Megközelíthetetlen, rossz helyre navigált NPC-t a helyi jelenet a legutóbbi igazolt elérhető pontjára állít, amikor a kamera nem kényszeríti nézését; a naplóban „a megbeszélt átadási ponton vár”. Technikailag beragadt NPC esetén az „átadási helyzet visszaállítása” ugyanannak a szereplőnek az átadási jelenetét állítja vissza, nem telefonon teljesíti a személyes munkát. A világban legitim történeti távollét esetén a kontakt megmondja a következő elérhető találkozópontot. 11/15 alatt egy technikai elérhetetlenség nem fogyaszt percet és nem okozhat hard failt.

## 11. Mentés, checkpoint, tárgyvesztés és ismételhetőség — javaslat

Mentendő: történeti ág azonosítója; forrásgráf verziója és fingerprintje; összes státusz/fázis/attempt/local; konkrét baj és javítás teljesülése; eredményfacts; erőforrások tulajdonosa, helye, állapota és intentje; határidős szimulációk; `reservation`; `endingselected` és forrása; deduplikációs kulcsok; jutalomledger; függő, még be nem mutatott értesítések. A rövid interakciós lease-ek nem töltődnek vissza zárolt állapotban. A checkpoint nem pusztán játékospozíció.

| Pont | Mire készüljön checkpoint? | Mi történik megszakítás után? |
| --- | --- | --- |
| Elfogadás | Munkafázis és helyi tárgyak eredete; globális jutalom még nincs. | A helyi cél folytatható; a munka nem indul önkényesen elölről. |
| Konkrét baj után | Látható kár, `recovery`, helyrehozó tárgyak és 11/15 aktuális percei. | Ugyanazt a javítást folytatja; nem kell újra elkövetnie a hibát. |
| Javítás után, végső átadás előtt | Bizonyított munkalépések és visszaadható tárgy; maradandó választás még nincs. | A végső választás ismét megtekinthető. Ezt a pontot nem szabad már megadott teljesítésre visszahúzni. |
| Kizáró/foglaló/ending commit | Atomi előtte/utána állapot, egyszeri jutalom. | Betöltés után nincs fél kizárás, dupla jegy vagy egyszerre két befejezés. |

**Tárgyvesztés:** a questkritikus tál, kulcs, jegy, eredeti nyomat, hanganyag vagy kölcsöncucc nem törölhető végleg fizikai leeséssel. Kézben, letett helyen, tulajdonosi letétben vagy visszaállításra váró állapotban lehet. Elérhetetlen tárgyat a „tárgyhelyzet visszaállítása” az utolsó elérhető, helyszínhez illő pontra tesz vissza, azonos példányazonosítóval; a művelet nem jutalom és nem foglalás. Egy fontos doboz nem spawnolhat újra a régi mellett. A 15 leesett kulcsának eleve elérhetőnek kell lennie a szándékos két megoldásban; technikai kiesése nem indítja újra az órát és nem éget időt.

**Tárgycsere:** kinézet és címke mellett a típus, eredet, tulajdonos és jogosultság ellenőrizendő. A 01 rossz fedője, 21 nadrágszíja vagy 17 hibás címkéje konkrét helyi baj, nem „hibás inventory” üzenet. A helyes tárgyra cserélés az adott lépést javítja, nem teljesíti az egész munkát. Jegymásolat, ruhatári cédula vagy másik banda kazettája nem elég egy megkövetelt átadáshoz. A 19 eredeti felirata és 16 saját fotója viszont a forrás szerint alternatív alap a 24-hez.

**Betöltési ellenőrzés:** a forrásgráf változása esetén a mentés nem értelmezhető csendben új jelentéssel; migrációs jegyzék kell a megmaradó id-k és állapotok megfeleltetésével. Hiányzó prop esetén a fent jelzett, jutalom nélküli helyi helyreállítás történik. Sérült `endingselected`/reservation ellentmondást nem szabad új befejezés kitalálásával kijavítani: az utolsó érvényes tranzakcióból állítható vissza, ennek hiányában a mentés hibát jelez a korábbi valid mentés választásával.

## 12. Közös interakció, napló, felirat és hozzáférhetőség — javaslat

A tárgy megközelítésekor ige+tárgy+cél jelenik meg: „Átadom Palinak a ruhatárkulcsot”, nem csak „Használat”. A fontos tárgy vizsgálati szövege megkülönböztető részletet ad. Felvétel és átadás külön interakció, a tulajdonos és cél ellenőrizhető. Maradandó commit hosszú nyomás helyett alapból olvasható megerősítés; visszalépés gombbal időkorlát nélkül. Cipelés/forgatás/címkézés billentyűzettel és kontrollerrel is elvégezhető; precíz húzás és folyamatos gombnyomás opcionálisan egyszerű lépésekre váltható. Segédmód az azonos tárgyi eredményt adja, nem jelöl titokban „rosszabb” finálét.

A napló minden aktív munkánál mutatja: megbízó, vállalás, egy következő cselekvés, helyszín és megközelítés, fontos tárgy helye/tulajdonosa, státusz, konkrét tét. Javításkor „mi romlott el” és „mit teszek most” külön mondat. 11/15 hátralevő szimulációs ideje és költséges választásai számmal is látszanak. Kizárt munkánál ok+id szerepel, nem „küldetés sikertelen”; lezártnál a szombati vállalás neve. A 34 megérkezett ajánlása nem ígér új nagytermi utat, ha 24 már kizárta azt. Értesítés ismételt megtekintése nem küld új játékeseményt.

Felirat minden beszédhez és lényeges nem beszélt hanghoz; beszélő neve, iránya és szükség szerint forrása szövegesen. Visszanézhető beszélgetésnapló, méretezhető betű, háttér és kontraszt, soronként olvasható kritikus választás. A parti tájszólás megőrizhető az idézett párbeszédben; az **objektív feladatcél** köznyelvi magyarul, konkrét igével szerepel. A játékosnak nem kell hangtani poént megfejtenie egy határidő vagy műszaki utasítás megértéséhez. Szín mellé ikon és szöveg kell: város/völgy/part és a státusz ne kizárólag kéken-zölden-sárgán különüljön el.

**Hang:** master, beszéd, zene és effektek külön állítás; koncertdinamika csökkentése és hangosságkiegyenlítés javasolt. A 33 visszacsatolását alapból rövid, tompított jelzés, látható műszermutató, Pista gesztusa és `[visszacsatol a mikrofon]` felirat közvetíti; valódi fájdalmasan hangos fütty nem játékszabály. A 02 csörgő anyája, 17 ajtóhangja, 26 ruhatári csengője és 30 érthető refrénje vizuális/szöveges támpontot is kap. Némítva is megoldható minden cél. Káel nem válik hangmérnökké attól, hogy a játékos a megfelelő Pista-féle lépést kiválasztja.

**Kamera:** kamerarázás, fejbillegés, villogás, mozgáselmosás és erőltetett fordítás kikapcsolható; olvasható feliratot és interakciót nem takarhat el egy poénbeállítás. Szűk ruhatári állványok közül legyen használható interakciós nézet. A 03/34 képkeretezése segédvonalas, billentyűvel/kontrollerrel léptethető beállítással is teljesíthető; kézremegés-precizitás nem feltétel. A 34 Lali-féle eltakart képe egyszeri, rövid jelenet, nem a teljes feladat nézőpontja. A 28/29/30 koncert zárása átugorható, az explicit döntést megőrzi.

## 13. Tartalomflag-ek és írói korlátok — javaslat

A jelenetcsomag opcionális tartalomjelzései: `strong_language`, `gross_food`, `vomit_reference`, `animal_disruption`, `ideological_extremism_depicted`, `racist_exclusion_depicted`, `loud_music`, `feedback_sound`, `smoking_depicted`. A Q-lap csak a ténylegesen jelenlevőket jelölje. A jelenet eleji rövid jelzés és a részletesebb beállítás a konkrét tartalmat nevezi meg. Durvább hang/groteszk közelkép letiltása a cselekvést és a következményt megőrzi; felirat vagy tárgyi jelzés pótolja az információt. Ez nem új történeti erkölcspont.

A megadott zenekarnevekhez nem rendelhető valós politikai kötődés, lehúzás vagy más magatartás. Varró és Nóri a történeti javaslat kitalált szervezői; szereplői véleményük nem objektív állítás egy zenekarról vagy csoportról. A 13 kirekesztésének következménye a dolgozó emberen látható; a jelenet ne jutalmazza a kirekesztő szerep felvételét. A hétköznapi szomszéd, konyhás és helyi segítő ne pusztán a poénhoz odatett karikatúra legyen.

Káel a kritikát poénra veszi és a saját véleményéhez ragaszkodik. A javítás azt bizonyítja, hogy vállalt munkáját végigviszi, nem hogy titkos zseni, jó zenész vagy kötelezően megjavuló ember. A „fizess és kész”, a felszerelésvásárlás vagy a könnyen megvehető fellépés nem elfogadható alapmegoldás. A szívesség ára konkrét munka, idő, elmulasztott másik lehetőség vagy vállalt későbbi segítség.

## 14. Levezetett útvonalak és negatív próbák

Az alábbiak a meglévő gráfból levezetett ellenőrző példák; a végső választások a fentiek szerinti **fejlesztési javaslatok**. A nyilak sikeres teljesítést jelentenek, kivéve a külön `failed` jelölést. A közben feloldódó, de fel nem vett munkák elhagyhatók.

| Próba | Érvényes sorrend és várt vég |
| --- | --- |
| P01 E1, élő felvétel | 01 → 02 → 04 → 09 → 03 → 06 → 14 → 20 → 23 → 25 → 28, saját szám → `endingselected=E1`. 10/19/24 és a többi foglalás kizáródik a megfelelő ponton. |
| P02 E1, mentett szalag | 01 → 02 → 04 → 10 → 17 → 03 → 06 → 14 → 20 → 23 → 25 → 28, saját szám → E1. 17 nem igényel második stúdióslotot. |
| P03 E1, parti út | 01 → 03 → 31 → 33 → 32 → 34 → 23 → 25 → 28, saját szám → E1. 02/04/09/17/20 nélkül is szabályos. |
| P04 E2 | 01 → 03 → 07 → 15 → 16 → 24 → 26 → 29, pultátadás és két vállalt műszak → E2. A 15 időben sikeres. |
| P05 E3, szőnyeg | 01 → 02 → 05 → 12 → 11 → 18 → 22 → 30 → E3. A 11 gyalogútja sikeres. |
| P06 E3, kocsis alternatíva | 01 → 02 → 04 → 08 → 21 → 05 → 11 → 18 → 22 → 30 → E3. 12 nélkül szabályos; a dobogólap a faluházban van. |
| P07 E4, két hard fail után | 01 → 02 → 05 → 11.failed → 03 → 07 → 15.failed → 08 → 21 → 27 → E4. A 27 minden eredeti feltétele teljesül. |
| P08 E4, nagytermi sáv átadása | P01 vagy P03 a 25-ig → 28, átadott műsoridő → E4. Nem kell 27-et teljesíteni. |
| P09 E4, pult végigvitele | P04 a 26-ig → 29, személyesen befejezett pult → E4. Nincs két későbbi műszak, nincs E2. |
| P10 Parti mentés 19 után és két bukás mellett | 01 → 02 → 05 → 11.failed → 03 → 07 → 15.failed → 06 → 13 → 19 → 31 → 32 → 33 → 34 → 23 → 25 → 28 → E1 vagy tudatos E4. A 20 kizárt marad, a 24-et nem teljesítettük. |

| Negatív próba | Várt elutasítás / megmaradó állapot |
| --- | --- |
| N01 01 után 31 kérése | 31 `locked`; csak 02 és 03 elérhető. |
| N02 02 után 03 is sikerül, vagy ugyanaz a sikeres esemény ismét befut | A 31 már nyitott; egyetlen Bori-üzenet és egy deduplikációs kulcs. |
| N03 09 siker után 10 commit, illetve fordítva | A második `excluded`; nincs második anyag vagy újra kiosztott ingyenóra. |
| N04 Csak 09 vagy csak 20 után 23 | Hiányzó teljes előfeltétel-csoport; a napló a konkrét hiányt mutatja. |
| N05 19 után 20; 20 után 19 | Második átadás kizárt. 19 után a parti 34 lehetősége ettől még megmarad. |
| N06 24 után teljesített 34 | 23 `excluded` marad; 34 nem törli a városi jelentkezést. Ugyanez fordított irányban: 23 után 24 kizárt. |
| N07 Csak 32 vagy csak 33 után 34 | 34 `locked`; a másik parti munka kell, nem egy rejtett új szereplő. |
| N08 11.failed után 18/22/30, illetve 15.failed után 26/29 | Az eredeti sikerfeltétel nem teljesül, E3 illetve E2 nem szerezhető. Más ágak továbbjátszhatók. |
| N09 18 önmagában 22-höz; 21+02 önmagában 27-hez | 22-nél 12 vagy 21, 27-nél 03 is kell. A VAGY/ÉS nem keverhető fel. |
| N10 Bármely 22/25/26/27 commit után egy hétköznapi/parti teljesítés | `closed_by_reservation`, jutalom nélkül. Csak a kiválasztott finálé következhet; 27 után semmi. |
| N11 25 és 26 egyszerre indított commitja | Egyetlen atomi nyertes; a második kizárási választ kap. Nem lehet két reservation és két ending. |
| N12 28.completed ellenőrzésekor a `final=[E1,E4]` mindkét elemének kiosztása | Hibás végrehajtásnak számít; kizárólag a játékos explicit választásának megfelelő egy ending engedett. 29-nél ugyanez E2/E4-re. |
| N13 Mentés a kulcs/boríték/eredeti nyomat átadásának pillanatában, majd betöltés | Egyetlen átadás és jutalom, a tárgy ugyanott vagy ugyanannál a tulajdonosnál; nincs fél commit. |
| N14 Tíz perc valódi szünet, lassú feliratolvasás vagy több FPS | A 11/15 helyi perce változatlan. A kijelzett cselekvés időára egyszer számít. |
| N15 Előtéri jegy vagy ruhatári cédula felmutatása nagytermi vendéghely helyett | Érthető jogosultsághiány; helyes cédula megkereshető, új hard fail nem keletkezik. |
| N16 Technikai NPC-/prop-elérhetetlenség a hard fail jelenetben | Helyzet visszaállítható, nincs időlevonás és nem jár jutalom. |

Az automatizálható **dokumentum-/gráfellenőrzés** a 34 id egyezését, a giver megőrzését, 17 helyszín létezését, 25/5/4 területi darabszámát, a manifest JSON olvashatóságát, a fenti bejárások érvényességét és a negatív gráfpéldákat ellenőrizheti. Ez nem igazolja a még nem létező játék időzítését, mentési atomikusságát, útvonalát vagy asseteit: azok külön megvalósítási és játszhatósági próbák.

## 15. Örökölt hiányok és következő döntések

- A Takony tagságának hangszeres szerepei, Káel hangszeres posztja és a megszólaló szám tényleges előadása nincs rögzítve. E szerződés nem választ hangszert neki. A 09/17/28/30/34 asset- és animációigényét ezért funkció szerint kell megadni, a hangszeres kiosztást nyitottan hagyva.
- Pista, Marika, Lali, Bori, Nóri, Feri, Varró, Éva és más kísérőalakok részletes megjelenése, a Vakáram neve és produkciója történeti javaslat. A karakter- és világmodul feladata az egységesítés; ez nem ad új elfogadott entitásneveket.
- Minden játékidő, szimulációs költség, lépésszám, tárgytávolság, megközelítési szélesség és buszidő becslés. Nem történt tényleges asset-, collision-, navigáció-, animáció-, hangnyomás- vagy Unity-jelenetellenőrzés; nincs Unity-projekt létrehozva.
- Döntésre vár a jelenethez kötött szimulációs idő javaslatának elfogadása; a visszaállítás UI végleges nyelve; a tájszólás erőssége; a szűk terek és épületösszevonások; a koncertszám végső hang- és színpadképe; a tartalom- és akadálymentesítési opciók pontos készlete.
- A következő értelmes lépés a Q01–Q34 lapok esemény-/fact-/helyszín-egyeztetése e szerződéssel, majd a kritikus 09/10, 11/15, 19/20, 23/24 és szombati commitok papíron végigjátszása. Ebből még nem következik Unity-rendszer építése vagy új küldetésfüggőség elfogadása.

### Végrehajtott dokumentumellenőrzés — 2026-11-26

Egy ideiglenes, fájlba nem telepített referencia-kiértékelővel ellenőrizve: 34/34 egyedi id, változatlan cím és giver, minden forráshivatkozás, 17/17 meglévő helyszín, 25 városi / 5 völgyi / 4 parti rekord, egyedi fact-kulcsok, csak 11/15 failed-esemény, érvényes JSON és működő statikus Markdown-linkek. A P01–P10 példák változataival **12 érvényes E1–E4 bejárás**, a N01–N10 gráftiltásai mindkét releváns irányban és az egyszeres foglalás sorrendi invariánsa megfelelt. A két időablak javasolt siker-/bukásköltségeinek számtani határa is ellenőrizve. A tényleges egyidejű tranzakció, sérült mentés, felirat, navigáció, fizikai tárgyhelyreállítás és hang/kamera továbbra is **tervezett játékteszt**, nem futtatott megvalósítás. A Q-lapok létezését és tartalmi egyezését a koordinátor a párhuzamos szerzői hullámok után vizsgálja.
