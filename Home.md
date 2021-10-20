# Use case-ek

## Diagram
![](https://i.imgur.com/4xFGBia.png)

*1. Use case diagram*

## Felsorolás

| Sorszám     | 1                                                                                                                                     |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------|
| Név         | Regisztráció                                                                                                                          |
| Aktor       | Felhasználó     
| Előfeltétel | -                                                                                                                                     |
|   Folyamat  | 1. A felhasználó rákattint a regisztráció gombra. <br /> 2. Az űrlap megjelenik, a felhasználó kitölti. <br /> 3. A felhasználó beküldi az űrlapot. |
| Utófeltétel | A felhasználó regisztrálva van.                                                                                                       |


| Sorszám     | 2                                                                                                                                     |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------|
| Név         | Bejelentkezés|
| Aktor       | Felhasználó                                                                                                                           |
| Előfeltétel | -                                                                                                                                     |
|   Folyamat  | 1. A felhasználó kitölti a bejelentkezéshez szükséges adatokat. <br /> 2. Megnyomja a belépés gombot.|
| Utófeltétel | A felhasználó be van ejel.     

| Sorszám     | 3                                                                                                                                     |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------|
| Név         | CAFF feltöltés|
| Aktor       | Felhasználó                                                                                                                           |
| Előfeltétel | Legyen bejelentkezve.                                                                                                                 |
|   Folyamat  | 1. A felhasználó rákattint a feltöltés gombra. <br /> 2. Kiválasztja a fájlt. <br /> 3. Rákattint a feltöltés gombra.                 |
| Utófeltétel | A kép fel van töltve.

| Sorszám     | 4                                                                                                                                     |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------|
| Név         | CAFF letöltés|
| Aktor       | Felhasználó                                                                                                                           |
| Előfeltétel | Legyen bejelentkezve.                                                                                                                 |
|   Folyamat  | 1. Kiválasztja a CAFF-ot. <br /> 2. Rákattint a letöltés gombra.                                                                      |
| Utófeltétel | A kép le van töltve.

| Sorszám     | 5                                                                                                                                     |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------|
| Név         | CAFF keresés|
| Aktor       | Felhasználó                                                                                                                           |
| Előfeltétel | Legyen bejelentkezve.                                                                                                                 |
|   Folyamat  | 1. Rákattint a böngészés gombra  <br /> 2. A megjelenő oldalon a feltöltött CAFF-ok között böngészget.                                |
| Utófeltétel | A képek megjelennek.

| Sorszám     | 6                                                                                                                                     |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------|
| Név         | Komment hozzáfűzése|
| Aktor       | Felhasználó                                                                                                                           |
| Előfeltétel | Legyen bejelentkezve.                                                                                                                 |
|   Folyamat  | 1. A felhasználó kiválaszt egy képet. <br /> 2. A megjelenő oldalon a hozzászólást fűzhet hozzá.                                      |
| Utófeltétel | A komment megjelenik az oldalon.

| Sorszám     | 7                                                                                                                                     |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------|
| Név         | Felhasználó módosítása|
| Aktor       | Admin                                                                                                                           |
| Előfeltétel | Legyen bejelentkezve.                                                                                                                 |
|   Folyamat  | 1. Kiválasztja a felhasználót. <br /> 2. Módosításra kattintva megjelennek az adatok szerkeszthető űrlapként. <br /> 3. Az adatok módosítása után elmentődnek.                                      |
| Utófeltétel | A felhasználók adatai módosultak.

| Sorszám     | 8                                                                                                                                     |
|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------|
| Név         | Felhasználó törlése|
| Aktor       | Admin                                                                                                                           |
| Előfeltétel | Legyen bejelentkezve.                                                                                                                 |
|   Folyamat  | 1. Kiválasztja a felhasználót. <br /> 2. Törlés gombra kattint. <br />                                 |
| Utófeltétel | A felhasználók törlődött.


# Sebezhetőség, kockázat elemzés
## Adatfolyam-diagram
![data-flow](https://github.com/mmarci19/VIHIMA06-hf/blob/main/images/DataFlow%20Diagram%20v2.png)

*2. Adatfolyam diagram*

## Lehetséges támadások
* Felhasználó megpróbálja más felhasználók adatait módosítani, pedig ezt csak admin teheti meg. (spoofing)
* Felhasználó megpróbál más felhasználók adataihoz hozzáférni, pedig csak admin férhet hozzá. (spoofing)
* Felhasználó megpróbál bejelentkezés nélkül feltölteni, letölteni vagy böngészni. (spoofing)
* Felhasználó más nevében próbál feltölteni. (tampering)
* Sok felhasználó kezelhetetlen mennyiségű kérést küldeni. (denial of service)
* Felhasználó megpróbál adminként bejelentkezni. (elevation of privilege)

## Biztonsági követelmények és mechanizmusok:
* Autentikáció használata:
    - Az oldal funkcióinak nagy része bejelentkezéshez kötött. Felhasználók azonosítása email-cím-jelszó párossal történik
    - Amennyiben egy autentikációhoz kötött funkciót autentikálatlan felhasználó kísérel meg meghívni, a kérést elutasítjuk.
* Autorizáció:
    - Autentikált felhasználók közt is különféle szerepköröket különböztetünk meg. A két lehetséges szerepkör a Felhasználó és az Admin. Az Admin rendelkezik a felhasználó összes jogosultságával, viszont azon felül további műveleteket jogosult végrehajtani, ide tartozik a többi felhasználó adatainak módosítása és felhasználók törlése.
    - Amennyiben adminisztrátor szerepkörhöz kötött műveletet kísérel meg nem adminisztrátor végrehajtani, a kérést elutasítjuk.
* Felhasználók jelszavainak védelme:
    - Esetleges adatszivárgás esetén nem szeretnénk, hogyha a felhasználóink jelszavai kiszivárognának. Ennek érdekében a felhasználói jelszavakat hashelve és saltolva tároljuk.
    - Annak érdekében, hogy a felhasználói fiókokba történő illetéktelen belépések esélyét csökkentsük, a felhasználók jelszavaival kapcsolatban különféle biztonsági követelményeket támasztunk, ami megszabja, hogy legalább milyen komplexitásúnak kell lennie egy adott jelszónak.
* Feltöltött fájlok ellenőrzése:
    - A felhasználók nem tölthetnek fel tetszőleges fájlokat, kizárólag a CAFF specifikációjának megfelelő formátumút.
    - A felhasználók által feltöltött fájlok tartalmát feltöltéskor ellenőrizzük, nem megfelelő formátumú állományt nem engedünk elmenteni






# UML komponens diagram
![](https://github.com/mmarci19/VIHIMA06-hf/blob/main/images/Component%20Diagram.png)

*1. UML komponens diagram*

# UML szekvencia diagramok

![](https://github.com/mmarci19/VIHIMA06-hf/blob/main/images/RegisztracioSzekvencia.png)

*2. Regisztráció szekvenciadiagramja*

![](https://github.com/mmarci19/VIHIMA06-hf/blob/main/images/BejelentkezesSzekvencia.png)

*3. Bejelentkezés szekvenciadiagramja*

![](https://github.com/mmarci19/VIHIMA06-hf/blob/main/images/KepekSzureseSzekvencia.png)

*4. Kép keresésének szekvenciadiagramja*

![](https://github.com/mmarci19/VIHIMA06-hf/blob/main/images/caff-upload-sequence.png)

*5. CAFF feltöltésének szekvenciadiagramja*

![](https://github.com/mmarci19/VIHIMA06-hf/blob/main/images/delete-user-sequence.png)

*6. Felhasználó törlésének szekvenciadiagramja*





# Tesztelési terv

## Funkcionális tesztesetek:
* Regisztráció:
    - Megfelelő formátumú email címmel: Az elvárt kimenet, hogy az adatbázisban létrejön az adott email címmel egy felhasználó.
    - Nem megfelelő email címmel: Az elvárt kimenet, hogy az adatbázisban nem jön létre új felhasználó.
* Bejelentkezés:
    - Egy létező felhasználó email címének és jelszavának megadása esetén, az Autentikációs komponens jóváhagyja a bejelentkezést.
    - Egy nem létező felhasználó email címének és jelszavának megadása esetén, az Autentikációs komponens nem hagyja jóvá a bejelentkezést.
* Feltöltés és letöltés:
    - Egy megfelelő CAFF formátumú fájl feltöltése esetén, a fájl mentődik az adatbázisba.
    - Egy nem CAFF formátumú fájl feltöltése esetén a fájl nem mentődik az adatbázisba.
    - Egy CAFF fájl lekérésekor az adatbázis egy megfelelő formátumú CAFF fájlt ad vissza.
* Keresés:
    - Az adatbázisban elmentünk egy CAFF fájlt leírással együtt, majd a keresési feltételnek megadjuk a leírás egy részét és elvárjuk, hogy a funkció visszaadja a létrehozott CAFF fájlt.
    - Az adatbázisban elmentünk egy CAFF fájlt leírással együtt, majd a keresési feltételnek egy a leírástól független szöveget adunk meg és elvárjuk, hogy a funkció ne adja vissza a létrehozott CAFF fájlt.
* Komment:
    - Létrehozunk egy CAFF fájlt az adatbázisban, majd meghívjuk rá a komment létrehozása funkciót. Elvárjuk, hogy az adatbázisban megjelenjen a komment.
* Admin funkciók:
     - Felhasználó törlése:
        1. Ha admin felhasználó próbál meg felhasználót törölni, akkor a törlés végbemegy és az adatbázisból eltűnik a felhasználó.
        2. Ha nem admin felhasználó próbál meg felhasználót törölni, akkor a törlés nem megy végbe.
     - Felhasználó módosítása:
        1. Admin módosítja egy felhasználó admin jogosultságát, ennek hatására a felhasználó adminná változik.
        2. Egy felhasználó próbálja módosítani egy felhasználó admin jogosultságát, de a módosítás nem megy végbe.

## Biztonsági tesztelés:
* A weboldal backendje ASP.NET technológiát használva készül, a kód statikus ellenőrzésére a Security Code Scan tool-t (https://github.com/security-code-scan/security-code-scan) fogjuk használni. 
* A frontend forráskódjának statikus elemzésére SonarLintet használunk.
* Natív CAFF parser tesztelése:
     - A C/C++ kód statikus elemzésére SonarQube-t fogunk használni.
     - A natív komponens dinamikus tesztelését Valgrind segítségével valósítjuk meg.



