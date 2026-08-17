#  E-Napló Fejlesztési Terv

**1. Fázis: Alapok és Architektúra (1-2. hét)**
* Projekt inicializálás (Docker konténerek, Laravel beállítások).
* `Schools` és `Users` adatbázis migrációk elkészítése.
* Global Scope implementálása a `school_id` alapján történő adat-szeparáláshoz.
* Kezdeti Seederek megírása (dummy iskolák és userek generálása teszteléshez).

**2. Fázis: Jogosultságok és Biztonság (3. hét)**
* Szerepkörök (Roles) és Jogosultságok (Permissions) integrálása.
* Alapvető végpont-védelmek (Middleware) elkészítése.

**3. Fázis: Entitások és Kapcsolatok (4-5. hét)**
* `Subjects` (Tantárgyak) és `Classes` (Osztályok) migrációk és ORM modellek.
* Kapcsolótáblák elkészítése (`class_student`, `parent_student`, `teacher_subject_class`).
* Eloquent relációk (hasMany, belongsToMany) tesztelése kódszinten.

**4. Fázis: Üzleti Logika és Naplózás (6-7. hét)**
* `Grades` (Érdemjegyek) CRUD műveleteinek implementálása.
* Validációs szabályok (Form Requests): jogosultság ellenőrzése jegybeíráskor.
* Audit Log rendszer bevezetése (Eloquent Observers a módosításokhoz, Middleware a megtekintésekhez).
* Aszinkron sorok (Queues) beállítása a naplózás tehermentesítésére.

**5. Fázis: Felhasználói Felület (UI) (8-10. hét)**
* Frontend keretrendszer (Vue.js + Inertia.js + Tailwind) integrálása.
* Autentikációs felületek és dinamikus menürendszer kialakítása.
* Szerepkör-specifikus Dashboardok (Igazgatói, Tanári, Szülői/Diák) lekódolása.

**6. Fázis: Minőségbiztosítás (11-12. hét)**
* Automatizált tesztek írása (Unit és Feature).
* Audit logok és jogosultsági határesetek manuális és automatizált ellenőrzése.