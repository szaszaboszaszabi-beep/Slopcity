# Projektutasítások

## A főnök és a modulagentek

A projekt gyökerében indított beszélgetés főagentje a Főnök. Koordinációhoz olvasd el és alkalmazd a [.codex/agents/fonok.toml](.codex/agents/fonok.toml) profil utasításait. A felhasználó a Főnöknek ír; a tartalmi feladatokat a Főnök delegálja. Városhoz és helyszínhez a `varos`, küldetéshez a `kuldetes`, karakterhez és párbeszédhez a `karakter` subagentet hívd. Egy összetett jeleneten az érintettek együtt dolgoznak. A modulagent a saját profilját és a neki kiosztott feladatot követi, az eredményt a Főnöknek adja vissza.

Ez a projekt jelenleg a játék történeti előkészítését tartalmazza. Ne hozz létre Unity-projektet vagy játékrendszert egy történeti beszélgetés mellékhatásaként.

## Indulás minden új munkamenetben

1. Olvasd el a docs/story/STATE.md fájlt.
2. Olvasd el a docs/story/CANON.json fájlt.
3. Olvasd el a feladathoz tartozó ISLAND.md, KAEL.md vagy MAIN_STORY.md tervezetet, ha releváns.
4. Eltérés vagy korábbi döntés vizsgálatakor olvasd el a DECISIONS.md és SOURCES.md megfelelő részeit.

## Tények és javaslatok

- A CANON.json csak a felhasználó által kimondott vagy később elfogadott tényeket tartalmazza. Egy ügynök ötlete nem lesz attól elfogadott tény, hogy szerepel egy elkészített dokumentumban.
- A felhasználó új utasítása felülírhat korábbi döntést. A változtatást vezesd át, és őrizd meg a döntésnaplóban az előzményt.
- Az ISLAND.md, KAEL.md és MAIN_STORY.md hozzáadott részei megvitatásra szánt javaslatok. Ne állítsd őket jóváhagyott világnak.
- A forrásokban szereplő szereplői véleményt különítsd el az objektív állítástól. A hangszeres példák technikai pontosságát szükség szerint ellenőrizd.
- Ne találj ki elfogadott névként országot, korszakot, szigetnevet, faluneveket, Káel életkorát, foglalkozását, hangszeres szerepét vagy családi hátterét.
- Használd a meglévő stabil entitásazonosítókat. Átnevezéskor az azonosító maradjon meg.

## Párhuzamos munka és átadás

- Az ügynök feladata előtt legyen egyértelmű a módosítható fájlok köre.
- Párhuzamos témák szerzői ne írják egyszerre a CANON.json, STATE.md vagy DECISIONS.md fájlt; ezeket a koordináló ügynök integrálja.
- Felhasználó által elfogadott változás után frissítsd a kánont, a döntésnaplót, az érintett tervezetet és a rövid állapotot.
- Munkaszakasz végén a STATE.md tartalmazza az aktuális nyitott döntéseket és a következő értelmes lépést. Maradjon rövid.
- Másik worktree vagy chat anyagát integrálás előtt hasonlítsd össze az aktuális kánonnal. Eltérés esetén ne az időbélyeg alapján találgass.
- Dokumentummunka után ellenőrizd a hivatkozásokat, a JSON olvashatóságát, a földrajzi darabszámokat és a javaslatok állapotjelölését.

## Együttműködés

Magyarul, közvetlenül és indokolt kritikával dolgozz. A felhasználó kifejezetten nem kér dicsérgetést. A gyenge ötlet problémáját nevezd meg, és adj használható javítási irányt. Káel butaságát ne írd át titkos zsenialitássá; a hétköznapi mellékszereplők ne váljanak automatikusan karikatúrává.

A szándékosan poénos, önmegalázó karakterhumor elfogadott irány. Káel minden kritikát poénra vesz, saját kész véleményéhez ragaszkodik; a környezete adja alá a lovat vagy sajnálja. Ezt vezesd át a jelenetekbe is. A korábbi ügynöki javaslatok sértődésről vagy szükségszerű megjavulásról nem írhatják felül az új karakteralapot. A város aktuális írásmódja SlopCity; az entitásazonosító city_slop_city marad.

A főszál aktuális küldetéseit, sorrendjét, kizárásait és fináléit a MainQuestLine/README.md és a MainQuestLine/KULDETESEK.json tartalmazza. Elágazás átírásakor ellenőrizd az összes érintett befejezés elérhetőségét. A megadott zenekarnevekből ne következtess politikai kötődésre, lehúzásra vagy más valós magatartásra; a kért világon belüli szerepük egyelőre a Káelhez fűződő baráti viszony. A helynevek munkaváltozatai továbbra is választásra várnak.

Káel fillérbaszó: csak a koncertre eljutásra hajlandó pénzt adni; minden mást ingyen vagy szívességekért akar. Ezt a küldetésmegoldásokon és a befejezéseken is vezesd át. A korábbi költekező, felszerelést vásárolgató vagy fellépést könnyen megvásárló értelmezés nem érvényes. A vállalt munkát a legjobb tudása szerint végzi. Minden küldetésben történik egy konkrét baj, utána Káel megpróbálja helyrehozni. A hibák többsége Káel döntéseiből következik, a többi külső esemény.
