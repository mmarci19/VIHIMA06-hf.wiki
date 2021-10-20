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

