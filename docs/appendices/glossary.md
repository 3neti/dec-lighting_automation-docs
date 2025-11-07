# 📚 Glossary

Comprehensive glossary of terms, acronyms, and concepts used in the Lighting Automation System documentation.

---

## A

**Activity Log**  
Audit trail system powered by Spatie's Laravel Activity Log package. Tracks all create, update, and delete operations on switches and users. Stores who made changes and what changed.

**Admin**  
User type with full system access. Can manage switches, users, web settings, and all administrative functions. Contrasts with "User" type which has read-only access.

**API Endpoint**  
A specific URL path that handles HTTP requests. Examples: `/getSwitchList`, `/update_switch_post`. Used by AJAX calls from the frontend.

**APP_KEY**  
Laravel application encryption key stored in `.env` file. Used for encrypting sessions, cookies, and other sensitive data. Generated via `php artisan key:generate`.

**Artisan**  
Laravel's command-line interface tool. Used for running migrations, clearing cache, and other maintenance tasks. Example: `php artisan migrate`.

---

## B

**Base64**  
Encoding scheme used to store logo images in the database as text. Converts binary image data to ASCII string for LONGBLOB storage.

**Bcrypt**  
Password hashing algorithm used by Laravel. One-way encryption that creates irreversible password hashes. Work factor of 10 rounds by default.

**Blade**  
Laravel's templating engine. Uses `.blade.php` file extension. Provides directives like `@if`, `@foreach`, `@csrf` for dynamic HTML generation.

**Bootstrap**  
Frontend CSS framework used for responsive UI components. Version 4.x/5.x used in the system for layout, forms, buttons, and modals.

---

## C

**Causer**  
In activity logging, the user who performed an action. Stored as `causer_id` in the activity_log table. Set manually via `$activity->causer_id = Session::get('loginID')`.

**CSRF (Cross-Site Request Forgery)**  
Security vulnerability where unauthorized commands are transmitted from a trusted user. Protected by Laravel's CSRF middleware and `@csrf` tokens in forms.

**CSV (Comma-Separated Values)**  
Not used in this system (unlike CAMR). Switch configuration is file-based, not CSV-based.

---

## D

**DataTables**  
jQuery plugin for interactive tables. Provides searching, sorting, pagination, and AJAX loading. Used via Yajra DataTables Laravel package for server-side processing.

**DEC**  
Default branding/logo for the system. DEC Corporation appears to be the system developer or integrator.

**Default Web Settings**  
System configuration option to reset web page settings to original DEC branding (logo, title "Lighting Automation System", width values 70/100px).

---

## E

**.env File**  
Environment configuration file storing sensitive settings (database credentials, APP_KEY, mail config). Never committed to version control. Located at project root.

**Eloquent**  
Laravel's ORM (Object-Relational Mapping) system. Provides object-oriented database interaction via models like `SwitchModel`, `UserAccountModel`.

---

## F

**Fillable**  
Eloquent model property defining which fields can be mass-assigned. Example: `protected $fillable = ['switch_name', 'switch_state']`. Protects against mass assignment vulnerabilities.

**Foreign Key**  
Database relationship constraint. Example: `created_by_user_idx` references `user_id` in user_tb. Ensures referential integrity.

---

## G

**GET Request**  
HTTP method for retrieving data. Used for displaying pages and fetching data without side effects. Example: loading switch list page.

---

## H

**Hardware Module**  
Physical device that controls actual lighting relays. Communicates with Laravel system via file-based protocol. Polls switch_state and switch_timer files.

**Hash**  
Laravel's Facade for password hashing. Methods: `Hash::make()` to hash, `Hash::check()` to verify. Uses bcrypt algorithm.

**Heartbeat**  
Timestamp indicating last communication from hardware module. Updated every ~30 seconds by hardware. Stored in `las_switch_tb.heart_beat` column.

**HTTPS**  
Secure HTTP protocol using TLS/SSL encryption. Required for production deployments to protect credentials and session data.

---

## I

**InnoDB**  
MySQL storage engine used by default. Supports transactions, foreign keys, and crash recovery. All system tables use InnoDB.

---

## J

**jQuery**  
JavaScript library used for DOM manipulation, AJAX requests, and event handling. Required by DataTables and used throughout the UI.

**JSON**  
JavaScript Object Notation. Data format used for AJAX responses and activity log properties. Example: `{'success': 'Switch updated'}`.

---

## L

**LAS**  
Lighting Automation System. Prefix used in controller and model names (LASSwitchController, LASUserListController, LASWebpageController).

**Laravel**  
PHP web application framework. Version 8.x used in this system. Provides MVC architecture, ORM, routing, authentication, etc.

**Login ID**  
Session key storing authenticated user ID. Set via `Session::put('loginID', $user->user_id)`. Checked by AuthCheck middleware.

**LONGBLOB**  
MySQL data type for storing large binary objects (up to 4GB). Used for logo image storage in web_page_settings table.

---

## M

**Middleware**  
Laravel's filtering mechanism for HTTP requests. Examples: `authCheck` (requires login), `AlreadyLoggedIn` (redirects if logged in).

**Migration**  
Database schema version control. PHP files in `database/migrations/` that create/modify database structure. Run via `php artisan migrate`.

**Model**  
Eloquent class representing database table. Examples: `SwitchModel`, `UserAccountModel`, `WebPageSettingsModel`. Located in `app/Models/`.

**Module ID**  
Hardware module identifier used in file naming. Combined with relay number to create unique switch address (e.g., `1_3` = module 1, relay 3).

---

## N

**Namespace**  
PHP organizational structure for classes. Example: `App\Models\SwitchModel`, `App\Http\Controllers\LASSwitchController`.

---

## O

**Offline**  
Switch status when heartbeat timestamp is older than 2 minutes. Indicates hardware module not communicating with system.

**Online**  
Switch status when heartbeat timestamp is less than 2 minutes old. Indicates hardware module actively communicating.

**ORM (Object-Relational Mapping)**  
Database abstraction layer. Laravel's Eloquent ORM maps database tables to PHP objects.

---

## P

**Panel**  
Grouping mechanism for switches. Stored in `switch_panel_name` field. Used to organize switches by location or function.

**POST Request**  
HTTP method for submitting data. Used for create, update, delete operations. Requires CSRF token in Laravel.

**Primary Key**  
Unique identifier for database records. Examples: `switch_id`, `user_id`, `config_id`. Auto-incrementing integers.

---

## Q

**Query Builder**  
Laravel's fluent interface for database queries. Example: `DB::table('las_switch_tb')->where('switch_state', 1)->get()`.

---

## R

**Relay**  
Electrical switch controlled by hardware module. Each module has multiple relays (identified by relay_no).

**Relay Number**  
Numeric identifier for specific relay on a hardware module. Combined with module_id for unique addressing.

**RemixIcon**  
Icon library used in the UI. Provides consistent iconography throughout the interface.

**Route**  
URL pattern mapped to controller action. Defined in `routes/web.php`. Example: `Route::post('/update_switch_post', [LASSwitchController::class, 'update'])`.

---

## S

**Session**  
Server-side storage for user data across requests. Stores `loginID` for authentication. Driver: database (stores in `sessions` table). Lifetime: 120 minutes.

**Spatie Activity Log**  
Third-party Laravel package for tracking model changes. Automatically logs create/update/delete operations on models using `LogsActivity` trait.

**Storage**  
Laravel's filesystem abstraction. Default disk: `storage/app/`. Used for switch_state and switch_timer files.

**Switch State**  
Current desired ON/OFF status of a switch. Values: 1=ON, 2=OFF (not 0/1!). Stored in `switch_state` column and files.

**Switch Timer**  
Scheduled ON/OFF times for automatic switch control. Format: "HH:MM:SS,HH:MM:SS" (ON time, OFF time). Stored in switch_timer files.

---

## T

**Tinker**  
Laravel's interactive REPL (Read-Eval-Print Loop). Access via `php artisan tinker`. Allows direct interaction with application code and database.

**Trait**  
PHP code reuse mechanism. Example: `LogsActivity` trait adds activity logging to models.

---

## U

**utf8mb4**  
MySQL character set supporting full Unicode including emojis. Used as default charset with utf8mb4_unicode_ci collation.

**User Type**  
Role designation: "Admin" or "User". Determines access level. Case-sensitive. No formal role middleware (checked in views only).

---

## V

**Validation**  
Input checking before processing. Laravel's validation rules ensure data integrity. Example: `'switch_name' => 'required|unique:las_switch_tb'`.

**View**  
Blade template file for rendering HTML. Located in `resources/views/`. Example: `las_switch_dashboard.blade.php`.

---

## W

**Web Page Settings**  
Customization options for UI appearance. Includes navigation title, logo, logo widths. Single-row table: `web_page_settings`.

**www-data**  
Default web server user on Ubuntu/Debian systems. File permissions must allow www-data to read/write storage directories.

---

## X

**XSS (Cross-Site Scripting)**  
Security vulnerability where malicious scripts are injected. Protected by Blade's automatic output escaping `{{ }}`.

---

## Y

**Yajra DataTables**  
Laravel package for server-side DataTables processing. Handles AJAX data loading, pagination, searching, sorting for large datasets.

---

## Z

**Zsh**  
Unix shell (common on macOS). Alternative to Bash. Shell choice doesn't affect system operation.

---

## Common File Paths

| Path | Description |
|------|-------------|
| `storage/app/switch_state/` | Switch ON/OFF command files |
| `storage/app/switch_timer/` | Switch scheduling files |
| `storage/logs/laravel.log` | Application log file |
| `storage/framework/sessions/` | File-based sessions (if driver=file) |
| `app/Models/` | Eloquent model classes |
| `app/Http/Controllers/` | Controller classes |
| `app/Http/Middleware/` | Middleware classes |
| `resources/views/` | Blade template files |
| `routes/web.php` | Route definitions |
| `database/migrations/` | Migration files |
| `config/` | Configuration files |
| `.env` | Environment variables |

---

## Database Tables

| Table | Purpose | Primary Key |
|-------|---------|-------------|
| `las_switch_tb` | Switch definitions and states | switch_id |
| `user_tb` | User accounts | user_id |
| `web_page_settings` | UI customization | (single row) |
| `activity_log` | Audit trail | id |
| `sessions` | User sessions | id |
| `las_panel_tb` | Panel reference data | panel_id |

---

## Key Concepts

**Switch State Values**  
- `1` = ON
- `2` = OFF
- NOT 0 and 1!
- NOT true/false!

**File Naming Convention**  
`{module_id}_{relay_no}`  
Examples: `1_3`, `2_5`, `10_8`

**Switch Status Logic**  
- `heart_beat` IS NULL → "No Data"
- `heart_beat` < 2 minutes ago → "Online"
- `heart_beat` ≥ 2 minutes ago → "Offline"

**Session Key**  
`loginID` = user_id (NOT "user_id" or "userId")

**User Types**  
- "Admin" (case-sensitive, capital A)
- "User" (case-sensitive, capital U)

---

## Acronyms Quick Reference

| Acronym | Full Form |
|---------|-----------|
| API | Application Programming Interface |
| AJAX | Asynchronous JavaScript and XML |
| CRUD | Create, Read, Update, Delete |
| CSRF | Cross-Site Request Forgery |
| CSS | Cascading Style Sheets |
| DB | Database |
| HTML | HyperText Markup Language |
| HTTP | HyperText Transfer Protocol |
| HTTPS | HTTP Secure |
| JS | JavaScript |
| JSON | JavaScript Object Notation |
| JWT | JSON Web Token (not used) |
| LAS | Lighting Automation System |
| MVC | Model-View-Controller |
| ORM | Object-Relational Mapping |
| PHP | PHP: Hypertext Preprocessor |
| REPL | Read-Eval-Print Loop |
| REST | Representational State Transfer (not strictly RESTful) |
| SQL | Structured Query Language |
| SSL | Secure Sockets Layer |
| TLS | Transport Layer Security |
| UI | User Interface |
| URL | Uniform Resource Locator |
| UTF-8 | 8-bit Unicode Transformation Format |
| XSS | Cross-Site Scripting |

---

## Related Documentation

- [Architecture](../architecture.md) - System design and components
- [Database Schema](../database-schema.md) - Detailed table structures
- [Models](../models.md) - Eloquent model documentation
- [Developer Notes](developer-notes.md) - Technical implementation details

---

**Last Updated:** 2024-11-07  
**Document Version:** 1.0  
**Maintainer:** DEC Corporation
