# Frontend dokumentáció

A felhasználói felület használata során a lehetőség van az applikációban a következő műveletek végrehajtására:

Regisztráció
Bejelentkezés
Kijelentkezés
Böngészés a feltöltött CAFF fájlok között
Felhasználó láthatja és módosíthatja a saját adatait
Admin felhasználó, aki látja a többi usert

Az alábbi funkciók még nem készültek el a frontend oldalán:
Felhasználói profil törlése
CAFF feltöltése, letöltése
Kommentek böngészése, írása



### A frontend felépítése
A frontend szerkezete több részre bomlik az egyes komponensek funkcionalitása alapján. Található az applikációban:
* MainActivity, amely egy Activity, ez kezeli a bejelentkezés utáni képernyőkhöz tartozó Fragment-eket
* 2 további Activity: SignInActivity és SignOutActivity, amelyek a be- és kijelentkezést kezelik
* minden oldalhoz tartozik egy Fragment, amelyhez további FragmentViewModel is van, ha azt a képernyő komplexitása megköveteli
* az egyes megjelenítendő adatokhoz Model, valamint Adapter tartozik
* az alkalmazás alján egy BottomNavigationBar található, amely segítségével az oldalak közt navigálhatunk
* a resources mappában található XML layout fájlok meghatározzák az azokat használó Fragment felépítését
* a Navigation Graph meghatározza hogyan lehet az egyes Fragment-tekről navigálni a többire, ehhez szükség volt a backstack megfelelő kezelésére

## Képernyők

A képernyők közötti navigáció az applikáció alján található navigation bar segítségével történik

![](https://i.ibb.co/H713HWR/appbar.jpg)

A képen látható módon egymás mellett helyezkednek el a fő navigációs pontok ikonjai, segíti az átláthatóságot, hogy a képernyő ikonja, amint a felhasználó épp tartózkodik, ki van emelve valamint a neve is megjelenik.

### SignUpPage

![](https://i.ibb.co/4KzNRVJ/Screenshot-20221204-231924-My-Application.jpg)

A regisztrációs oldalon felhasználónév, email cím és jelszó segítségével tudunk regisztrálni. A SIGN UP gombra kattintva a megadott adatok bekerülnek az adatbázisba és a felhasználó a HomePage-re kerül.

### SignInPage

![](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/docs/FrontendPic/Login.png)
A bejelentkező oldalon a felhasználó a regisztrációnál megadott email cím és jelszó kombinációval tud belépni az alkalmazásba.

### HomePage

![](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/docs/FrontendPic/Menu.png)

A kezdőoldal, amiven bejelentkezés vagy az app megnyitása után először találkozunk. Innen egyrészt elérhetőek a főbb képernyők, amelyek egyébként a navigation bar-on is, valamint fontosabb tevékenységeket is indíthat a felhasználó innen (pl. kijelentkezés).

### WebShopPage

![](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/docs/FrontendPic/Caffs.png)

A képek böngészését lehetővé tevő képernyő, itt RecyclerView használtam a képek megjelenítésére, ehhez létre kellett hoznom egy RecyclerView elem XML leírását, Model-t a képekhez, valamint egy Adaptert ami ezeket kezeli és átadja a RecyclerView-nak. Az oldal megnyitásakor lekérjük a backend-től a CAFF-ok aktuális listáját, ebből hozzuk létre a listát a képernyőn.
Az egyes listaelemekre kattinva továbbjutunk azok részletes oldalára, ahol nagyobb méretben is megtekinthető a CAFF.

### WebShopItemPage

![](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/docs/FrontendPic/SelectedCaff.png)

A képet itt nagyobb méretben is megtekinthetjük, valamint böngészhetjük a megjegyzéseket.

### ProfilMenuPage

![](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/docs/FrontendPic/ProfileView.png)

Itt kijelentkezhet a felhasználó, esetleg átnavigálhat a profilja megtekintéséhez, vagy a profil szerkesztéséhez.

### ProfilSettingPage

![](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/docs/FrontendPic/EditProfile.png)

A felhasználó itt törölheti a profilját, vagy beállíthatja a felhasználónevét, jelszavát, esetleg új jelszót állíthat be a profiljához.

### ProfilCheckPage

![](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/docs/FrontendPic/GetUsrData.png)

A felhasználó itt megtekintheti a jelenlegi adatait.

### AdminPage

![](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/docs/FrontendPic/AdminUsers.png)

Admin a láthatja az adatbázisban tárolt felhasználókat, viszont más nem admin felhasználóknak ilyenkor egy üres képernyő jelenik meg.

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