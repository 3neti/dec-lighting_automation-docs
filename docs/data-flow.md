# 🔄 Data Flow

This document details the request/response flows, data processing patterns, and system interactions within the Lighting Automation System.

---

## Request Lifecycle

```mermaid
flowchart TB
    START[HTTP Request] --> ENTRY[public/index.php]
    ENTRY --> KERNEL[HTTP Kernel]
    KERNEL --> MW1{Middleware Stack}
    MW1 -->|CSRF Check| MW2{Auth Check}
    MW2 -->|Authenticated| ROUTE[Route Resolution]
    MW2 -->|Not Authenticated| LOGIN[Redirect to Login]
    ROUTE --> CONTROLLER[Controller Method]
    CONTROLLER --> VALIDATE{Validation}
    VALIDATE -->|Invalid| ERROR[Return Errors]
    VALIDATE -->|Valid| MODEL[Model Operation]
    MODEL --> DB[(Database)]
    MODEL --> FILES[File Storage]
    MODEL --> LOG[Activity Log]
    DB --> RESPONSE[JSON/View Response]
    FILES --> RESPONSE
    LOG --> RESPONSE
    RESPONSE --> CLIENT[Client Browser]
    CLIENT --> UI[Update UI via JavaScript]
```

---

## Authentication Flow

### Login Process

```mermaid
flowchart LR
    USER[User Enters Credentials] --> SUBMIT[Form Submit]
    SUBMIT --> VALIDATE[Validate Input]
    VALIDATE --> FIND[Find User by Username]
    FIND -->|Found| CHECK{Hash Check Password}
    FIND -->|Not Found| FAIL1[Error: User Not Found]
    CHECK -->|Match| SESSION[Create Session]
    CHECK -->|No Match| FAIL2[Error: Incorrect Password]
    SESSION --> STORE[Store loginID in Session]
    STORE --> REDIRECT[Redirect to /switch]
    FAIL1 --> BACK1[Return to Login]
    FAIL2 --> BACK2[Return to Login]
```

**Implementation:**
```php
// File: app/Http/Controllers/UserAuthController.php
public function loginUser(Request $request) {
    // 1. Validate
    $request->validate([
        'user_name' => 'required',
        'InputPassword' => 'required|min:6|max:20'
    ]);
    
    // 2. Find user
    $user = User::where('user_name', $request->user_name)->first();
    
    // 3. Check password
    if ($user && Hash::check($request->InputPassword, $user->user_password)) {
        // 4. Create session
        $request->session()->put('loginID', $user->user_id);
        return redirect('switch');
    }
    
    return back()->with('fail', 'Incorrect credentials');
}
```

---

## Switch Control Flow

### Turn Switch ON

```mermaid
flowchart TB
    CLICK[User Clicks ON Button] --> AJAX[AJAX POST to /ONSwitch]
    AJAX --> MW[Middleware: Check Session]
    MW -->|Valid| CTRL[LASSwitchController::ONSwitch]
    MW -->|Invalid| SESSION_ERR[HTTP 440 Session Expired]
    CTRL --> FIND[Find Switch by ID]
    FIND --> UPDATE_DB[Update switch_state = 1]
    UPDATE_DB --> CREATE_FILE[Create File: {module_id}_{relay_no}]
    CREATE_FILE --> WRITE[Write '1' to File]
    WRITE --> LOG[Log Activity]
    LOG --> RESP[Return JSON: switch_name]
    RESP --> JS[JavaScript Updates UI]
    JS --> ICON[Change Icon to Lightbulb ON]
    
    subgraph "Hardware Module"
        POLL[Poll File Every 30s]
        READ[Read File Content]
        RELAY[Activate Relay]
        HB[Update Heart Beat]
    end
    
    CREATE_FILE -.File Created.-> POLL
    POLL --> READ
    READ --> RELAY
    RELAY --> HB
    HB --> UPDATE_DB
```

**Code Flow:**
```php
// 1. Controller receives request
public function ONSwitch(Request $request) {
    // 2. Update database
    $switch = SwitchModel::find($request->switchID);
    $switch->switch_state = 1;
    $switch->update();  // Activity log triggered here
    
    // 3. Create hardware file
    $data = SwitchModel::find($request->switchID, [
        'switch_name', 'switch_module_id', 'switch_relay_no'
    ]);
    
    Storage::disk('local')->put(
        '/switch_state/' . $data['switch_module_id'] . '_' . $data['switch_relay_no'],
        '1'
    );
    
    // 4. Return response
    return response()->json($data['switch_name']);
}
```

---

## Timer Scheduling Flow

### Send Timer Configuration

```mermaid
flowchart TB
    ADMIN[Admin Sets Times<br/>ON: 14:30<br/>OFF: 22:00] --> SAVE[Save to Database]
    SAVE --> CLICK[Click Send Button]
    CLICK --> AJAX[AJAX POST to /SENDSwitch]
    AJAX --> CTRL[LASSwitchController::SENDSwitch]
    CTRL --> GET[Get Switch Times]
    GET --> FORMAT{Format Times}
    FORMAT -->|Has ON Time| TIME_ON[ON: 14:30:00]
    FORMAT -->|No ON Time| DEFAULT_ON[ON: --:--:--]
    FORMAT -->|Has OFF Time| TIME_OFF[OFF: 22:00:00]
    FORMAT -->|No OFF Time| DEFAULT_OFF[OFF: --:--:--]
    TIME_ON --> CONCAT[Concatenate: 14:30:00,22:00:00]
    TIME_OFF --> CONCAT
    DEFAULT_ON --> CONCAT
    DEFAULT_OFF --> CONCAT
    CONCAT --> CREATE[Create Timer File]
    CREATE --> RESP[Return JSON]
    
    subgraph "Hardware Module"
        POLL[Poll Timer File]
        PARSE[Parse Times]
        SCHEDULE[Schedule Tasks]
        EXECUTE[Execute at Set Times]
    end
    
    CREATE -.-> POLL
    POLL --> PARSE
    PARSE --> SCHEDULE
    SCHEDULE --> EXECUTE
```

**File Format:**
```
Filename: storage/app/switch_timer/{module_id}_{relay_no}
Content: HH:MM:SS,HH:MM:SS
Example: 14:30:00,22:00:00
```

---

## DataTables Flow

### Server-Side Processing

```mermaid
flowchart LR
    PAGE[Page Load] --> INIT[Initialize DataTable]
    INIT --> AJAX1[AJAX Request to /switch_list]
    AJAX1 --> CTRL[LASSwitchController::getSwitch]
    CTRL --> QUERY[Build Eloquent Query]
    QUERY --> DT[DataTables::of($data)]
    DT --> COL[Add Custom Columns]
    COL --> ACTION[Add Action Buttons]
    COL --> STATE[Add State Icons]
    COL --> STATUS[Add Heart Beat Status]
    ACTION --> JSON[Return JSON]
    STATE --> JSON
    STATUS --> JSON
    JSON --> RENDER[DataTables Renders]
    RENDER --> DISPLAY[Display Table]
    
    SEARCH[User Searches] --> AJAX2[AJAX with search param]
    SORT[User Sorts] --> AJAX3[AJAX with order param]
    PAGE_NAV[User Paginates] --> AJAX4[AJAX with start/length param]
    
    AJAX2 --> CTRL
    AJAX3 --> CTRL
    AJAX4 --> CTRL
```

**Implementation:**
```php
public function getSwitch(Request $request) {
    if ($request->ajax()) {
        $data = SwitchModel::select([
            'switch_id', 'switch_name', 'switch_panel_name',
            'switch_state', 'heart_beat', 'switch_on_time', 'switch_off_time'
        ]);
        
        return DataTables::of($data)
            ->addIndexColumn()
            ->addColumn('action', function($row) {
                return '<a href="#" data-id="'.$row->switch_id.'">Edit</a>';
            })
            ->addColumn('switch_state', function($row) {
                if($row->switch_state == 1) {
                    return '<a class="btn_icon_table_switch_on" id="OFFSwitch">ON</a>';
                } else {
                    return '<a class="btn_icon_table_switch_off" id="ONSwitch">OFF</a>';
                }
            })
            ->rawColumns(['action', 'switch_state'])
            ->make(true);
    }
}
```

---

## User Management Flow

### Create User

```mermaid
flowchart TB
    FORM[Admin Fills User Form] --> SUBMIT[Submit Form]
    SUBMIT --> AJAX[AJAX POST to /create_user_post]
    AJAX --> VALIDATE{Validate Input}
    VALIDATE -->|Invalid| ERROR[Return Validation Errors]
    VALIDATE -->|Valid| CHECK{Check Unique}
    CHECK -->|Duplicate| DUP_ERROR[Error: User Exists]
    CHECK -->|Unique| HASH[Hash Password]
    HASH --> CREATE[Create UserAccountModel]
    CREATE --> SAVE[Save to Database]
    SAVE --> LOG[Log Activity]
    LOG --> SUCCESS[Return Success JSON]
    SUCCESS --> REFRESH[Refresh DataTable]
    ERROR --> SHOW_ERROR[Display Errors]
    DUP_ERROR --> SHOW_ERROR
```

**Password Handling:**
```php
// Always hash on creation
$UserList->user_password = Hash::make($request->user_password);

// Conditional hash on update
if($request->user_password != '') {
    $UserList->user_password = Hash::make($request->user_password);
}
// If empty, don't update password field
```

---

## Web Settings Flow

### Logo Upload

```mermaid
flowchart TB
    ADMIN[Admin Uploads Logo] --> FORM[Submit Settings Form]
    FORM --> CHECK{Has Image File?}
    CHECK -->|Yes| VALIDATE[Validate Image]
    CHECK -->|No| SKIP[Skip Image Processing]
    VALIDATE -->|Valid| UPLOAD[Store File Temporarily]
    VALIDATE -->|Invalid| ERROR[Return Error]
    UPLOAD --> READ[Read File Contents]
    READ --> BASE64[Convert to Base64]
    BASE64 --> BLOB[Store as BLOB in DB]
    BLOB --> UPDATE[Update Settings]
    SKIP --> UPDATE
    UPDATE --> RESP[Return Success]
    ERROR --> SHOW[Show Error Message]
```

**Implementation:**
```php
if ($request->hasFile('image_logo')) {
    // Get file
    $path = $request->file('image_logo')->getRealPath();
    
    // Read and encode
    $logo = file_get_contents($path);
    $image_blob = base64_encode($logo);
    
    // Store in database
    $WebPageSettings->image_logo = $image_blob;
    $WebPageSettings->update();
}
```

---

## Batch Operations Flow

### Toggle All Switches

```mermaid
flowchart TB
    ADMIN[Admin Clicks Toggle All] --> COLLECT[Collect All Switch IDs]
    COLLECT --> AJAX[AJAX POST to /toggle_all_state]
    AJAX --> PARSE[Parse IDs: 1,2,3,4,5]
    PARSE --> EXPLODE[explode(',', $switch_ids)]
    EXPLODE --> LOOP[Loop Through IDs]
    LOOP --> UPDATE[Update switch_state]
    UPDATE --> FILE[Create State File]
    FILE --> NEXT{More IDs?}
    NEXT -->|Yes| LOOP
    NEXT -->|No| RESP[Return 'ON' or 'OFF']
    RESP --> REFRESH[Refresh DataTable]
    REFRESH --> UI[Update All Icons]
```

---

## Heart Beat Monitoring Flow

```mermaid
flowchart LR
    HW[Hardware Module] -->|Every 30s| UPDATE[Update heart_beat]
    UPDATE --> DB[(Database)]
    
    UI[UI Loads] --> FETCH[Fetch Switch List]
    FETCH --> DB
    DB --> CALC[Calculate Time Diff]
    CALC --> CHECK{Last Update < 2 min?}
    CHECK -->|Yes| ONLINE[Show Online Icon]
    CHECK -->|No| OFFLINE[Show Offline Icon]
    OFFLINE --> RED[Red Heart Icon]
    ONLINE --> GREEN[Green Pulse Icon]
```

**Status Logic:**
```php
$heart_beat = $row->heart_beat;
$heart_beat_timestamp = strtotime($heart_beat);
$current_time = strtotime(date('H:i:s'));
$timeout = 60 * 2;  // 2 minutes

if (($heart_beat_timestamp + $timeout) >= $current_time) {
    return '<i class="ri-heart-pulse-fill online"></i>';
} else {
    return '<i class="ri-heart-fill offline"></i>';
}
```

---

## Activity Log Flow

```mermaid
flowchart TB
    ACTION[User Action] --> MODEL[Model Update]
    MODEL --> OBSERVER[Spatie Observer Triggered]
    OBSERVER --> CHECK{LogsActivity Trait?}
    CHECK -->|Yes| COMPARE[Compare Dirty Attributes]
    CHECK -->|No| SKIP[Skip Logging]
    COMPARE --> LOG[Create Activity Log Entry]
    LOG --> STORE[Store in activity_log Table]
    STORE --> CAUSER[Record Causer ID]
    CAUSER --> SUBJECT[Record Subject]
    SUBJECT --> CHANGES[Record Changes JSON]
```

**Logged Data:**
```json
{
  "log_name": "Switch Details",
  "causer_id": 1,
  "causer_type": "App\\Models\\User",
  "subject_id": 5,
  "subject_type": "App\\Models\\SwitchModel",
  "properties": {
    "attributes": {"switch_state": 1},
    "old": {"switch_state": 2}
  }
}
```

---

## Error Handling Flow

```mermaid
flowchart TB
    ERROR[Error Occurs] --> TYPE{Error Type}
    TYPE -->|Validation| VAL_ERROR[422 Unprocessable]
    TYPE -->|Auth| AUTH_ERROR[401 Unauthorized]
    TYPE -->|Session Expired| SESSION_ERROR[440 Session Expired]
    TYPE -->|Not Found| NOT_FOUND[404 Not Found]
    TYPE -->|Server| SERVER_ERROR[500 Internal Error]
    
    VAL_ERROR --> JSON1[Return Validation JSON]
    AUTH_ERROR --> REDIRECT[Redirect to Login]
    SESSION_ERROR --> AJAX_ERROR[AJAX Error Handler]
    NOT_FOUND --> PAGE_404[404 Page]
    SERVER_ERROR --> LOG_ERROR[Log to laravel.log]
    
    JSON1 --> DISPLAY[Display Field Errors]
    AJAX_ERROR --> RELOAD[Reload Page]
    LOG_ERROR --> PAGE_500[500 Page]
```

---

## Next Steps

- [Architecture](architecture.md) - Application structure
- [Technology Stack](technology-stack.md) - Frameworks and packages
- [Models](models.md) - Eloquent model details
