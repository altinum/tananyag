# 1    Markdown dokumentumok szerkesztése

Fontos megjegyezni, hogy több Markdown *flavour* és Markdown-HTML fordító is létezik. Az, hogy egy adott szerkesztő milyen jelöléseket támogat, illetve a dokumentum hogyan jelenik meg, attól függ, hogy mely szerkesztőt melyik fordító köré építették, és a fordító hogyan van paraméterezve.

## 1. Moodle

Érdemes megjegyezni, hogy a Moodle is rendelkezik kezdetleges funkcionalitással Markdown stílusban formázott szövegek megjelenítésére: a címkéknél használhatunk HTML és Markdown stílusú formázásokat is. A gyakorlatban ezek viszont nem sok mindenre használhatók, csak a legalapvetőbb „Standard Markdown” formázásokat ismeri.

## 2. StackEdit

Az interneten sok online Markdown szerkesztőt találunk, nehéz közülük választani. A legtöbbjük osztott képernyős megoldást kínál, melyben a bal oldalon írhatjuk a Markdown jelölésekkel ellátott szöveget, jobb oldalon pedig valós időben követhetjük a HTML változatot. A választásnál a következő szempontokat érdemes figyelembe venni:

\-     a jobb és a bal panel szinkronban legyen görgethető. Nagyon bosszantó hogyha dokumentum szerkesztés közben az előképen keresgélni kell a változást.

\-     Legyen benne helyesírás ellenőrzés. Ez a böngésző alapú megoldásoknál általában jelen van, mivel a funkciót a böngésző nyújtja.

\-     Támogassa a számunkra szükséges Markdown flavour-t. 

Sok kísérletezés után a fentiek alapján a https://stackedit.io/ esett leginkább kézre, ennek a forráskódja is nyílt. A StackEdit kiváló kezdő eszköz, telepítés nélkül böngészőben két kattintás után, regisztráció nélkül próbálhatók ki a Markbown funkciók, melyhez a képernyő jobb oldalán hatékony segítséget kínál a felület. 

A StackEdit online  felülete:

![stackedit_screenshot](kepek\stackedit_screenshot.png)                               



A SteckEdit monetizáláshoz választott üzleti modell meglehetősen érdekes: a háttérben Google hirdetések megtekintését imitáló kéréseket küldözget, miközben a felhasználó a szöveget szerkeszti. 

## 3. GitHub szerkesztő

### 3.1 Preview gomb

A gyakorlatban a legegyszerűbb megoldás talán az, ha GitHub-on tároljuk az anyagokat, és itt is szerkesztjük a Markdown dokumentumokat. 

A GitHub nagyon sokat fejlődött az elmúlt évben. Korábban a Markdown dokumentumok esetén csak egy „Preview” gomb állt rendelkezésre, ami megmutatja, hogyan fog kinézni a dokumentum HTML formázás után. Nagyon hiányzott, hogy nem lehetett élőben követni a dokumentum végleges megjelenését. Ezért viszont kárpótolt, hogy egy-egy hiba vagy elírás pillanatok alatt javítható, akár gyakorlat közben is.

 A GitHub online felületén váltogatni lehetett a szövegszerkesztő és az előkép között:

![github_markdown_preview_screenshot](kepek\github_markdown_preview_screenshot.png)

### 3.2 Github.dev

A szerkesztés gomb melletti legördülő menüben elérhető „github.dev” menüpont egy teljes webes szerkesztő felületet nyit meg, amint lehetőség van a Markdown dokumentumok valós idejű szerkesztésére is.

 A github.dev menüpont:
![github_dev_menu_screenshot](kepek\github_dev_menu_screenshot.png)

A github.dev egy nagyon ambiciózus projekt, melynek keretében a népszerű Visual Studio Code felület érhető el böngészőn keresztül. A github.dev célja a programok online szerkesztési, futtatási lehetőségének megteremtése. A Visual Studio Code tartalmaz egy beépített, valósidejű előkép megjelenítésre is képes Markdown szerkesztőt is. A felület tökéletesen integrálva van a GitHub verziókövető funkcióival. 

 A github.dev felülete:

![github_dev_screenshot](kepek\github_dev_screenshot.png)



A valós idejű megjelenítést egy kis ikonnal engedélyezni kell:

 ![github_dev_enable_screenshot](C:\work\SOFTENG - Copy\project\tantargy_2\kepek\github_dev_enable_screenshot.png)

## 4. Typora

Sok offline szerkesztőt kipróbáltam, ezek közül a Typora esett leginkább kézre: https://typora.io/ A Typora érdekessége, hogy nem osztott képernyős megoldást kínál, hanem a dokumentum végleges megjelenését mutatja, miközben az éppen szerkesztett szöveg résznél megjelennek a Markdown jelölések. 15 USD ellenében használható a próbaidő után.

A böngésző alapú megoldások, a böngésző helyesírás-ellenőrzőjét használják, ami nem olyan fejlett, mint a Word magyar helyesírás-ellenőrzője, de a semminél lényegesen több. A Typora is rendelkezik helyesírás-ellenőrzés funkcióval, mivel egy beépített fejetlen böngésző köré épül.

 A Typora WYSIWYG megközelítést tartalmaz:

![typora_screenshot](kepek\typora_screenshot.png)

 