# 1    Összefoglalás

Érdekes, hogy a Markdown, vagy más jelölőnyelv használatával évtizedekkel később visszatértünk az egyszerű szövegfájlokhoz, amelyet a tördelésre vonatkozó jelölésekkel látunk el. Ezt a megközelítést alkalmazta a TeX betűszedő rendszer, melynek első kiadása 1978-ban jelent meg – a legfrissebb pedig 2021-ben. A TeX szövegfájl alapján állít elő tipográfiailag helyes PDF dokumentumot. A szerző a tartalomra koncentrálhat, nem kell ismernie a tipográfia szabályait. 

A Word és más WYSIWYG szerkesztők háttérbe szorították a TeX-et, meghagyva egy szűk tudományos közösség és néhány komolyabb folyóirat platformjának. A Word esetében a tartalom és a tördelés teljesen összefonódik. Mivel a felhasználó közvetlenül a szedésképet szerkeszti, gyakran sérülnek a tipográfiai szabályok. Kevesen gondolnak arra, hogy szabályok rögzítik azt, hogy egy több sorból álló címet hogyan szabad eltörni.

A Markdown, AsciiDoc, ReST és más szövegfájl alapú jelölőnyelveknél megint szétválik a tartalom és a tördeléshez használt szabályrendszer. A Markdown állományban csak a szöveg értelmezését segítő formázások kerülnek jelölésre. A különböző megjelenítő eszközök eltérő méretű, arányú és pixel sűrűségű képernyőre történő megjelenítés más megközelítést igényel, mint a nyomtatott dokumentumok szedése.

A GitHub Flavoured Markdown (GFM) képességei majdnem tökéletesen lefedték az igényeinket a tananyagot képező dokumentumok tekintetében. A hiányzó funkciók bővítmények írásával pótolhatóak. Jövőállóság szempontjából sem merülnek fel aggályok, hiszen a formátum annyira egyszerű és letisztult, hogy könnyen konvertálható más formátumokba. Az alternatívaként vizsgált jelölő nyelvek (WikiText, ReST, AsciiDoc) szoftveres támogatása nem kielégítő, vagy szerteágazó funkcionalitásuk okán tanulási görbéjük túl lapos.

A **GitHub** webes felülete az elmúlt években nagyon sokat fejlődött. Az áttörést a **github.dev** megjelenése hozta. A github.dev használatával elkerülhető a fejlesztőeszközök saját gépre történő telepítése. GitHub már nemcsak verziókövető rendszerként használható, hanem segítségével Markdown dokumentumok szerkeszthetők, és automatizáltan generálható tantárgyi weblap.  

A nehézséget a nem szoftverfejlesztéssel foglalkozó kollégák számára a git-alapú verziókövetés jelentheti. A csupán egy ágat használó, egymást követő változatokból álló lineáris verziókezelési stratégia esetén a verziókövető használata talán nem jelent nagy kihívást.

A tapasztalat azt mutatja, hogy egy nagy repozitórium helyett érdemes minden tantárgynak, illetve tárgycsoportnak külön-külön repozitóriumot létrehozni. A GitHub lehetőséget biztosít a jogosultságok kifinomult kezelésére. 

A Markdown alapú dokumentumok HTML-é fordítására és közzétételére jelenleg kétféle megoldást használunk:

## **1.**   **GitHub + DocFX + GitHub Pages**

A Szoftvertechnológia I-II és utódtárgyaik anyagai tejes egészében GitHub alatt vannak kezelve: változásra automatikusan induló GitHub Action felelős a statikus weblap DocFX segítségével történő megépítésére és GitHub Pages-en keresztöl történő közzétételére. A Moodle-ben csak egy link szerepel az oldalra. 

## **2**    **GitHub + bit.uni-corvinus.hu + Moodle LTI**

Az Adatbázisok, IRF és a Pythonos tárgyak anyagai Git alatt vannak kezelve, de a Markdown – HTML fordítás és a közzététel a bit.uni-corvinus.hu szerveren történik. Minden változásnál GitHub Action értesíti a bit.uni-corvinus.hu-t arról, hogy le kell tölteni a változásokat, és újra kell építeni a HTML oldalakat. 

Ebben a megköztelítésben a MarkDown alapján készült HTML dokumentumok a Moodle tantárgyi oldalakon szerveződnek tananyaggá, a szokásos heti bontásban elhelyezett hivatkozások formájában. A bit.uni-corvinus.hu csak Moodle „External Tool” tevékenységen keresztül érkező kéréseket szolgál ki, így a tananyagok megkerülhetetlenül csak Moodle-re történő bejelentkezés után érhetők el. 

Fontos, hogy ebben a szcenárióban nincs szükség egy nagy központi intézményi GitHub fiókra az egyes tárgyakhoz kapcsolódó repozitóriumok kezelésére. A tananyaggazdák használhatják saját egyéni GitHub fiókjukat nyilvános vagy akár privát repozitóriumok létrehozásához, melyekbe belátásuk szerint meghívhatnak meg vagy törölhetnek közreműködőket. 

Egyedül egy GitHub Action megfelelő beállítása szükséges, mely értesíti a bit.uni-corvinus.hu-t a repozitórium változásáról. Innentől minden változás után automatikusan frissítésre kerül a repozitórium bit.uni-corvinus.hu-n tárolt változata, így az egyetemi infrastruktúrában akkor is megmarad a teljes a tananyag, ha az eredeti repozitóriumhoz már nincs hozzáférés. Git repóból adatot törölni nem lehet, tetszőleges korábbi állapot visszaállítható.

Első megközelítésben szélesebb körű használatra a második szcenáriót javaslom (GitHub + bit.uni-corvinus.hu + Moodle LTI). 