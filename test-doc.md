#  Tesztelési Dokumentáció (Test Plan & Specifications)

## 1. Tesztelési Szintek (Test Levels)
* **Komponens/Egységtesztelés (Unit Testing):** A backend modellek relációinak, a metódusok számítási logikájának (pl. átlagszámítás) tesztelése PHPUnit segítségével.
* **Integrációs Tesztelés (Integration Testing):** Az adatbázis és a kód közötti interakciók ellenőrzése. Főként az RBAC rendszer és az adatbázis-tranzakciók tesztelése (pl. jegy mentése + audit log bejegyzés létrejötte egyetlen tranzakcióban).
* **Rendszertesztelés (System / Feature Testing):** Teljes felhasználói folyamatok tesztelése végponttól végpontig a Laravel HTTP tesztelési eszközeivel.

## 2. Tesztelési Típusok
* **Funkcionális Tesztelés:** Bejelentkezés, jegy rögzítése, statisztika lekérése.
* **Biztonsági (Határérték / Negatív) Tesztelés:** Horizontális és vertikális jogosultság-kiterjesztés (Privilege Escalation) kísérletek szimulálása.
* **Konkurencia Tesztelés:** Annak vizsgálata, hogy mi történik, ha két tanár egyszerre próbálja módosítani ugyanannak a diáknak ugyanazt a jegyét.

## 3. Kiemelt Tesztesetek (Test Cases)

### TC-001: Jegy rögzítése érvényes jogosultsággal
* **Előfeltétel (Precondition):** 'Tanár_A' be van jelentkezve, 'Diák_B' szerepel 'Tanár_A' 'Matek' órájának névsorában.
* **Lépések:** 1. Navigálás az osztályozó felületre.
  2. 'Diák_B' kiválasztása.
  3. '5'-ös érdemjegy kiválasztása, mentés gombra kattintás.
* **Várt Eredmény (Expected Result):** A rendszer 200 OK statusszal válaszol. A jegy bekerül a `grades` táblába. Létrejön egy bejegyzés az `audit_logs` táblában a létrehozás tényéről.

### TC-002: Jogosulatlan adathozzáférés kísérlete (Cross-tenant)
* **Előfeltétel (Precondition):** 'Tanár_X' bejelentkezve az 'Iskola_1'-ben. 'Diák_Y' az 'Iskola_2' tanulója.
* **Lépések:** 'Tanár_X' API kérést indít közvetlenül a `GET /api/students/{Diák_Y_ID}/grades` végpontra.
* **Várt Eredmény (Expected Result):** A rendszer 403 Forbidden vagy 404 Not Found hibát dob (a Global Scope miatt nem is találhatja az entitást). Az adat nem jelenik meg.

### TC-003: Többgyermekes szülői nézet ellenőrzése
* **Előfeltétel (Precondition):** 'Szülő_1' profiljához 'Gyerek_A' és 'Gyerek_B' van rendelve.
* **Lépések:** 1. Szülő bejelentkezik.
  2. UI-on 'Gyerek_B'-t választja ki a legördülő menüből.
* **Várt Eredmény (Expected Result):** A felület dinamikusan frissül. Az API hívás csak 'Gyerek_B' adatait adja vissza. Az audit logban rögzül, hogy 'Szülő_1' lekérte 'Gyerek_B' adatait.

## 4. Defektkezelés és Jelentés (Defect Management)
Minden talált hiba dokumentálása során kötelező megadni a reprodukálási lépéseket, a futtatott környezetet (böngésző, konténer verzió) és a hiba súlyosságát (Severity: Blocker, Critical, Major, Minor). A tesztesetek sikerességét egy folyamatos integrációs (CI) pipeline (pl. GitHub Actions) ellenőrzi minden commit után.