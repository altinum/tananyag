# Tananyagok GitHub-ban

## 1    Verziókezelés

A Git kiválóan alkalmas szöveges dokumentumok verzióinak követésére. Word dokumentumok verziókövetése nem valósítható meg hatékonyan Git környezetben, ezeket bináris állományként kezeli, és egyszerűen letárolja az egymást követő változatokat. 

A MarkDown anyagok kiválóan alkalmasak  verziókezelésére - ez is közrejátszhatott abban, hogy a szoftverprojektek dokumentálásánál elterjedt. 

A tananyagkészítők felkészültségéről, az együttműködők számától, illetve a tananyag jellegétől függően többféle verziókezelési stratégia is elképzelhető. 

### 1.1     Egyszerű verziókövetés

A legegyszerűbb esetben egyetlen ágon (branch) zajlik a fejlesztés. Ezt az ágat hagyományosan *master branch*-nek hívták, de politikai korrektség okán a Microsoft a GitHub-on átnevezte *main*-re. Ha valaki GitHub-on új repozitóriumot hoz létre, main-nek hívják az alapértelmezetten létrehozott ágat. (A git parancssoros eszközeiben nem történt meg az átnevezés.)

A legegyszerűbb esetben a main (vagy master) ágon történik csak a fejlesztés, ezen jönnek létre az új állományok, illetve ezen tudjuk követni az állományok változásait. A megosztott fájlrendszer alapú megközelítéshez képest, már az is hatalmas előrelépés, hogy követhető, ki mikor mit csinált, illetve vissza lehet térni egy korábbi változathoz. A gyakorlatban ez úgy néz ki, hogy a főágra folyamatosan kerülnek fel az újabb és újabb tananyagok, illetve javításra kerülnek a felfedezett hibák.

Ahányszor változás történik a master ágon (commit), újragenerálásra és közzétételre kerül a statikus weblap. 

### 1.2     Pillanatkép szemeszter végén

Informatikai tárgyaknál gyakorlati probléma, hogy a tananyag évről évre módosul, követve a legfrissebb szoftver változatokat és fejlesztéseket. Így célszerű minden szemeszter végén készíteni egy pillanatképet a dokumentumok állapotáról, és ezt tárolni. A szoftverfejlesztésben erre célra létre szoktak hozni egy *release* nevű ágat, ide kerülnek a szoftvernek a stabil kiadásai. A tananyagfejlesztés scenarioban is készülhet egy *release* nevű ág, ahova szemeszter végén archiválható a tananyagok pillanatnyi állapota.

### 1.3     A közzétett és a munkaváltozat szétválasztása

Előfordulhat, hogy bizonyos tárgyak esetén nem áll készen előre a teljes féléves tananyag. Ebben az esetben felmerül az igény, hogy legyen egy külön ág, amelyen a munkaváltozat fejleszthető, majd a fejlesztés végeztével a munkaváltozat a fő ágra másolva (merge) kerüljön közzétételre. 

A szoftverfejlesztők azt az ágat, amelyen a fejlesztés zajlik, általában „dev” ágnak nevezik. A nehézséget az jelenti, ha „dev” ágon és a fő ágon is történtek javítások egy állományon. Elképzelhető, hogy miközben egy dokumentum a dev ágon bővítésre került, a fő ágon javítottak benne néhány helyesírási hibát. Ebben az esetben konfliktus keletkezhet, melyet kézzel kell feloldani. 

Természetesen a fent említetteknél sokkal összetettebb stratégiák is kidolgozható az ágak használatára, ez a tananyagot gondozó kollégák döntésén múlik. 