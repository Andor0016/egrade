# egrade

Egy modern, többiskolás (multi-tenant) elektronikus napló és oktatási adminisztrációs rendszer, amely egyetlen központi infrastruktúrából szolgál ki egymástól teljesen szeparált intézményeket.

## Főbb funkciók
* **Multi-tenant architektúra:** Intézményi szintű adatszeparálás (Row-level multi-tenancy).
* **Szerepkör alapú hozzáférés (RBAC):** Finomhangolt jogosultságkezelés 6 különböző felhasználói szintre.
* **Részletes Audit Log:** Minden adatlekérés és módosítás szigorú naplózása a visszaélések elkerülése végett.
* **Komplex kapcsolatok kezelése:** Szülők több gyermekhez rendelése, tanárok specifikus tárgyakhoz és osztályokhoz rendelése.

## Szerepkörök
1. **Admin:** Rendszerszintű hozzáférés, új iskolák és globális beállítások kezelése.
2. **Igazgató:** Intézményen belüli teljes körű adminisztráció (felhasználók, osztályok kezelése).
3. **Osztályfőnök:** Saját osztály diákjainak teljes körű monitorozása, igazolások kezelése.
4. **Tanár:** Hozzárendelt osztályok és tantárgyak értékelése, hiányzások rögzítése.
5. **Szülő:** Hozzárendelt gyermek(ek) adatainak megtekintése (több gyermek esetén profilváltással).
6. **Diák:** Saját eredmények és órarend megtekintése.

## Telepítés (Fejlesztői környezet)

A projekt Docker (Laravel Sail) környezetet használ.

1. Repozitórium klónozása: `git clone [repo_url]`
2. Függőségek telepítése: `composer install` és `npm install`
3. Környezeti változók: `cp .env.example .env`
4. Docker konténerek indítása: `sail up -d`
5. Adatbázis migráció és tesztadatok: `sail artisan migrate --seed`
6. Frontend build: `npm run dev`