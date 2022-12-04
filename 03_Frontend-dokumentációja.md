# Frontend dokumentáció

A felhasználói felület használata során a lehetőség van az applikációban a következő műveletek végrehajtására:

Regisztráció
Bejelentkezés
Felhasználói profil törlése
Böngészés a feltöltött CAFF fájlok között
CAFF fájl letöltése
Kommentek böngészése

(A következőket különböző okból nem sikerült megvalósítani:
CAFF fájl fel-/letöltés (időhiány, valamint a dokumentációk használható része deprecated függvényeket használ)
Böngészés a feltöltött CAFF-ok közt (időhiány)
Komment írása a kiválasztott CAFF fájlhoz (kész az adatbázis Firestore-ban, össze is lett kötve az appal, elkészült a hierarchia tervezése is, az adatbázisba való írás is benne van a kódban, azonban valamiért olyan Exception-t kapok, amit nem sikerült időben megoldani)
Adminfelhasználó (időhiány)
)

### A frontend felépítése
A frontend szerkezete több részre bomlik az egyes komponensek funkcionalitása alapján. Található az applikációban:
* MainActivity, amely egy Activity, ez kezeli a bejelentkezés utáni képernyőkhöz tartozó Fragment-eket
* 2 további Activity: SignInActivity és SignOutActivity, amelyek a be- és kijelentkezést kezelik
* minden oldalhoz tartozik egy Fragment, amelyhez további FragmentViewModel is van, ha azt a képernyő komplexitása megköveteli
* az egyes megjelenítendő adatokhoz Model, valamint Adapter tartozik
* az alkalmazás alján egy BottomNavigationBar található, amely segítségével az oldalak közt navigálhatunk
* a resources mappában található XML fájlok meghatározzák az azokat használó Fragment felépítését
* a Navigation Graph meghatározza hogyan lehet az egyes Fragment-tekről navigálni a többire, ehhez szükség volt a backstack megfelelő kezelésére

## Képernyők

A képernyők közötti navigáció az applikáció alján található navigation bar segítségével történik

![](https://i.ibb.co/H713HWR/appbar.jpg)

A képen látható módon egymás mellett helyezkednek el a fő navigációs pontok ikonjai, segíti az átláthatóságot, hogy a képernyő ikonja, amint a felhasználó épp tartózkodik, ki van emelve valamint a neve is megjelenik.

### SignUpPage

![](https://i.ibb.co/4KzNRVJ/Screenshot-20221204-231924-My-Application.jpg)

A regisztrációs oldalon felhasználónév, email cím és jelszó segítségével tudunk regisztrálni. A jelszó hossza és a megerősítő mezőben lévő jelszóval való egyezés is ellenőrizve van. A SIGN UP gombra kattintva a megadott adatok bekerülnek a Firestore adatbázisba és a felhasználó a HomePage-re kerül.

### SignInPage

![](https://i.ibb.co/McsRfhZ/Screenshot-20221204-231919-My-Application.jpg)

A bejelentkező oldalon a felhasználó a regisztrációnál megadott email cím és jelszó kombinációval tud belépni az alkalmazásba. A bejelentkezés Firestore segítségével történik, az applikációban meg van valósítva, hogy bejelentkezés után saját készüléken ne kelljen az applikáció bezárása és újranyitása esetén újra bejelentkezni.

### HomePage

![](https://i.ibb.co/G7PYn6p/Screenshot-20221204-231803-My-Application.jpg)

A kezdőoldal, amiven bejelentkezés vagy az app megnyitása után először találkozunk. Innen egyrészt elérhetőek a főbb képernyők, amelyek egyébként a navigation bar-on is, valamint fontosabb tevékenységeket is indíthat a felhasználó innen (pl. kijelentkezés).

### WebShopPage

![](https://i.ibb.co/QJQVwPb/Screenshot-20221204-231808-My-Application.jpg)

A képek böngészését lehetővé tevő képernyő, itt RecyclerView használtam a képek megjelenítésére, ehhez létre kellett hoznom egy RecyclerView elem XML leírását, Model-t a képekhez, valamint egy Adaptert ami ezeket kezeli és átadja a RecyclerView-nak.
Az egyes listaelemekre kattinva pedig továbbjutunk annak részletes oldalára.

### WebShopItemPage

![](https://i.ibb.co/bzwfT0x/Screenshot-20221204-231819-My-Application.jpg)

![](https://i.ibb.co/2jRWW9j/Screenshot-20221204-231825-My-Application.jpg)

A képet itt nagyobb méretben is megtekinthetjük, valamint írhatunk kommentet (nem lett megvalósítva) és böngészhetjük a megjegyzéseket.

### ProfilMenuPage

![](https://i.ibb.co/kgZKLYK/Screenshot-20221204-231838-My-Application.jpg)

Itt kijelentkezhet a felhasználó (Firebase segíségével), vagy átnavigálhat a profilja megtekintéséhez, vagy a profil szerkesztéséhez.

### ProfilSettingPage

![](https://i.ibb.co/prR609V/Screenshot-20221204-231852-My-Application.jpg)

A felhasználó itt törölheti a profilját, vagy beállíthatja a felhasználónevét, jelszavát, esetleg új jelszót állíthat be a profiljához.

### ProfilCheckPage

![](https://i.ibb.co/rtwMcTJ/Screenshot-20221204-231845-My-Application.jpg)

A felhasználó itt megtekintheti a jelenlegi adatait.

## Kliens tesztelése

A tesztelés manuálisan történt.

**Felhasználó nincs bejelentkezve**
Ekkor a felhasználó semmilyen módon nem tud eljutni az applikáció kezdőoldalára, így annak funkcióihoz sem fér hozzá.

**Sikeres regisztráció**
A regisztrációs oldalon helyesen kitöltötte a felhasználó az összes mezőt és a SIGN UP gombra kattintott, ekkor pedig az alkalmazás kezdőoldalára jut.

**Sikertelen regisztráció**
A regisztrációs oldalon nem töltötte ki a felhasználó az összes mezőt vagy nem kattintott a SIGN UP gombra, ekkor nem történik semmi, vagy hibaüzenetet kap egy Toast formájában.

**Sikeres bejelentkezés**
A felhasználó a korábban regisztrációkor megadott adataival sikeresen bejelentkezik a SIGN IN gombra kattintva, ekkor a kezdőoldalra jut.

**Sikertelen bejelentkezés**
A felhasználó nem a korábban regisztrációkor megadott adataival próbál bejelentkezni, ekkor hibaüzenetet kap Toast formájában, vagy nem kattint a SIGN IN gombra, ekkor semmi sem történik.

**Sikeres kijelentkezés**
A felhasználó rákattint a kijelentezés gombra, ekkor a bejelentkező oldalra jut és Toast formájában jelzést kap, hogy sikeresen kijelentkezett.

**Sikeres felhasználó törlés**
A felhasználó rákattint a törlés gombra, ekkor a bejelentkező oldalra jut és Toast formájában jelzést kap, hogy sikeresen törölte a fiókját.