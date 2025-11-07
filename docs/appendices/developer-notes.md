# 🔧 Developer Notes

Technical implementation details, coding conventions, and development guidance for the Lighting Automation System.

---

## 🎯 Development Philosophy

### Code Style
The codebase follows Laravel 8 conventions with some custom patterns:

- **Controllers**: Fat controllers with business logic (not service-oriented)
- **Models**: Thin models focused on data access and relationships
- **Views**: Blade templates with embedded JavaScript (not SPA)
- **Authentication**: Custom session-based (not Laravel Auth facade)
- **File Operations**: Direct filesystem access (not queued)

### Critical Design Decisions

**Why File-Based Communication?**  
Hardware modules poll filesystem for switch commands rather than HTTP/MQTT for:
- Simplicity (no network protocol implementation)
- Reliability (no connection management)
- Hardware constraints (limited processing power)

**Why 1/2 Instead of 0/1 for Switch States?**  
Likely to distinguish "OFF" (2) from "uninitialized" (0 or NULL). This prevents ambiguity when hardware reads empty/corrupt files.

**Why Custom Authentication?**  
System predates Laravel 8 Breeze/Jetstream. Custom auth provides:
- Session key: `loginID` (not `user_id`)
- Manual middleware: `authCheck`, `AlreadyLoggedIn`
- Direct password hashing via `Hash::make()` / `Hash::check()`

---

## 🏗️ Architecture Patterns

### MVC Structure

```
Request Flow:
routes/web.php → Controller → Model → Database
                     ↓
                   View (Blade)
                     ↓
                  Response
```

**Example: Switch Update Flow**
```php
// Route
Route::post('/update_switch_post', [LASSwitchController::class, 'update'])
    ->middleware('authCheck');

// Controller
public function update(Request $request) {
    $validated = $request->validate([...]);
    $switch = SwitchModel::find($id);
    $switch->update($validated);
    Storage::put("switch_state/{$moduleId}_{$relayNo}", $state);
    return response()->json(['success' => 'Switch updated']);
}

// Model
class SwitchModel extends Model {
    use LogsActivity;
    protected $fillable = ['switch_name', 'switch_state', ...];
}

// File System
storage/app/switch_state/1_3 → contains "1" or "2"
```

### Data Flow Patterns

**Read Pattern (Display Switch List)**
```
User → Route → Controller → Model::all() → DataTables → JSON → AJAX → Render Table
```

**Write Pattern (Update Switch)**
```
User → Form Submit → CSRF Validation → Controller Validation → Model Update → File Write → Activity Log → JSON Response → UI Update
```

**Hardware Polling Pattern**
```
Hardware Module → Poll every 30s → Read Files → Update switch_state/switch_timer → Write heartbeat → Repeat
```

---

## 🔐 Security Considerations

### Authentication & Authorization

**Session Security**
```php
// Login sets session key
Session::put('loginID', $user->user_id);

// Middleware checks existence
if (!Session::has('loginID')) {
    return redirect('/')->with('fail', 'Please login first');
}

// Logout clears session
Session::forget('loginID');
Session::flush();
```

**Password Hashing**
```php
// Registration/Update
$user->password = Hash::make($request->password);

// Login verification
if (Hash::check($request->password, $user->password)) {
    // Success
}
```

**CSRF Protection**
```html
<!-- All POST forms require CSRF token -->
<form method="POST" action="/update_switch_post">
    @csrf
    <!-- form fields -->
</form>
```

### Input Validation

**Controller-Level Validation**
```php
$validated = $request->validate([
    'switch_name' => 'required|string|max:255',
    'module_id' => 'required|integer',
    'relay_no' => 'required|integer',
    'switch_state' => 'required|in:1,2',
    'switch_panel_name' => 'nullable|string|max:255',
]);
```

**Database-Level Protection**
- Foreign key constraints prevent orphaned records
- Unique constraints prevent duplicates
- NOT NULL constraints enforce required fields
- ENUM types restrict values (user_type)

### XSS Prevention

**Blade Automatic Escaping**
```php
// Safe (escaped)
{{ $switch->switch_name }}

// Unsafe (raw HTML - avoid unless necessary)
{!! $html_content !!}
```

---

## 📁 File System Operations

### Switch State Files

**Write Operation**
```php
// Controller writes state file
Storage::disk('local')->put(
    "switch_state/{$moduleId}_{$relayNo}",
    $switchState  // "1" or "2"
);

// Check if file exists
if (Storage::exists("switch_state/{$moduleId}_{$relayNo}")) {
    $state = Storage::get("switch_state/{$moduleId}_{$relayNo}");
}
```

**File Permissions**
```bash
# Storage directory must be writable by web server
chmod -R 775 storage/
chown -R www-data:www-data storage/

# Specific directories
chmod 775 storage/app/switch_state/
chmod 775 storage/app/switch_timer/
```

### Timer Files

**Format: "HH:MM:SS,HH:MM:SS"**
```php
// Write timer (ON time, OFF time)
Storage::put(
    "switch_timer/{$moduleId}_{$relayNo}",
    "{$onTime},{$offTime}"  // "08:00:00,18:00:00"
);

// Parse timer
$content = Storage::get("switch_timer/{$moduleId}_{$relayNo}");
list($onTime, $offTime) = explode(',', $content);
```

**Important:** No validation of time format in code! Hardware must handle invalid formats gracefully.

---

## 🗄️ Database Operations

### Query Patterns

**DataTables Server-Side Processing**
```php
// Controller method for AJAX endpoint
public function getSwitchList(Request $request) {
    if ($request->ajax()) {
        $data = SwitchModel::select('*');
        return DataTables::of($data)
            ->addIndexColumn()
            ->addColumn('action', function($row) {
                // Edit/Delete buttons
            })
            ->rawColumns(['action'])
            ->make(true);
    }
}
```

**Eloquent Relationships**
```php
// Not heavily used in this system, but available
class SwitchModel extends Model {
    public function creator() {
        return $this->belongsTo(UserAccountModel::class, 'created_by', 'user_id');
    }
}

// Usage
$switch = SwitchModel::with('creator')->find($id);
echo $switch->creator->name;
```

### Activity Logging

**Automatic Logging with Spatie**
```php
// Model setup
use Spatie\Activitylog\Traits\LogsActivity;
use Spatie\Activitylog\LogOptions;

class SwitchModel extends Model {
    use LogsActivity;
    
    public function getActivitylogOptions(): LogOptions {
        return LogOptions::defaults()
            ->logOnly(['switch_name', 'switch_state', 'module_id', 'relay_no'])
            ->logOnlyDirty()  // Only log changed fields
            ->dontSubmitEmptyLogs();
    }
}
```

**Manual Causer Assignment**
```php
// After update operation
$activity = Activity::all()->last();
if ($activity) {
    $activity->causer_id = Session::get('loginID');
    $activity->save();
}
```

**Query Activity Log**
```php
// Get all activities for a model
$activities = Activity::forSubject($switch)->get();

// Get activities by causer
$userActivities = Activity::where('causer_id', $userId)->get();

// Activity properties
$activity->description;  // "created", "updated", "deleted"
$activity->properties;   // JSON: {"attributes": {...}, "old": {...}}
```

---

## 🎨 Frontend Patterns

### Blade Components

**Layout Structure**
```blade
<!-- resources/views/layouts/app.blade.php -->
<!DOCTYPE html>
<html>
<head>
    <title>@yield('title')</title>
    <link rel="stylesheet" href="...">
    @stack('styles')
</head>
<body>
    @include('partials.navbar')
    
    <div class="container">
        @yield('content')
    </div>
    
    <script src="..."></script>
    @stack('scripts')
</body>
</html>

<!-- resources/views/switches/list.blade.php -->
@extends('layouts.app')

@section('title', 'Switch Management')

@section('content')
    <!-- Page content -->
@endsection

@push('scripts')
    <script>
        // Page-specific JavaScript
    </script>
@endpush
```

### AJAX Patterns

**DataTables Initialization**
```javascript
$('#switch-table').DataTable({
    processing: true,
    serverSide: true,
    ajax: "{{ route('getSwitchList') }}",
    columns: [
        {data: 'DT_RowIndex', name: 'DT_RowIndex'},
        {data: 'switch_name', name: 'switch_name'},
        {data: 'module_id', name: 'module_id'},
        {data: 'relay_no', name: 'relay_no'},
        {data: 'switch_state', name: 'switch_state'},
        {data: 'action', name: 'action', orderable: false, searchable: false}
    ]
});
```

**Form Submission via AJAX**
```javascript
$('#update-form').on('submit', function(e) {
    e.preventDefault();
    
    $.ajax({
        url: "{{ route('update_switch_post') }}",
        type: "POST",
        data: $(this).serialize(),
        success: function(response) {
            alert(response.success);
            $('#switch-table').DataTable().ajax.reload();
        },
        error: function(xhr) {
            alert(xhr.responseJSON.message);
        }
    });
});
```

### Dynamic UI Updates

**Logo Upload and Display**
```javascript
// Preview logo before upload
$('#logo-input').on('change', function(e) {
    const file = e.target.files[0];
    const reader = new FileReader();
    
    reader.onload = function(event) {
        $('#logo-preview').attr('src', event.target.result);
    };
    
    reader.readAsDataURL(file);
});

// Display from database (base64)
<img src="data:image/png;base64,{{ $settings->nav_logo }}" />
```

---

## 🧪 Testing Considerations

### Manual Testing Checklist

**Switch Operations**
- [ ] Create switch (unique module_id + relay_no)
- [ ] Update switch name
- [ ] Toggle switch state (1 ↔ 2)
- [ ] Set timer (valid HH:MM:SS format)
- [ ] Delete switch (cascades to activity log?)
- [ ] Check file creation in storage/app/switch_state/
- [ ] Check file creation in storage/app/switch_timer/
- [ ] Verify heartbeat updates (wait 2+ minutes for offline status)

**User Management**
- [ ] Create user (Admin and User types)
- [ ] Login with correct credentials
- [ ] Login with incorrect credentials (should fail)
- [ ] Update password (should hash with bcrypt)
- [ ] Delete user
- [ ] Check session persistence (120 minutes)
- [ ] Verify logout clears session

**Web Settings**
- [ ] Upload logo (PNG/JPG/GIF)
- [ ] Change navigation title
- [ ] Adjust logo widths
- [ ] Reset to default settings
- [ ] Verify logo displays correctly in navbar

**Activity Logging**
- [ ] Create action logs correctly
- [ ] Update action logs only changed fields
- [ ] Delete action logs correctly
- [ ] Causer ID matches logged-in user
- [ ] Properties JSON contains old/new values

### Common Bugs and Edge Cases

**File Permission Issues**
```bash
# Symptom: "Permission denied" errors when updating switches
# Solution:
sudo chown -R www-data:www-data storage/
sudo chmod -R 775 storage/
```

**Session Timeout**
```php
// Symptom: User logged out unexpectedly
// Check: config/session.php
'lifetime' => env('SESSION_LIFETIME', 120),  // Minutes

// Increase in .env
SESSION_LIFETIME=480  // 8 hours
```

**Switch State Confusion**
```php
// Wrong: Using 0/1
if ($switch->switch_state == 0) { ... }

// Correct: Using 1/2
if ($switch->switch_state == 2) {  // OFF
    // ...
}
```

**Heartbeat Not Updating**
```sql
-- Check if hardware is writing heartbeat
SELECT switch_name, heart_beat, 
       TIMESTAMPDIFF(SECOND, heart_beat, NOW()) as seconds_ago
FROM las_switch_tb;

-- If seconds_ago > 120, switch shows as offline
```

---

## 🔄 Code Maintenance

### Adding New Features

**Example: Add Switch Description Field**

1. **Migration**
```php
// database/migrations/2024_xx_xx_add_description_to_switches.php
Schema::table('las_switch_tb', function (Blueprint $table) {
    $table->text('description')->nullable()->after('switch_name');
});
```

2. **Model**
```php
// app/Models/SwitchModel.php
protected $fillable = [
    'switch_name',
    'description',  // Add here
    'module_id',
    // ...
];

// Update activity log
public function getActivitylogOptions(): LogOptions {
    return LogOptions::defaults()
        ->logOnly(['switch_name', 'description', 'module_id', ...])
        // ...
}
```

3. **Controller Validation**
```php
// app/Http/Controllers/LASSwitchController.php
$validated = $request->validate([
    'switch_name' => 'required|string|max:255',
    'description' => 'nullable|string|max:1000',  // Add validation
    // ...
]);
```

4. **View**
```blade
<!-- resources/views/switches/form.blade.php -->
<div class="form-group">
    <label>Description</label>
    <textarea name="description" class="form-control">{{ $switch->description ?? '' }}</textarea>
</div>
```

5. **DataTables**
```javascript
// Add column to DataTables configuration
columns: [
    // ...
    {data: 'description', name: 'description'},
    // ...
]
```

### Deprecation Notes

**Laravel 8 → 11 Migration Considerations**
- `Route::resource()` syntax unchanged
- Middleware registration moved to `bootstrap/app.php` (Laravel 11+)
- Factory syntax changed (use `$this->factory()` in seeders)
- Date casting changed (use `protected $casts` instead of `$dates`)

**Current Deprecated Patterns**
```php
// Deprecated: Model $dates property
protected $dates = ['created_at', 'updated_at'];

// Modern: Use $casts
protected $casts = [
    'created_at' => 'datetime',
    'updated_at' => 'datetime',
];
```

---

## 📝 Code Conventions

### Naming Conventions

**Database**
- Tables: `snake_case` with `_tb` suffix (e.g., `las_switch_tb`)
- Columns: `snake_case` (e.g., `switch_name`, `module_id`)
- Indexes: descriptive with `_idx` suffix (e.g., `created_by_user_idx`)

**PHP**
- Classes: `PascalCase` with suffix (e.g., `SwitchModel`, `LASSwitchController`)
- Methods: `camelCase` (e.g., `getSwitchList`, `updateSwitch`)
- Variables: `camelCase` (e.g., `$switchState`, `$moduleId`)

**JavaScript**
- Variables: `camelCase` (e.g., `switchTable`, `logoPreview`)
- Functions: `camelCase` (e.g., `updateSwitch`, `loadSettings`)
- Constants: `UPPER_SNAKE_CASE` (e.g., `API_URL`, `MAX_FILE_SIZE`)

**Files**
- Views: `kebab-case.blade.php` (e.g., `switch-list.blade.php`)
- Controllers: `PascalCase.php` (e.g., `LASSwitchController.php`)
- Models: `PascalCase.php` (e.g., `SwitchModel.php`)

### Comment Standards

**Minimal Commenting Philosophy**
The codebase has sparse comments. Code should be self-documenting via:
- Descriptive variable names
- Small, focused functions
- Meaningful method names

**When to Comment**
```php
// Comment: Non-obvious business logic
// Switch state uses 1=ON, 2=OFF (not 0/1) for hardware compatibility
if ($switch->switch_state == 2) {
    // ...
}

// Comment: Workarounds or bugs
// Causer ID must be set manually (Spatie limitation with custom auth)
$activity->causer_id = Session::get('loginID');

// Don't Comment: Obvious code
// Bad: "Get switch by ID"
$switch = SwitchModel::find($id);
```

---

## 🚀 Deployment Notes

### Environment Configuration

**Production .env Changes**
```bash
APP_ENV=production
APP_DEBUG=false  # CRITICAL: Never true in production!
APP_URL=https://yourdomain.com

DB_HOST=production_db_host
DB_DATABASE=production_db_name
DB_USERNAME=production_db_user
DB_PASSWORD=strong_password_here

SESSION_DRIVER=database  # More reliable than file in production
SESSION_LIFETIME=120

MAIL_FROM_ADDRESS=noreply@yourdomain.com
```

### Optimization Commands

**Before Deployment**
```bash
# Clear all caches
php artisan cache:clear
php artisan config:clear
php artisan route:clear
php artisan view:clear

# Optimize for production
php artisan config:cache
php artisan route:cache
php artisan view:cache

# Install production dependencies only
composer install --no-dev --optimize-autoloader
```

### File Permissions (Production)

```bash
# Set ownership to web server user
chown -R www-data:www-data /var/www/html/lighting-automation

# Set directory permissions
find /var/www/html/lighting-automation -type d -exec chmod 755 {} \;

# Set file permissions
find /var/www/html/lighting-automation -type f -exec chmod 644 {} \;

# Storage and cache must be writable
chmod -R 775 storage bootstrap/cache
```

### Backup Strategy

**Critical Data**
- Database: `las_db` (daily backups)
- Switch state files: `storage/app/switch_state/` (not critical, regenerated by hardware)
- Switch timer files: `storage/app/switch_timer/` (CRITICAL for schedules)
- Logo images: In database `web_page_settings.nav_logo` (backup DB covers this)

**Backup Script Example**
```bash
#!/bin/bash
# Daily backup script

# Database backup
mysqldump -u root -p las_db > /backups/las_db_$(date +%Y%m%d).sql

# Timer files backup (important for schedules)
tar -czf /backups/switch_timers_$(date +%Y%m%d).tar.gz \
    /var/www/html/lighting-automation/storage/app/switch_timer/

# Rotate old backups (keep 30 days)
find /backups -name "*.sql" -mtime +30 -delete
find /backups -name "*.tar.gz" -mtime +30 -delete
```

---

## 🐛 Debugging Tips

### Logging

**Laravel Log**
```bash
# Tail log in real-time
tail -f storage/logs/laravel.log

# Common log locations
storage/logs/laravel-YYYY-MM-DD.log
```

**Custom Logging in Code**
```php
use Illuminate\Support\Facades\Log;

// Debug information
Log::debug('Switch update attempt', ['switch_id' => $id, 'state' => $state]);

// Error logging
Log::error('File write failed', ['path' => $filePath, 'error' => $e->getMessage()]);

// Info logging
Log::info('User logged in', ['user_id' => $userId]);
```

### Database Query Debugging

**Enable Query Log**
```php
// In controller method
DB::enableQueryLog();

// Your database operations
$switches = SwitchModel::where('switch_state', 1)->get();

// Dump queries
dd(DB::getQueryLog());
```

**Raw SQL Inspection**
```php
// See the SQL without executing
$query = SwitchModel::where('switch_state', 1)->toSql();
dd($query);  // "select * from `las_switch_tb` where `switch_state` = ?"
```

### Common Error Messages

**"CSRF token mismatch"**
- Cause: Form submitted without `@csrf` token
- Solution: Add `@csrf` directive inside form

**"Call to undefined method"**
- Cause: Method doesn't exist on model/controller
- Solution: Check spelling, use correct class

**"Class 'App\Models\X' not found"**
- Cause: Wrong namespace or class doesn't exist
- Solution: Check `use` statements and file location

**"SQLSTATE[42S02]: Base table or view not found"**
- Cause: Table doesn't exist in database
- Solution: Run `php artisan migrate`

**"No application encryption key has been specified"**
- Cause: Missing `APP_KEY` in `.env`
- Solution: Run `php artisan key:generate`

---

## 📚 Reference Resources

### Internal Documentation
- [Architecture](../architecture.md) - System design overview
- [Database Schema](../database-schema.md) - Table structures
- [Models](../models.md) - Eloquent model details
- [Configuration](../configuration.md) - Setup and config

### External Documentation
- [Laravel 8 Docs](https://laravel.com/docs/8.x)
- [Spatie Activity Log](https://spatie.be/docs/laravel-activitylog/v4)
- [Yajra DataTables](https://yajrabox.com/docs/laravel-datatables)
- [Bootstrap Documentation](https://getbootstrap.com/docs/)

### Tools
- **Tinker**: `php artisan tinker` - Interactive REPL
- **Telescope**: Optional debugging assistant (not installed)
- **Debugbar**: Optional request/query inspector (not installed)

---

## ✅ Pre-Commit Checklist

Before committing code changes:

- [ ] Code follows naming conventions
- [ ] All routes have CSRF protection (POST/PUT/DELETE)
- [ ] Input validation added for new form fields
- [ ] Activity logging configured for new/updated models
- [ ] File permissions considered for new file operations
- [ ] Switch state uses 1/2 (not 0/1)
- [ ] Session key uses `loginID` (not `user_id`)
- [ ] User type checks use "Admin"/"User" (case-sensitive)
- [ ] No sensitive data in commits (passwords, keys)
- [ ] `.env` file not committed
- [ ] Composer/NPM lock files updated if dependencies changed
- [ ] Manual testing completed for affected features

---

## 🎓 Onboarding New Developers

### Day 1: Environment Setup
1. Clone repository
2. Copy `.env.example` to `.env`
3. Configure database credentials
4. Run `composer install`
5. Run `php artisan key:generate`
6. Run `php artisan migrate`
7. Create admin user via Tinker
8. Test login and switch operations

### Week 1: Codebase Familiarization
- Read [Architecture](../architecture.md) document
- Study `routes/web.php` to understand request flow
- Review one controller in detail: `LASSwitchController.php`
- Understand file-based hardware communication
- Learn custom authentication pattern
- Practice with Tinker: query switches, users

### Month 1: First Contributions
- Fix a bug from Known Issues list
- Add a simple feature (e.g., switch description field)
- Write documentation for the feature
- Review pull requests from other developers

---

**Last Updated:** 2024-11-07  
**Document Version:** 1.0  
**Maintainer:** DEC Corporation  
**Contributors:** Development Team
