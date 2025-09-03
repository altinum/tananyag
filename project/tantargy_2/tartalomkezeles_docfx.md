# Tartalomkezelés DocFX-el

A gyakorlati tapasztalat azt mutatja, hogy érdemes minden tantárgynak külön repository-tlétrehozni, és tárgyanként külön statikus weblapot generálni. Ezalól kivételt képeznek azok a tárgyak, amelyek a különböző szakokon közös dokumentumokra épülve, nagy átfedéssel, de eltérő tematikával épülnek fel. Ilyen az intézetben a Python oktatás. 

DocFX-et kétszintű menürendszerből álló statikus weblapok generálására használjuk. A tartalom könyvtárakba szervezett MarkDown dokumentumok és szöveges tartalomjegyzék állományok alapján készül.

A tartalomjegyzékek `toc.yml` fájlokban kerülnek tárolásra. A gyökérkönyvtárában szerepel a felső szintű, vízszintes menühöz tartozó toc.yaml állomány. A dokumentum mezőbe a webhely megnyitása után a gyökérkonyvtárban lévő index.md állomány tartalma kerül megjelenítésre. A „Szoftver Technológia” tárgy esetén a felső menü mindössze két menüpontból áll:

A gyökérkönyvtárában lévő `toc.yml` tartalma a következő:

```yaml
- name: Szoftver Technológia
  href: softec/
  homepage: softec/index.md
- name: Szofttech. II. vizsgakurzus
  href: softec2_vk/
  homepage: softec2_vk/index.md
```

A `name` értelemszerűen a képernyőn megjelenő szöveget adja meg. 

A `href` után kell megadni annak a könyvtárnak a nevét, amelyben a menüponthoz tartozó `toc.yml` található. Ha a felhasználó rákattint a felső sávon egy menüpontra, a hozzátartozó könyvtárban lévő `toc.yml` alapján kerül felépítésre az oldalsó menü.

Ha a felhasználó rákattint a felső sávon egy menüpontra, `homepage`-nél megadott dokumentum jelenik meg, mint menüponthoz tartozó kezdőoldal. A *„Szoftver Technológia”* menüponthoz tartozó `toc.yml` már több elemet tartalmaz, érdemes megjegyezni, hogy a *„Tudásbázis”* menüpont már több kibontható elemből áll. 

A toc.yml így épül fel:

```yaml
- name: A tárgy célja, követelmények
  href: kovetelmenyek\index.md
- name: ZH eredmények 
  href: eredmenyek\index.md
- name: Tudásbázis
  items:
    - name: Visual Studió telepítése
      href: vsinstall\index.md
    - name: Útmutató projektek feltöltéséhez
      href: projektfeltoltes\index.md
- name: 1. hét
  items:
    - name: Első hét
      href: masodfoku\index.md
- name: 2. hét
  items:
    - name: Függvények és vezérlőszerkezetek
      href: fuggvenyek\index.md
- name: 3. hét
  items:
    - name: Osztályok-gyakorlati feladatok
      href: osztalyok\index.md
- name: 4. hét - 1. Géptermi ZH
  items:
    - name: ZH Checklist
      href: zh1checklist\index.md
```

> [!IMPORTANT]
>
> Fontos megjegyezni, hogy a .yml állományok nagyon érzékenyek a behúzásokra: minden színt pontosan *2, azaz kettő* betűköz.

A gyakorlati tapasztalat azt mutatja, hogy a tartalomjegyzékek kezelése a legbosszantóbb része a DocFX mindennapi használatának. A behúzásokat nagyon könnyű elrontani, ha hivatkozások neve el van gépelve, nem jelenik meg a hivatkozott tartalom. 

A weblap jobb felső sarkában szereplő **„Improve this Doc”** link az éppen megtekintett dokumentum GitHub forrására mutat. Érdekes megközelítés lehet a tananyagot nyílt reposytory-ban tárolni, mert így a hallgatóknak is lehetőségük van pull request-en keresztül javaslatot tenni a tananyag fejlesztésére. Zárt repository esetén is nagy segítség az oktatónak, hogy ha észrevesz egy hibát, nem kell a GitHub-on kikeresni a megfelelő állományt, hanem a link közvetlenül odaviszi.