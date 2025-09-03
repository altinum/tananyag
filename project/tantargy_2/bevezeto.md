# Beveztető

A Számítástudományi Tanszéken kutatás indult a hallgatók tanórán kívüli tanulási szokásainak feltérképezésére. Ahhoz, hogy a tanulással töltött idő nyomon követhető legyen, egységes HTML alapú formátumba kellett szervezni az érintett kurzusok összes tananyagát. Több éves kísérletezés után ezen a weblapon osztanám meg a kialakult gyakorlatot és a tapasztalatokat. 

> [!TIP]
>
> Ez a webes tartalom az itt bemutatott gyakorlatnak megfeleően készült el, és lett közzétéve!

## A probléma

Általános problémaként jelentkezik, hogy az egyetem tananyagokhoz köthető tudásvagyonának kezelésére nem létezik egységes rendszer. A Word és a PDF alapvetően nyomtatott dokumentumok kezelésére van tervezve. A szövegtükör mérete rögzített, a különböző méretű és felbontású kijelzőkre optimalizált szövegmegjelenítés nem támogatott. A nyers HTML gyakorlatilag olvashatatlan. Egységes CMS rendszer nincs, a különböző tárgyak más-más megközelítést igényelnek. 

A fentiek kapcsán több kérdésre kellett választ keresnünk:

➊ Milyen formátumban készüljenek el a tananyagok, melyekből aztán statikus HTML tartalom generálható

➋ Hogyan tudjuk ezeket az anyagokat lehetőleg Git alapon verzió követve kezelni úgy, hogy több kolléga is tudjon dolgozni az anyagokon

➌ Hogyan tudjuk az egyes tárgyakhoz köthető dokumentumokat böngészhető weblappá szervezni – lehetőleg automatizáltan

➍ Hogyan tudjuk ezeket az anyagokat közzétenni a weben

Olyan megoldásokat kerestünk, amelyek széles körben elterjedtek, és lehetőleg nem igényelnek nagyszabású egyedi szoftverfejlesztést. Fontos szempont volt, hogy az elkerülhetetlen fejlesztések lehetőleg egy-egy jól elhatárolható beépülő modulra korlátozódjanak. Az egyetemen az oktatóknak nem feladata az intézmény működéséhez köthető szoftverrendszerek fejlesztése és karbantartása, a szerepkörök keveredése nem szerencsés. 

## A kialakult gyakorlat

Számos alternatíva vizsgálata után jutottunk el a megoldáshoz, amelyet a Microsoft használ a https://docs.microsoft.com oldalakon. Az MS Docs forrása elérhető a https://github.com/MicrosoftDocs repository-ban. 

A fenti kérdésekre kialakult best practice-k az alábbiak szerint alakul:

① A szöveges dokumentumok kezelésére a **Markdown** formátum jó választásnak tűnt, melynek segítségével egyszerű szöveges dokumentumban néhány karakterrel lehet jelölni a formázásokat. 

➁ **A GitHub nagyon jól működik együtt a Markdown dokumentumokkal.** A dokumentumok szerkesztésére lehetőség van a GitHub online felületén is, de természetesen a tapasztalt felhasználók szerkeszthetik a dokumentumokat a saját gépükön is. 

➂  A Markdown dokumentumok **weblappá szervezéséhez** a **DocFX** rendszert használjuk. A DocFX konfigurálása időigényes feladat, sok utána olvasást és kísérletezést, de ezt csak egyszer kell elvégezni, a sablon ezután másolható. 

➃ Az elkészült tartalom közzétételéhez két megoldást is használhatunk: 

**GitHub Pages** segítségével egyszerűen közzé tehető statikus tartalom, de ebben az esetben a látogatók hozzáférésének korlátozására nincs mód. 

Üzemeltetünk a **bit.uni-corvinus.hu** domain alatt egy szervert, melyen a tartalom csak Moodle-be bejelentkezett hallgatók számára érhető el a Moodle oldalon elhelyezett tevékenységre kattintva. Ebben az esetben bit.uni-corvinus.hu szerver a szabványos **LTI protokoll**on keresztül megkapja az adott tartalmat megnyitó hallgató nevét és email címét. Így tehető nyomon követhetővé, hogy hallgatók böngészőjében az egyes oldalak mettől meddig aktívak, illetve a görgethető tartalom melyik része jelenik meg éppen a képernyőn. A bit.uni-corvinus.hu automatikus értesítést kap a GitHub-tól, ha változik a tartalom. 