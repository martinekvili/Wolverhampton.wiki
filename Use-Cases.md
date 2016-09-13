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

        A tanuló egy kiírt feladatot megnyitva láthatja a feladat leírását, beadási határidejét és egyéb adatait, majd pedig az általa addig benyújtott megoldások eredményeit (sikeres, sikertelen, mi a hiba oka, stb.).

    - ####Beadott megoldások részletei

        A tanuló ez egyik beadott megoldására kattintva annak részleteit tudja megnézni, például mi volt a fordítási hiba, mi volt a kimenet, satöbbi. Ez egy rossz beadás esetén segítséget jelenthet a hiba megtalálásához, és javításához.

    - ####Feladat beadása

        A tanuló tud beadni egy megoldást a kiírt feladatra, amennyiben annak még nem telt le a beadási határideje. Ekkor folyamatában látja, hogy éppen hanyadik a feldolgozási sorban, majd pedig ha rá került a sor, akkor figyelemmel követheti, hogy éppen melyik részfolyamat zajlik, és ezen hogyan szerepel a megoldása.

- ###Tanár

    - ####Kurzusok és kiírt feladatok listázása

        A tanár felhasználónak is tudnia kell listázni a hozzá tartozó kurzusokat, és a rajta kiírt feladatokat, azonban számára más információk a lényegesek, mint a tanuló esetében.

    - ####Kurzushoz tanulók hozzárendelése

        A tanár felhasználónak tudnia kell viszonylag kényelmesen tanulókat hozzárendelni az adott kurzushoz. Ez talán úgy megoldható, hogy egy neptun-kód listát (csv fájl, vagy hasonló) ad meg, és a megadott tanulók kerülnek hozzárendelésre. Amennyiben olyan neptun kódot is ad meg, amihez még nem tartozik felhasználó, abban az esetben ez létrehozásra kerül.

    - ####Újabb feladat kiírása

        A tanár felhasználó ki tud írni újabb feladatot, itt megadja a leírást, a beadási határidőt, a teszt projektet, a beadandó fájlokat, és az elvárt kimenetet. Itt adhatja meg, hogy milyen mennyiségű memóriát használhat a program, mennyi idő alatt kell lefutnia. Az elvárt kimenet akár opcionális is lehet, ha a feladat teljesítésének feltétele csupán az időben lefutás.

    - ####Kiírt feladat részletei

        A tanár a kiírt feladat részleteinél listázva látja a tanulók utolsó beadásának eredményét (*Nem adott be*, *Beadott - rossz*, *Beadott - jó*). Ennek alapján tudja akár egy másik rendszerbe átvezetni az eredményeket.

-----------------------

Végezetül pedig lássunk még két különlegesebb szerepű aktort a rendszerben.

- ###Admin

    Az előbbiekben felvázolt felhasználótípusokon kívül még szükség lesz egy adminisztrátor jellegű felhasználóra is. Ugyanis mint láttuk, a tanár felhasználók adminisztrációs feladatait megkönnyítendő a tanulói felhasználók automatikusan jönnek létre (így a tanulók felhasználónevei mindig a neptun kód). Azonban a tanár felhasználók és kurzusok létrehozását és ezek összerendelését egy speciális felhasználónak kell végeznie. Ez az egyedi *admin* felhasználó.

- ###Automata aktor

    Az előzőekkel ellentétben ez az aktor nem egy felhasználási módot testesít meg, hanem maga a szerver belső működéséhez szükséges. Ugyanis amikor egy diák elindít egy kiértékelési folyamatot, az nem azonnal indul el, hanem aszinkron módon, bekerül egy várakozási sorba. Az automata feladata, hogy a sorban következő feladatokat végrehajtsa, és közben értesítse az érdekelt felhasználó(ka)t az aktuális helyükről a várakozási sorban, és a kiértékelés állapotáról.