# 📦 Eloquent Models

Complete Eloquent model documentation for the Lighting Automation System.

---

## Model Overview

| Model | Table | Purpose | Activity Logging |
|-------|-------|---------|------------------|
| SwitchModel | las_switch_tb | Lighting switch management | ✅ Yes |
| UserAccountModel | user_tb | User account management | ✅ Yes |
| WebPageSettingsModel | web_page_settings | UI customization | ❌ No |
| User | user_tb | Default Laravel user model | ❌ No |

---

## 1. SwitchModel

**File:** `app/Models/SwitchModel.php`  
**Table:** `las_switch_tb`  
**Primary Key:** `switch_id`

### Purpose

Represents lighting switches with hardware control integration, scheduling, and heartbeat monitoring.

### Class Definition

```php path=/Users/rli/Documents/DEC/lighting_automation-main 2/app/Models/SwitchModel.php start=1
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Spatie\Activitylog\Traits\LogsActivity;

class SwitchModel extends Model
{
    use HasFactory, LogsActivity;

    protected $table = 'las_switch_tb';
    protected $primaryKey = 'switch_id';

    protected static $logOnlyDirty = true;
    protected static $logName = 'Switch Details';

    protected $fillable = [
        'switch_name',
        'switch_state',
        'heart_beat',
        'switch_on_time',
        'switch_off_time',
        'switch_send_cmd',
        'switch_module_id',
        'switch_relay_no',
        'switch_panel_name',
        'created_by_user_idx',
        'modified_by_user_idx',
    ];
}
```

### Fillable Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| switch_name | string | Unique switch identifier |
| switch_state | int | 1=ON, 2=OFF |
| heart_beat | datetime | Last hardware status update |
| switch_on_time | time | Scheduled ON time (HH:MM:SS) |
| switch_off_time | time | Scheduled OFF time (HH:MM:SS) |
| switch_send_cmd | string | Command buffer |
| switch_module_id | int | Hardware module ID |
| switch_relay_no | int | Relay number on module |
| switch_panel_name | string | Panel grouping |
| created_by_user_idx | int | Creator user ID |
| modified_by_user_idx | int | Last modifier user ID |

### Activity Logging

**Configuration:**
- `$logOnlyDirty = true` - Only logs changed attributes
- `$logName = 'Switch Details'` - Log category name

**Logged Events:**
- Created
- Updated
- Deleted

**Example Activity Log Entry:**
```json
{
    "log_name": "Switch Details",
    "description": "updated",
    "subject_id": 5,
    "subject_type": "App\\Models\\SwitchModel",
    "causer_id": 1,
    "properties": {
        "attributes": {
            "switch_state": 1,
            "modified_by_user_idx": 1
        },
        "old": {
            "switch_state": 2,
            "modified_by_user_idx": 1
        }
    }
}
```

### Usage Examples

#### Create Switch

```php path=null start=null
use App\Models\SwitchModel;
use Illuminate\Support\Facades\Session;

$switch = SwitchModel::create([
    'switch_name' => 'Main Lobby Lights',
    'switch_state' => 2,  // OFF
    'switch_on_time' => '06:00:00',
    'switch_off_time' => '22:00:00',
    'switch_module_id' => 1,
    'switch_relay_no' => 3,
    'switch_panel_name' => 'Lobby Panel',
    'created_by_user_idx' => Session::get('loginID'),
    'modified_by_user_idx' => Session::get('loginID'),
]);
```

#### Update Switch State

```php path=null start=null
$switch = SwitchModel::find($id);
$switch->switch_state = 1;  // Turn ON
$switch->heart_beat = now();
$switch->modified_by_user_idx = Session::get('loginID');
$switch->save();

// Activity log automatically records the change
```

#### Check Online Status

```php path=null start=null
use Carbon\Carbon;

$switch = SwitchModel::find($id);

$status = 'No Data';
if ($switch->heart_beat) {
    $lastBeat = Carbon::parse($switch->heart_beat);
    $minutesAgo = $lastBeat->diffInMinutes(now());
    
    if ($minutesAgo < 2) {
        $status = 'Online';
    } else {
        $status = 'Offline';
    }
}
```

#### Query Offline Switches

```php path=null start=null
$offlineSwitches = SwitchModel::whereNotNull('heart_beat')
    ->where('heart_beat', '<', now()->subMinutes(2))
    ->get();
```

### File System Integration

**Switch State Files:**
- Path: `storage/app/switch_state/{module_id}_{relay_no}`
- Content: "1" (ON) or "2" (OFF)

**Switch Timer Files:**
- Path: `storage/app/switch_timer/{module_id}_{relay_no}`
- Content: "HH:MM:SS,HH:MM:SS" (ON time, OFF time)

**Controller Integration:**
```php path=null start=null
// Write switch state
$filename = $switch->switch_module_id . '_' . $switch->switch_relay_no;
Storage::put('switch_state/' . $filename, $switch->switch_state);

// Write switch timer
$timeString = $switch->switch_on_time . ',' . $switch->switch_off_time;
Storage::put('switch_timer/' . $filename, $timeString);
```

---

## 2. UserAccountModel

**File:** `app/Models/UserAccountModel.php`  
**Table:** `user_tb`  
**Primary Key:** `user_id`

### Purpose

Represents user accounts with role-based access and activity tracking.

### Class Definition

```php path=/Users/rli/Documents/DEC/lighting_automation-main 2/app/Models/UserAccountModel.php start=1
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Spatie\Activitylog\Traits\LogsActivity;

class UserAccountModel extends Model
{
    use HasFactory, LogsActivity;

    protected $table = 'user_tb';
    protected $primaryKey = 'user_id';

    protected static $logOnlyDirty = true;
    protected static $logName = 'User Details';

    protected $fillable = [
        'user_name',
        'user_real_name',
        'user_password',
        'user_type',
        'created_by_user_idx',
        'modified_by_user_idx',
    ];
}
```

### Fillable Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| user_name | string | Login username (unique) |
| user_real_name | string | Display name (unique) |
| user_password | string | Bcrypt hashed password |
| user_type | string | 'Admin' or 'User' |
| created_by_user_idx | int | Creator user ID |
| modified_by_user_idx | int | Last modifier user ID |

### Activity Logging

**Configuration:**
- `$logOnlyDirty = true` - Only logs changed attributes
- `$logName = 'User Details'` - Log category name

**Logged Events:**
- Created
- Updated
- Deleted

**Note:** Password changes are logged but the actual password value is hashed and not visible in logs.

### Usage Examples

#### Create User

```php path=null start=null
use App\Models\UserAccountModel;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\Session;

$user = UserAccountModel::create([
    'user_name' => 'jdoe',
    'user_real_name' => 'John Doe',
    'user_password' => Hash::make('password123'),
    'user_type' => 'User',
    'created_by_user_idx' => Session::get('loginID'),
    'modified_by_user_idx' => Session::get('loginID'),
]);
```

#### Update User (Conditional Password Hash)

```php path=null start=null
$user = UserAccountModel::find($id);

// Always update these
$user->user_name = $request->user_name;
$user->user_real_name = $request->user_real_name;
$user->user_type = $request->user_type;

// Only hash and update password if provided
if ($request->user_password != '') {
    $user->user_password = Hash::make($request->user_password);
}

$user->modified_by_user_idx = Session::get('loginID');
$user->save();
```

#### Authentication Check

```php path=null start=null
use Illuminate\Support\Facades\Hash;

$user = UserAccountModel::where('user_name', $request->InputUsername)->first();

if ($user && Hash::check($request->InputPassword, $user->user_password)) {
    Session::put('loginID', $user->user_id);
    return redirect()->intended('/');
}
```

#### Query by Role

```php path=null start=null
$admins = UserAccountModel::where('user_type', 'Admin')->get();
$regularUsers = UserAccountModel::where('user_type', 'User')->get();
```

---

## 3. WebPageSettingsModel

**File:** `app/Models/WebPageSettingsModel.php`  
**Table:** `web_page_settings`  
**Primary Key:** None (single-row table)

### Purpose

Stores UI customization settings (logo, title, dimensions).

### Class Definition

```php path=/Users/rli/Documents/DEC/lighting_automation-main 2/app/Models/WebPageSettingsModel.php start=1
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class WebPageSettingsModel extends Model
{
    use HasFactory;

    protected $table = 'web_page_settings';
    public $incrementing = false;

    protected $fillable = [
        'default_web_settings',
        'navigation_header_title',
        'image_logo',
        'header_navigation_width',
        'login_page_logo_width',
        'created_by_user_idx',
        'modified_by_user_idx',
    ];
}
```

### Fillable Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| default_web_settings | int | 1=default, 0=custom |
| navigation_header_title | string | Page title |
| image_logo | binary | Logo image (LONGBLOB) |
| header_navigation_width | float | Logo width in nav (px) |
| login_page_logo_width | float | Logo width on login (px) |
| created_by_user_idx | int | Creator user ID |
| modified_by_user_idx | int | Last modifier user ID |

### Important Notes

- **Single-row table** - Only one settings record exists
- **No auto-increment** - `public $incrementing = false`
- **No activity logging** - Settings changes are not logged
- Logo stored as LONGBLOB (base64 encoded)

### Usage Examples

#### Retrieve Settings

```php path=null start=null
$settings = WebPageSettingsModel::first();

if (!$settings) {
    // Use default values
    $title = 'Lighting Automation System';
    $logoWidth = 70;
} else {
    $title = $settings->navigation_header_title;
    $logoWidth = $settings->header_navigation_width;
}
```

#### Update Logo

```php path=null start=null
use Illuminate\Support\Facades\Session;

$settings = WebPageSettingsModel::first();

if (!$settings) {
    // Create if doesn't exist
    $settings = new WebPageSettingsModel();
    $settings->created_by_user_idx = Session::get('loginID');
}

// Update logo from uploaded file
if ($request->hasFile('logo')) {
    $settings->image_logo = file_get_contents($request->file('logo')->getRealPath());
}

$settings->navigation_header_title = $request->title;
$settings->header_navigation_width = $request->nav_width;
$settings->login_page_logo_width = $request->login_width;
$settings->modified_by_user_idx = Session::get('loginID');
$settings->save();
```

#### Display Logo in Blade

```php path=null start=null
@php
    $settings = App\Models\WebPageSettingsModel::first();
@endphp

@if($settings && $settings->image_logo)
    <img src="data:image/png;base64,{{ base64_encode($settings->image_logo) }}" 
         width="{{ $settings->header_navigation_width }}">
@else
    <img src="{{ asset('images/default-logo.png') }}" width="70">
@endif
```

---

## 4. User Model (Default Laravel)

**File:** `app/Models/User.php`  
**Table:** `user_tb`  
**Primary Key:** `user_id`

### Purpose

Default Laravel User model (not actively used for authentication in this system).

### Class Definition

```php path=/Users/rli/Documents/DEC/lighting_automation-main 2/app/Models/User.php start=1
<?php

namespace App\Models;

use Illuminate\Contracts\Auth\MustVerifyEmail;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable
{
    use HasApiTokens, HasFactory, Notifiable;

    protected $table = 'user_tb';
    protected $primaryKey = 'user_id';

    protected $fillable = [
        'user_name',
        'user_real_name',
        'user_password',
        'user_type',
        'created_by_user_idx',
        'modified_by_user_idx',
    ];

    protected $hidden = [
        'user_password',
        'remember_token',
    ];

    protected $casts = [
        'email_verified_at' => 'datetime',
    ];
}
```

### Important Notes

- **Not actively used** - System uses custom session-based authentication via `UserAccountModel`
- Extends `Authenticatable` for Laravel Auth compatibility
- Includes traits: `HasApiTokens`, `HasFactory`, `Notifiable`
- Password hidden from JSON serialization
- Same table as `UserAccountModel` (`user_tb`)

---

## Model Comparison

### UserAccountModel vs User

| Feature | UserAccountModel | User |
|---------|------------------|------|
| **Base Class** | Model | Authenticatable |
| **Authentication** | ✅ Used (session) | ❌ Not used |
| **Activity Logging** | ✅ Yes | ❌ No |
| **Purpose** | Actual user management | Laravel default/compatibility |
| **Password Field** | user_password | user_password |
| **Hidden Fields** | None | user_password, remember_token |
| **API Tokens** | ❌ No | ✅ HasApiTokens trait |

**Recommendation:** Use `UserAccountModel` for all user operations. The `User` model exists for Laravel compatibility but is not actively utilized.

---

## Activity Logging Details

### Spatie Laravel Activity Log

**Package:** `spatie/laravel-activitylog`

**Configuration in Models:**
```php path=null start=null
use Spatie\Activitylog\Traits\LogsActivity;

class SwitchModel extends Model
{
    use LogsActivity;

    protected static $logOnlyDirty = true;  // Only log changes
    protected static $logName = 'Switch Details';  // Category name
}
```

### Setting Causer

Activity log tracks WHO performed the action:

```php path=null start=null
use Spatie\Activitylog\Models\Activity;

// In controller after model save
$activity = Activity::latest()->first();
if ($activity) {
    $activity->causer_id = Session::get('loginID');
    $activity->save();
}
```

### Query Activity Logs

```php path=null start=null
use Spatie\Activitylog\Models\Activity;

// Get all switch changes
$switchLogs = Activity::where('log_name', 'Switch Details')
    ->where('subject_type', 'App\Models\SwitchModel')
    ->with('causer')
    ->orderBy('created_at', 'desc')
    ->get();

// Get user's actions
$userActions = Activity::where('causer_id', $userId)
    ->orderBy('created_at', 'desc')
    ->get();
```

### Activity Log Properties

```json
{
    "attributes": {
        "switch_state": 1,
        "heart_beat": "2024-11-07 15:30:00",
        "modified_by_user_idx": 1
    },
    "old": {
        "switch_state": 2,
        "heart_beat": "2024-11-07 15:25:00",
        "modified_by_user_idx": 1
    }
}
```

---

## Common Query Patterns

### DataTables Integration

```php path=null start=null
use Yajra\DataTables\DataTables;

public function getData()
{
    $data = SwitchModel::select('*');
    
    return DataTables::of($data)
        ->addColumn('switch_state', function($row) {
            return $row->switch_state == 1 ? 'ON' : 'OFF';
        })
        ->addColumn('switch_status', function($row) {
            if (!$row->heart_beat) return 'No Data';
            
            $lastBeat = Carbon::parse($row->heart_beat);
            $minutesAgo = $lastBeat->diffInMinutes(now());
            
            return $minutesAgo < 2 ? 'Online' : 'Offline';
        })
        ->addColumn('action', function($row) {
            return '<button onclick="editSwitch('.$row->switch_id.')">Edit</button>';
        })
        ->rawColumns(['action'])
        ->make(true);
}
```

### Batch Operations

```php path=null start=null
// Turn off all switches
SwitchModel::query()->update([
    'switch_state' => 2,
    'modified_by_user_idx' => Session::get('loginID')
]);

// Delete inactive users
UserAccountModel::where('user_type', 'User')
    ->whereNull('last_login')
    ->delete();
```

---

## Model Relationships

### Potential Improvements

The current system does NOT define Eloquent relationships, but they could be added:

```php path=null start=null
// In UserAccountModel
public function createdSwitches()
{
    return $this->hasMany(SwitchModel::class, 'created_by_user_idx', 'user_id');
}

public function modifiedSwitches()
{
    return $this->hasMany(SwitchModel::class, 'modified_by_user_idx', 'user_id');
}

// In SwitchModel
public function creator()
{
    return $this->belongsTo(UserAccountModel::class, 'created_by_user_idx', 'user_id');
}

public function modifier()
{
    return $this->belongsTo(UserAccountModel::class, 'modified_by_user_idx', 'user_id');
}
```

**Usage:**
```php path=null start=null
$switch = SwitchModel::with('creator', 'modifier')->find($id);
echo $switch->creator->user_real_name;  // "John Doe"
```

---

## Best Practices

### Password Handling

```php path=null start=null
// ✅ Correct - Hash on create
UserAccountModel::create([
    'user_password' => Hash::make($request->password)
]);

// ✅ Correct - Conditional hash on update
if ($request->password != '') {
    $user->user_password = Hash::make($request->password);
}

// ❌ Wrong - Never store plain text
$user->user_password = $request->password;
```

### Switch State Values

```php path=null start=null
// ✅ Correct
$switch->switch_state = 1;  // ON
$switch->switch_state = 2;  // OFF

// ❌ Wrong
$switch->switch_state = 0;  // Invalid!
$switch->switch_state = true;  // Type mismatch
```

### Activity Log Causer

```php path=null start=null
// ✅ Correct - Set causer after save
$switch->save();
$activity = Activity::latest()->first();
$activity->causer_id = Session::get('loginID');
$activity->save();

// ❌ Wrong - No causer set
$switch->save();  // Activity log won't know who did it
```

---

## Next Steps

- [Database Schema](database-schema.md) - Database structure
- [Controllers](architecture.md#controllers) - Controller documentation
