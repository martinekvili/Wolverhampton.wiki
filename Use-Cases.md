#Wolverhampton szoftver ellenőrző és tesztelő rendszer

##Use casek
Ezen a dokumentum hivatott a rendszer különböző *use case*-einek összegyűjtésére.

A rendszerben kétféle felhasználót különböztethetünk meg. Az egyik a tanár, aki feladatokat ír ki, és menedzseli a különböző kurzusokat. A másik pedig a diák, aki a kiírt feladatokra megoldásokat küldhet be, melyeket a rendszer leellenőriz, és közli az eredményt.

Most pedig lássuk a különböző *use case*-eket mind a két felhasználótípus esetében.

- ###Közös use casek  

    - ####Bejelentkezés

        Mind a két felhasználótípusnak be kell tudnia jelentkeznie böngészőből a vékonykliens alkalmazásba, felhasználónév - jelszó párossal. 

    - ####Beállítások
       Mind a két felhasználótípusnak elérhető kell, hogy legyen egy *Beállítások* felület, ahol például a jelszót tudják módosítani, vagy például a tanuló felhasználó az esetleges e-mail értesítéseket (új feladat került kiírásra valamelyik kurzusán, elbírálásra került a beadott megoldása, stb.).

- ###Tanuló

    - ####Kurzusok és kiírt feladatok listázása

        A tanulónak bejelentkezés után tudnia kell listáznia a kurzusokat, melyeken rész vesz, majd pedig a kurzusokon belül a kiírt feladatokat. A kiírt feladatokon látszik, hogy milyen állapotban vannak - ez lehet *Nincs megoldás* (frissen kiírva, még nem érkezett megoldás), *Beadva, rossz megoldás* (már érkezett megoldás az adott tanulótól, de nincs elfogadva) és *Beadva, jó megoldás*. Annak is látszania kell itt, hogy a feladatnak mikor van határideje, tehát, hogy érkezhet-e rá még megoldás.

    - ####Kiírt feladat részletei

        A tanuló egy kiírt feladatot megnyitva láthatja a feladat leírását, és egyéb adatait, majd pedig az általa addig benyújtott megoldások eredményeit (sikeres, sikertelen, mi a hiba oka, stb.).

    - ####Beadott megoldások részletei

        A tanuló ez egyik beadott megoldására kattintva annak részleteit tudja megnézni, például mi volt a fordítási hiba, mi volt a kimenet, satöbbi. Ez egy rossz beadás esetén segítséget jelenthet a hiba megtalálásához, és javításához.

    - ####Feladat beadása

        A tanuló tud beadni egy megoldást a kiírt feladatra. Ekkor folyamatában látja, hogy éppen hanyadik a feldolgozási sorban, majd pedig ha rá került a sor, akkor figyelemmel követheti, hogy éppen melyik részfolyamat zajlik, és ezen hogyan szerepel a megoldása.