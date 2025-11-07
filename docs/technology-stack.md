# 🔧 Technology Stack

## Backend Framework

### Laravel 8

**Version:** 8.x  
**PHP Requirements:** 7.3, 7.4, 8.0, or 8.2

**Core Features Used:**
- **Eloquent ORM** - Database abstraction
- **Blade Templating** - View rendering
- **Middleware** - Request filtering
- **Validation** - Form validation
- **File Storage** - Hardware communication files
- **Session Management** - Database-backed sessions
- **Hashing** - Password security
- **Facades** - Simplified access to services

---

## PHP Packages (Composer)

### Data Presentation

#### yajra/laravel-datatables-oracle (^9.0)

**Purpose:** Server-side DataTables processing

**Usage:**
```php
return DataTables::of($data)
    ->addIndexColumn()
    ->addColumn('action', function($row) { ... })
    ->rawColumns(['action'])
    ->make(true);
```

**Features:**
- Server-side pagination
- Search and sort
- Custom columns
- AJAX integration

---

### Data Export/Import

#### maatwebsite/excel (^3.1)

**Purpose:** Excel file operations

**Capabilities:**
- Export switch data to Excel
- Import configuration data
- Multiple sheet support
- CSV compatibility

---

### Visualization

#### consoletvs/charts (^6.6)

**Purpose:** Chart generation

**Potential Uses:**
- Switch state history
- Usage statistics
- Uptime monitoring
- Energy consumption trends

---

### Activity Logging

#### spatie/laravel-activitylog (^3.17)

**Purpose:** Audit trail and activity logging

**Implementation:**
```php
use Spatie\Activitylog\Traits\LogsActivity;

class SwitchModel extends Model {
    use LogsActivity;
    
    protected static $logAttributes = [
        'switch_name', 'switch_state'
    ];
    protected static $logOnlyDirty = true;
}
```

**Logged Activities:**
- Switch create/update/delete
- User create/update/delete
- State changes
- Settings modifications

---

### Utilities

#### vpominchuk/laravel-mysql-use-index-scope (^1.0)

**Purpose:** MySQL index hints for query optimization

---

### HTTP & Networking

#### guzzlehttp/guzzle (^6.3.1|^7.0.1)

**Purpose:** HTTP client for external API calls (if needed)

---

#### fideloper/proxy (^4.4)

**Purpose:** Trusted proxy handling for load balancers

---

#### fruitcake/laravel-cors (^2.0)

**Purpose:** CORS (Cross-Origin Resource Sharing) middleware

---

## Frontend Technologies

### JavaScript Libraries

#### jQuery

**Purpose:** DOM manipulation and AJAX

**Usage:**
- DataTables integration
- Form submissions
- Dynamic UI updates
- Switch control AJAX calls

---

#### DataTables

**Purpose:** Enhanced HTML tables

**Features Used:**
- Server-side processing
- Search functionality
- Pagination
- Sorting
- Custom columns
- Action buttons

**Configuration Example:**
```javascript
$('#switchList').DataTable({
    processing: true,
    serverSide: true,
    ajax: '/switch_list',
    columns: [
        {data: 'DT_RowIndex'},
        {data: 'switch_name'},
        {data: 'switch_panel_name'},
        {data: 'switch_state'},
        {data: 'switch_status'},
        {data: 'switch_on_time'},
        {data: 'switch_off_time'},
        {data: 'action'}
    ]
});
```

---

### CSS Framework

#### Bootstrap (Implied)

**Version:** Likely 5.x (based on Laravel 8 defaults)

**Components Used:**
- Grid system
- Forms
- Modals
- Buttons
- Tables
- Cards
- Alerts

---

### Icons

#### RemixIcon

**Purpose:** Icon library

**Icons Used:**
- `ri-lightbulb-flash-fill` - ON state
- `ri-lightbulb-line` - OFF state
- `ri-heart-pulse-fill` - Online status
- `ri-heart-fill` - Offline status
- `ri-eye-fill` - View
- `ri-edit-circle-fill` - Edit
- `ri-delete-bin-2-fill` - Delete
- `ri-send-plane-fill` - Send
- `ri-toggles2` - Switch list icon

---

## Database

### MySQL

**Version:** 5.7+ or 8.0+

**Database:** `las_db`

**Tables:**
1. `las_switch_tb` - Switch definitions
2. `user_tb` - User accounts
3. `web_page_settings` - Interface settings
4. `activity_log` - Audit trail
5. `sessions` - Session data
6. `las_panel_tb` - Panel information

**Storage Engine:** InnoDB (default)

**Features Used:**
- Transactions
- Foreign keys (potential)
- Indexes
- BLOB storage (logo images)

---

## Build Tools

### Laravel Mix

**File:** `webpack.mix.js`

**Purpose:** Asset compilation

**Capabilities:**
- JavaScript bundling
- CSS compilation
- Asset versioning
- Hot module replacement (dev)

**Commands:**
```bash
npm run dev        # Development build
npm run production # Production build
npm run watch      # Watch for changes
```

---

### Node.js & npm

**Purpose:** Frontend dependency management

**package.json dependencies likely include:**
- Laravel Mix
- Bootstrap
- jQuery
- DataTables
- Axios (Laravel default)

---

## Storage

### Local File System

**Laravel Storage Disk:** `local`

**Base Path:** `storage/app/`

**Directories:**
- `switch_state/` - Hardware state files
- `switch_timer/` - Timer configuration files
- `public/` - Public uploads
- `files/` - Logo uploads (temporary)

**File Operations:**
```php
Storage::disk('local')->put($path, $contents);
Storage::disk('local')->get($path);
Storage::disk('local')->exists($path);
```

---

## Session Management

### Database Sessions

**Driver:** `database`

**Table:** `sessions`

**Configuration:**
```ini
SESSION_DRIVER=database
SESSION_LIFETIME=120  # minutes
```

**Advantages:**
- Scalable across multiple servers
- Persistent across deployments
- Easy to query active sessions

---

## Development Tools

### Composer

**Version:** 2.x recommended

**Purpose:** PHP dependency management

**Key Commands:**
```bash
composer install      # Install dependencies
composer update       # Update dependencies
composer dump-autoload # Regenerate autoloader
```

---

### PHP

**Required Extensions:**
- OpenSSL
- PDO
- PDO MySQL
- Mbstring
- Tokenizer
- XML
- Ctype
- JSON
- BCMath
- Fileinfo
- GD (for image processing)

---

### Artisan CLI

**Laravel's command-line interface**

**Common Commands:**
```bash
php artisan serve              # Development server
php artisan migrate            # Run migrations
php artisan migrate:rollback   # Rollback migrations
php artisan cache:clear        # Clear cache
php artisan config:clear       # Clear config cache
php artisan view:clear         # Clear view cache
php artisan key:generate       # Generate app key
```

---

## Version Control

### Git

**Purpose:** Source code version control

**.gitignore includes:**
- `/vendor` - Composer dependencies
- `/node_modules` - npm dependencies
- `.env` - Environment configuration
- `/storage` (partial) - Generated files

---

## Web Server

### Supported Servers

#### Apache 2.4+

**Requirements:**
- mod_rewrite enabled
- .htaccess support

**Configuration:** `public/.htaccess`

---

#### Nginx 1.15+

**Requirements:**
- URL rewrite support
- PHP-FPM

**Configuration:** Server block with `try_files`

---

## Security

### Hashing

**Algorithm:** bcrypt (Laravel default)

**Usage:**
```php
Hash::make($password);        # Hash password
Hash::check($plain, $hashed); # Verify password
```

---

### CSRF Protection

**Laravel's built-in CSRF protection**

**Implementation:**
```blade
@csrf  <!-- In forms -->
```

---

### XSS Protection

**Blade automatic escaping:**
```blade
{{ $variable }}  <!-- Escaped -->
{!! $variable !!}  <!-- Raw (use carefully) -->
```

---

## Performance

### Caching

**Available Drivers:**
- File (default)
- Database
- Redis (configured but not required)

---

### Optimization

**Production Optimizations:**
```bash
composer install --optimize-autoloader --no-dev
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

---

## Monitoring & Logging

### Logging

**Driver:** Stack (default)

**Log Files:** `storage/logs/laravel.log`

**Channels:**
- Single
- Daily
- Slack (configurable)
- Syslog

---

### Activity Log

**Spatie Activity Log Package**

**Storage:** `activity_log` table

**Queryable via:**
```php
Activity::all();
Activity::causedBy($user)->get();
```

---

## Next Steps

- [Architecture](architecture.md) - Application structure
- [Data Flow](data-flow.md) - Request/response flows
- [Configuration](configuration.md) - Environment setup
