# Technikai Dokumentáció: E-Napló

## 1. Architektúra és Stack
A rendszer egy modern, monolitikus MVC (Model-View-Controller) architektúrára épül, amely felhőalapú (pl. Azure) skálázhatóságra van előkészítve.
* **Backend:** PHP 8.x, Laravel keretrendszer.
* **Frontend:** Vue.js, Inertia.js (API nélküli SPA élmény biztosítása), Tailwind CSS.
* **Adatbázis:** PostgreSQL vagy MySQL relációs adatbázis.
* **Infrastruktúra:** Docker-alapú konténerizáció (Laravel Sail).

## 2. Multi-tenancy Megközelítés
A rendszer **Row-level (oszlop szintű) multi-tenancy** modellt használ. Minden intézményfüggő adatbázistábla tartalmaz egy indexelt `school_id` Foreign Key-t. A backend szintjén egy beépített *Global Scope* gondoskodik arról, hogy minden Eloquent lekérdezés automatikusan kiegészüljön egy `WHERE school_id = X` feltétellel, ahol X az aktuálisan bejelentkezett felhasználó intézménye. Ez minimalizálja az adatszivárgás kockázatát.

## 3. Adatbázis Sématervezet (Core ERD)
* `schools`: id, name, address
* `users`: id, school_id, name, email, password, role
* `classes`: id, school_id, name, head_teacher_id
* `subjects`: id, school_id, name
* `grades`: id, student_id, teacher_id, subject_id, value, weight, created_at
* `audit_logs`: id, user_id, action, model_type, model_id, description, ip_address, created_at

## 4. Jogosultságkezelés (RBAC)
A hozzáférés-vezérlés robusztus middleware láncon keresztül történik. A rendszer nemcsak a felület (UI) szintjén rejti el a funkciókat, hanem a szerveroldali kontrollereknél (Form Requests és Policy osztályok) is szigorú backend validációt futtat (pl. egy tanár a `StoreGradeRequest`-ben csak akkor validálódik, ha az adott diák szerepel a tanár `teacher_subject_class` relációjában).

## 5. Audit és Megfigyelhetőség (Observability)
Minden kritikus modellhez (User, Grade) Laravel Observers van rendelve. A `created`, `updated` és `deleted` események automatikusan aszinkron feladatot (Job) generálnak, amely rögzíti a módosításokat az `audit_logs` táblába (régi érték, új érték, végrehajtó IP-je és ID-ja). A GDPR és az oktatási törvények miatt az "olvasási" események is naplózásra kerülnek egy dedikált HTTP Middleware-en keresztül.