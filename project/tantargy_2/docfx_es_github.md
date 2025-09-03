# Statikus weblap építése és közzététele

A MarkDown állományok HTML-lé történő fordítása, és a tartalomjegyzékeket leíró `toc.yaml` állományok alapján a statikus webhely megépítése a DocFX parancssoros alkalmazással történik. 

> [!IMPORTANT]
>
> A feladat teljes egészében a GitHub-ra bízható.

A DocFX futtatása kétféleképpen történhet:

1    Rábízhatjuk az egészet a GitHub-ra

2    Használhatunk saját szervert, pl. a bit.uni-corvinus.hu-t

### 1. DocFX futtatása GitHub-on

GitHub Action-ök használatával lehetőségünk nyílik feladatok automatikus végrehajtására a repozitórium változásához kötötten.

Az általunk használt Action a következő lépéseket hajtja végre:

1    Indít egy virtuális gépet – Windows alapút használtunk, de lehetne Linux alapú is

2    A virtuális gépre telepíti a DocFX futtatásához szükséges .NET keretrendszert

3    Ezután telepíti magát a DocFX parancssoros alkalmazást

4    Futtatja a DocFX-et, mely a _site mappába felépíti a statikus weblapot (docfx .\docfx.json)

5    Az _site mappában található eredményt közzé teszi GitHub Pages-en keresztül

> [!TIP]
>
> Ez a minta repozitórium beépítve tartalmazza a fordításhoz és közzétételhez szükséges GitHub Action-t, a repozitórium másolásával az Action és másolásra kerül, és "out-of-the-box" működik. 

A fenti lépések a gyakorlatban perceket vesznek igénybe. A megoldás nagy előnye, hogy minden a GitHubon keresztül automatizáltan történik, viszont a repozitórium a változás mentése (commit/push) csak egy-két percen belül jelenik meg a GitHub Pages alatt. Az idő döntő többségét a virtuális gép indítása és a .NET keretrendszer telepítése viszi el. A DocFX egy bonyolult webhely építésével is másodpercek alatt végez. A közzétételt szintén nem vesz sok időt igénybe. 

Ez a gyakorlatban azért kellemetlen, mert ha valamelyik toc.yaml fájl hibás, hosszú időbe telik míg értesítést kapunk a hibáról.

## 2. Fordítás és közzététel saját szerveren

Szintén GitHub Action használatával utasítható a bit.uni-corvinus.hu, hogy a repozitórium megváltozása esetén töltse le a változásokat, és ha már előre telepített DocFX futtatásával építse újra a webhelyet. 

Ezzel a megoldással a fordításhoz és a közzétételhez szükséges idő a másodperces tartományba szorítható vissza. 