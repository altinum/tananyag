 

# A hozzáférés korlátozása

## 1 GitHub Pages

GitHub Pages a hozzáférés korlátozására nem kínál sok lehetőséget:

\-     Vagy nyilvánossá tesszük a tartalmat

\-     Vagy csak azok számára tesszük elérhetővé, akik amúgy is joggal rendelkeznek a repozitórium kezeléséhez

Ez a gyakorlatban azt jelenti, hogy ha GitHub Pages-en tesszük közzé az anyagainkat, akkor azok kikerülnek a nyílt webre. Github prémium előfizetéssel lehet csak jogosultságot osztogatni, de csak Github felhasználóknak. Így ez az út nem járható. 

## 2 Saját szerver

Saját szerver használatával korlátozható az anyagok elérése. A felhasználók azonosítását mindenképpen a meglévő egyetemi infrastruktúrával kell csatlakozni – külön, például egyetemi e-mail címről történő regisztráció nem elfogadható megoldás. Az ISZK-n kívül jogi akadályokba ütközik a hallgatók adatainak tárolása. 

Az LMS rendszerek összekötésére született meg a szabványosított **LTI (Learning Toolt Integration) protokoll**. A Moodle a beépítet `External Tool`/`Külső eszköz` tevékenységen keresztül ad lehetőséget külső szerveren tárolt tartalom LTI protokollon keresztül történő elérésére. Az `External Tool` Moodle alapértelmezett telepítésénél engedélyezve van. (Az Egyetemen le volt tiltva, újra kellett engedélyezni.) 

Az `External Tool`/`Külső eszköz` tevékenységen keresztül hivatkozott szerver – esetünkben a bit.uni-corvinus.hu – OAUTH hitelesítve kapja meg a Moodle-be bejelentkezett felhasználó nevét és e-mail címét, valamint Moodle azonosítóját. 

Érdemes lehet megjegyezni, hogy Neptun kód nem áll rendelkezésre. A *Moodle azonosító* hallgatónként egyedi, a Moodle hallgatókat tároló táblájának automatikusan növelt kulcsmezőjéről van szó. Ez az adat a személyiségi jogokhoz kötődő kérdések tisztázása után használati metrikák készítésére is alkalmas.

A Moodle és az LTI használata jogi szempontból megköveteli azt, hogy a hivatkozott szerver az egyetemi infrastruktúrán belül üzemeljen, mivel a felhasználó neve és opcionálisan e-mail címe, mely átadásra kerül, érzékeny adatnak minősül. 

Előny viszont, hogy Moodle oldalon nem igényel szoftverfejlesztést. Egy egyedileg fejlesztett Moodle beépülő a Moodle-ben tárolt összes adathoz hozzáférne, a biztonsági audit pedig gyakorlatilag kivitelezhetetlen.

A fent vázolt scenario élesben működik.