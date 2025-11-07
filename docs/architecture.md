# 🏗️ Application Structure

## Laravel Directory Structure

```
lighting_automation/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── LASSwitchController.php       # Switch operations
│   │   │   ├── LASUserListController.php     # User management
│   │   │   ├── LASUserAccountController.php  # User accounts
│   │   │   ├── LASWebpageController.php      # Web settings
│   │   │   └── UserAuthController.php        # Authentication
│   │   └── Middleware/
│   │       ├── AlreadyLoggedIn.php           # Redirect if logged in
│   │       └── AuthCheck.php                 # Require authentication
│   └── Models/
│       ├── SwitchModel.php                   # Switch entity
│       ├── UserAccountModel.php              # User entity
│       ├── User.php                          # Laravel user model
│       └── WebPageSettingsModel.php          # Settings entity
├── database/migrations/                      # Schema migrations
├── resources/views/
│   ├── auth/login.blade.php                  # Login page
│   ├── las/switch.blade.php                  # Switch interface
│   ├── las/user.blade.php                    # User interface
│   └── layouts/layout.blade.php              # Master layout
├── routes/web.php                            # Route definitions
├── storage/app/
│   ├── switch_state/                         # Hardware state files
│   └── switch_timer/                         # Hardware timer files
└── public/                                   # Web root
```

---

## MVC Architecture

### Controllers

#### LASSwitchController

**Location:** `app/Http/Controllers/LASSwitchController.php` (356 lines)

**Key Methods:**

| Method | Purpose | Route |
|--------|---------|-------|
| `switch()` | Display switch interface | GET /switch |
| `getSwitch()` | DataTables list (Admin) | POST switch_list |
| `getSwitch_user()` | DataTables list (User) | POST switch_list_user |
| `ONSwitch()` | Turn switch ON | POST ONSwitch |
| `OFFSwitch()` | Turn switch OFF | POST OFFSwitch |
| `SENDSwitch()` | Send timer config | POST SENDSwitch |
| `create_switch_post()` | Create switch | POST create_switch_post |
| `update_switch_post()` | Update switch | POST update_switch_post |
| `delete_switch_confirmed()` | Delete switch | POST delete_switch_confirmed |
| `toggle_all_state()` | Batch ON/OFF | POST toggle_all_state |
| `toggle_all_send()` | Batch send timers | POST toggle_all_send |

**Control Flow Example:**
```php
public function ONSwitch(Request $request) {
    // Update database
    $switch = SwitchModel::find($request->switchID);
    $switch->switch_state = 1;
    $switch->update();
    
    // Create hardware file
    $data = SwitchModel::find($request->switchID);
    Storage::disk('local')->put(
        '/switch_state/' . $data['switch_module_id'] . '_' . $data['switch_relay_no'],
        '1'
    );
    
    return response()->json($data['switch_name']);
}
```

#### LASUserListController

**Location:** `app/Http/Controllers/LASUserListController.php` (232 lines)

**Responsibilities:**
- User CRUD operations
- DataTables server-side processing
- Password hashing with Laravel Hash
- User type management (Admin/User)

**Password Handling:**
```php
// Create
$UserList->user_password = Hash::make($request->user_password);

// Update (conditional)
if($request->user_password != '') { 
    $UserList->user_password = Hash::make($request->user_password); 
}
```

#### UserAuthController

**Location:** `app/Http/Controllers/UserAuthController.php` (47 lines)

**Custom Authentication:**
```php
public function loginUser(Request $request) {
    $user = User::where('user_name', '=', $request->user_name)->first();
    
    if ($user && Hash::check($request->InputPassword, $user->user_password)) {
        $request->session()->put('loginID', $user->user_id);
        return redirect('switch');
    }
    
    return back()->with('fail', 'Incorrect credentials');
}
```

---

### Models

#### SwitchModel

```php
class SwitchModel extends Model {
    use LogsActivity;  // Spatie Activity Log
    
    protected $table = 'las_switch_tb';
    protected $primaryKey = 'switch_id';
    
    protected $fillable = [
        'switch_name', 'switch_state', 
        'switch_on_time', 'switch_off_time',
        'switch_module_id', 'switch_relay_no',
        'switch_panel_name'
    ];
    
    protected static $logAttributes = [...];
}
```

#### UserAccountModel

```php
class UserAccountModel extends Model {
    use LogsActivity;
    
    protected $table = 'user_tb';
    protected $primaryKey = 'user_id';
    
    protected $fillable = [
        'user_real_name', 'user_name',
        'user_password', 'user_type'
    ];
}
```

---

### Middleware

#### AuthCheck (isLoggedIn)

```php
public function handle(Request $request, Closure $next) {
    if(!Session()->has('loginID')) {
        return redirect('/')->with('fail', "You Have to Login First");
    }
    return $next($request);
}
```

**Usage:**
```php
Route::get('/switch', [LASSwitchController::class,'switch'])
    ->middleware('isLoggedIn');
```

#### AlreadyLoggedIn

```php
public function handle(Request $request, Closure $next) {
    if(Session()->has('loginID') && (url('/')==$request->url())) {
        return back();
    }
    return $next($request);
}
```

---

### Views (Blade)

#### Master Layout

**File:** `resources/views/layouts/layout.blade.php`

- Responsive sidebar navigation
- Dynamic logo from database
- User session info display
- Includes JavaScript/CSS assets

#### Switch Interface

**File:** `resources/views/las/switch.blade.php`

**Features:**
- DataTables with server-side processing
- Role-based UI (Admin vs User)
- Modal forms (Create/Edit/Delete)
- Switch state icons (lightbulb)
- Heart beat status indicators

**DataTable Columns:**
1. # (row number)
2. Switch Name
3. Panel Name
4. State (ON/OFF button)
5. Status (heartbeat)
6. On Time
7. Off Time
8. Action buttons

---

## Routing Structure

### Authentication
```php
Route::get('/', [UserAuthController::class,'login'])
    ->middleware('alreadyLoggedIn');
Route::post('login-user', [UserAuthController::class,'loginUser']);
Route::get('logout', [UserAuthController::class,'logout']);
```

### Switch Management
```php
Route::get('/switch', [LASSwitchController::class,'switch'])
    ->middleware('isLoggedIn');
Route::post('ONSwitch', [LASSwitchController::class, 'ONSwitch'])
    ->middleware('isLoggedIn');
// ... 8 more switch routes
```

### User Management
```php
Route::get('/user', [LASUserListController::class,'user'])
    ->middleware('isLoggedIn');
Route::post('user_list', [LASUserListController::class, 'getUserList'])
    ->middleware('isLoggedIn');
// ... 4 more user routes
```

---

## Design Patterns

### Repository Pattern (Implicit)
Eloquent models act as repositories:
```php
$switch = SwitchModel::find($id);
$switches = SwitchModel::where('switch_state', 1)->get();
```

### Observer Pattern
Spatie Activity Log uses observers for automatic logging:
```php
use LogsActivity;
protected static $logAttributes = ['switch_name', 'switch_state'];
```

### Strategy Pattern (Storage)
Multiple storage strategies:
- **Database** - Switch metadata
- **File System** - Hardware communication
- **BLOB** - Logo images (base64)

---

## File System Integration

### Hardware Communication

**Switch State Files:**
```
storage/app/switch_state/{module_id}_{relay_no}
Content: "1" (ON) or "2" (OFF)
```

**Timer Files:**
```
storage/app/switch_timer/{module_id}_{relay_no}
Content: "HH:MM:SS,HH:MM:SS" (ON time, OFF time)
Example: "14:30:00,22:00:00"
```

**Creation:**
```php
Storage::disk('local')->put(
    '/switch_state/' . $module_id . '_' . $relay_no,
    $state
);
```

---

## Session Management

**Custom Session-Based Authentication:**
```php
// Login
$request->session()->put('loginID', $user->user_id);

// Check
if(Session::has('loginID')) { ... }

// Logout
Session::pull('loginID');
```

**Session Configuration:**
- Driver: `database`
- Lifetime: `120` minutes
- Table: `sessions`

---

## Next Steps

- [Technology Stack](technology-stack.md) - Framework and packages
- [Data Flow](data-flow.md) - Request/response flows
- [Models](models.md) - Eloquent model details
