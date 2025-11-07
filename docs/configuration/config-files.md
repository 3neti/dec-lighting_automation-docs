# 📄 Hardware Communication Files

The Lighting Automation System uses a **file-based communication pattern** to exchange control commands and schedules with hardware modules. This simple yet effective approach uses text files stored in the Laravel storage directory.

---

## 📋 Overview

**Architecture:** File-based communication  
**Directory:** `storage/app/`  
**Purpose:** Enable communication between Laravel application and hardware modules via shared filesystem

**Communication Flow:**
1. Laravel writes switch state/timer files
2. Hardware modules poll these files periodically
3. Hardware modules update database with heartbeat status
4. Laravel reads database to determine online/offline status

---

## 🗂️ Directory Structure

```
storage/app/
├── switch_state/          # Current switch ON/OFF states
│   ├── 1_1               # Module 1, Relay 1
│   ├── 1_2               # Module 1, Relay 2
│   ├── 1_3               # Module 1, Relay 3
│   ├── 2_1               # Module 2, Relay 1
│   └── ...
└── switch_timer/          # Scheduled ON/OFF times
    ├── 1_1               # Module 1, Relay 1
    ├── 1_2               # Module 1, Relay 2
    ├── 1_3               # Module 1, Relay 3
    ├── 2_1               # Module 2, Relay 1
    └── ...
```

---

## 🔧 Switch State Files

### Purpose

Store the current desired state (ON/OFF) for each switch relay.

### File Naming Convention

```
{module_id}_{relay_no}
```

**Examples:**
- `1_3` = Module 1, Relay 3
- `5_8` = Module 5, Relay 8
- `10_2` = Module 10, Relay 2

### File Content

**Format:** Single integer value

| Value | State | Description |
|-------|-------|-------------|
| `1` | ON | Switch should be turned ON |
| `2` | OFF | Switch should be turned OFF |

**Important:** Values are `1` and `2`, NOT `0` and `1`.

### Example Files

**File:** `storage/app/switch_state/1_3`
```
1
```
Meaning: Module 1, Relay 3 should be **ON**

**File:** `storage/app/switch_state/2_5`
```
2
```
Meaning: Module 2, Relay 5 should be **OFF**

### Laravel Implementation

**Writing Switch State:**
```php
use Illuminate\Support\Facades\Storage;

$switch = SwitchModel::find($switchId);

// Generate filename
$filename = $switch->switch_module_id . '_' . $switch->switch_relay_no;

// Write state to file
Storage::put('switch_state/' . $filename, $switch->switch_state);

// Example: storage/app/switch_state/1_3 contains "1"
```

**Controller Example (LASSwitchController):**
```php
public function UpdateSwitchTurnOnOff(Request $request)
{
    $switch = SwitchModel::find($request->inputSwitchID);
    
    // Update database
    $switch->switch_state = $request->inputSwitchState;  // 1 or 2
    $switch->modified_by_user_idx = Session::get('loginID');
    $switch->save();
    
    // Write to file for hardware
    $filename = $switch->switch_module_id . '_' . $switch->switch_relay_no;
    Storage::put('switch_state/' . $filename, $switch->switch_state);
    
    return response()->json(['success' => 'Switch updated']);
}
```

---

## ⏰ Switch Timer Files

### Purpose

Store scheduled ON and OFF times for each switch relay.

### File Naming Convention

```
{module_id}_{relay_no}
```

Same as switch state files.

### File Content

**Format:** `HH:MM:SS,HH:MM:SS`

```
{ON_time},{OFF_time}
```

**Examples:**
- `06:00:00,22:00:00` = ON at 6 AM, OFF at 10 PM
- `18:30:00,23:45:00` = ON at 6:30 PM, OFF at 11:45 PM
- `00:00:00,23:59:59` = ON at midnight, OFF at 11:59 PM

### Example Files

**File:** `storage/app/switch_timer/1_3`
```
06:00:00,22:00:00
```
Meaning: Module 1, Relay 3 turns ON at 6 AM, OFF at 10 PM

**File:** `storage/app/switch_timer/2_5`
```
18:30:00,23:45:00
```
Meaning: Module 2, Relay 5 turns ON at 6:30 PM, OFF at 11:45 PM

### Laravel Implementation

**Writing Timer Schedule:**
```php
use Illuminate\Support\Facades\Storage;

$switch = SwitchModel::find($switchId);

// Generate filename
$filename = $switch->switch_module_id . '_' . $switch->switch_relay_no;

// Format: ON_time,OFF_time
$timeString = $switch->switch_on_time . ',' . $switch->switch_off_time;

// Write to file
Storage::put('switch_timer/' . $filename, $timeString);

// Example: storage/app/switch_timer/1_3 contains "06:00:00,22:00:00"
```

**Controller Example:**
```php
public function update_switch_timer_post(Request $request)
{
    $switch = SwitchModel::find($request->switch_id);
    
    // Update database
    $switch->switch_on_time = $request->on_time;
    $switch->switch_off_time = $request->off_time;
    $switch->modified_by_user_idx = Session::get('loginID');
    $switch->save();
    
    // Write to file for hardware
    $filename = $switch->switch_module_id . '_' . $switch->switch_relay_no;
    $timeString = $switch->switch_on_time . ',' . $switch->switch_off_time;
    Storage::put('switch_timer/' . $filename, $timeString);
    
    return response()->json(['success' => 'Timer updated']);
}
```

---

## 💓 Heartbeat Monitoring

### How It Works

**Hardware → Database:**
1. Hardware modules read switch state/timer files
2. Hardware modules execute commands (turn ON/OFF)
3. Hardware modules update `las_switch_tb.heart_beat` column with current timestamp
4. This happens approximately every **30 seconds**

**Laravel → Status:**
1. Laravel reads `heart_beat` timestamp from database
2. If `heart_beat` is NULL → "No Data"
3. If `heart_beat` < 2 minutes old → "Online"
4. If `heart_beat` ≥ 2 minutes old → "Offline"

### Database Column

**Table:** `las_switch_tb`  
**Column:** `heart_beat` (DATETIME)

**Example:**
```sql
UPDATE las_switch_tb 
SET heart_beat = NOW() 
WHERE switch_module_id = 1 
  AND switch_relay_no = 3;
```

### Status Determination

**Controller Logic:**
```php
use Carbon\Carbon;

$switch = SwitchModel::find($switchId);

if (!$switch->heart_beat) {
    $status = 'No Data';
} else {
    $lastBeat = Carbon::parse($switch->heart_beat);
    $minutesAgo = $lastBeat->diffInMinutes(now());
    
    if ($minutesAgo < 2) {
        $status = 'Online';
    } else {
        $status = 'Offline';
    }
}
```

**DataTables Implementation:**
```php
return DataTables::of($data)
    ->addColumn('switch_status', function($row) {
        if (!$row->heart_beat) {
            return '<span class="badge bg-secondary">No Data</span>';
        }
        
        $lastBeat = \Carbon\Carbon::parse($row->heart_beat);
        $minutesAgo = $lastBeat->diffInMinutes(now());
        
        if ($minutesAgo < 2) {
            return '<span class="badge bg-success">Online</span>';
        } else {
            return '<span class="badge bg-danger">Offline</span>';
        }
    })
    ->rawColumns(['switch_status'])
    ->make(true);
```

---

## 🛠️ Setup & Permissions

### Create Directories

```bash
# Create hardware communication directories
mkdir -p storage/app/switch_state
mkdir -p storage/app/switch_timer

# Verify
ls -la storage/app/
```

### Set Permissions

**For Web Server (Apache/Nginx):**
```bash
# Web server user: www-data (Ubuntu/Debian) or apache (CentOS)
chmod -R 775 storage/app/switch_state
chmod -R 775 storage/app/switch_timer
chown -R www-data:www-data storage/app/switch_state
chown -R www-data:www-data storage/app/switch_timer
```

**For Development (Local):**
```bash
chmod -R 777 storage/app/switch_state
chmod -R 777 storage/app/switch_timer
```

### Verify Setup

```bash
# Test write access
echo "1" > storage/app/switch_state/test_file
cat storage/app/switch_state/test_file
rm storage/app/switch_state/test_file

# Check permissions
ls -la storage/app/switch_state/
```

---

## 🔄 Communication Flow Diagram

```mermaid
sequenceDiagram
    participant User
    participant Laravel
    participant Filesystem
    participant Hardware
    participant Database

    User->>Laravel: Turn switch ON (web UI)
    Laravel->>Database: Update switch_state = 1
    Laravel->>Filesystem: Write "1" to switch_state/1_3
    
    Hardware->>Filesystem: Poll switch_state/1_3
    Hardware->>Hardware: Read "1" → Execute ON command
    Hardware->>Database: UPDATE heart_beat = NOW()
    
    Laravel->>Database: Query heart_beat
    Laravel->>User: Display "Online" status
```

---

## 📊 File Management Queries

### List All Switch State Files

```bash
ls -1 storage/app/switch_state/
```

### List All Timer Files

```bash
ls -1 storage/app/switch_timer/
```

### View File Contents

```bash
# View switch state
cat storage/app/switch_state/1_3

# View timer schedule
cat storage/app/switch_timer/1_3
```

### Count Files

```bash
# Count switch state files
ls storage/app/switch_state/ | wc -l

# Count timer files
ls storage/app/switch_timer/ | wc -l
```

### Find Orphaned Files

**Database Query:**
```sql
-- Find switches in DB
SELECT CONCAT(switch_module_id, '_', switch_relay_no) AS filename
FROM las_switch_tb;

-- Compare with filesystem
```

**Shell Script:**
```bash
# Find files not in database
for file in storage/app/switch_state/*; do
    filename=$(basename "$file")
    result=$(mysql -D las_db -sse "SELECT COUNT(*) FROM las_switch_tb WHERE CONCAT(switch_module_id, '_', switch_relay_no) = '$filename'")
    if [ "$result" -eq 0 ]; then
        echo "Orphaned file: $filename"
    fi
done
```

---

## 🛠️ Troubleshooting

### Issue: Files Not Being Created

**Symptoms:**
- Switch commands not working
- Hardware not responding

**Diagnosis:**
```bash
# Check directory exists
ls -la storage/app/ | grep switch_state

# Check permissions
ls -la storage/app/switch_state/

# Check PHP user
ps aux | grep php

# Test write access
sudo -u www-data touch storage/app/switch_state/test
```

**Solution:**
```bash
# Create directories
mkdir -p storage/app/{switch_state,switch_timer}

# Fix permissions
chmod -R 775 storage/app/{switch_state,switch_timer}
chown -R www-data:www-data storage/app/{switch_state,switch_timer}
```

### Issue: Permission Denied

**Error:** `file_put_contents(storage/app/switch_state/1_3): failed to open stream: Permission denied`

**Solution:**
```bash
# Check ownership
ls -l storage/app/switch_state/

# Fix ownership
chown -R www-data:www-data storage/app/

# Fix permissions
chmod -R 775 storage/app/
```

### Issue: Wrong File Content

**Symptoms:**
- Switch shows ON but hardware is OFF
- File contains incorrect value

**Diagnosis:**
```bash
# Check file content
cat storage/app/switch_state/1_3

# Check database
mysql -D las_db -e "SELECT switch_state FROM las_switch_tb WHERE switch_module_id=1 AND switch_relay_no=3"
```

**Solution:**
```php
// Verify write operation in controller
$filename = $switch->switch_module_id . '_' . $switch->switch_relay_no;
Storage::put('switch_state/' . $filename, $switch->switch_state);

// Verify content
Log::info("Wrote {$switch->switch_state} to switch_state/{$filename}");
```

### Issue: Hardware Not Reading Files

**Symptoms:**
- Files exist with correct content
- Hardware not responding
- heartbeat not updating

**Diagnosis:**
```bash
# Check if hardware module is running
# Check hardware module logs
# Verify filesystem is accessible to hardware
```

**Solution:**
- Verify hardware module is running
- Check network/filesystem connectivity
- Verify file paths match hardware configuration
- Check hardware module polling interval

---

## 🔐 Security Considerations

### File Access

**Restrict Access:**
```bash
# Only web server should write
chown -R www-data:www-data storage/app/switch_state
chmod -R 770 storage/app/switch_state

# Hardware needs read access
# Add hardware user to www-data group
usermod -aG www-data hardware_user
```

### File Validation

**Validate Before Writing:**
```php
// Validate switch state
if (!in_array($switch->switch_state, [1, 2])) {
    throw new \Exception('Invalid switch state');
}

// Validate module/relay numbers
if ($switch->switch_module_id < 1 || $switch->switch_relay_no < 1) {
    throw new \Exception('Invalid module or relay number');
}

// Write file
Storage::put('switch_state/' . $filename, $switch->switch_state);
```

### Prevent Path Traversal

**Sanitize Filenames:**
```php
// BAD - Vulnerable to path traversal
$filename = $request->filename;
Storage::put('switch_state/' . $filename, $state);

// GOOD - Use database values only
$filename = $switch->switch_module_id . '_' . $switch->switch_relay_no;
Storage::put('switch_state/' . $filename, $state);
```

---

## 📖 Best Practices

### 1. Always Update Database First

```php
// ✅ CORRECT
$switch->switch_state = 1;
$switch->save();
Storage::put('switch_state/' . $filename, $switch->switch_state);

// ❌ WRONG - File and DB might be inconsistent
Storage::put('switch_state/' . $filename, 1);
$switch->switch_state = 1;
$switch->save();
```

### 2. Use Atomic Writes

```php
// Write to temporary file first
$tempFile = 'switch_state/' . $filename . '.tmp';
Storage::put($tempFile, $switch->switch_state);

// Rename (atomic operation)
rename(
    storage_path('app/' . $tempFile),
    storage_path('app/switch_state/' . $filename)
);
```

### 3. Log File Operations

```php
use Illuminate\Support\Facades\Log;

$filename = $switch->switch_module_id . '_' . $switch->switch_relay_no;
Storage::put('switch_state/' . $filename, $switch->switch_state);

Log::info("Switch file updated", [
    'switch_id' => $switch->switch_id,
    'filename' => $filename,
    'state' => $switch->switch_state,
    'user_id' => Session::get('loginID')
]);
```

### 4. Regular Cleanup

```bash
# Remove orphaned files (no matching database record)
# Run via cron daily
0 2 * * * /path/to/cleanup_orphaned_files.sh
```

---

## 🔗 Related Documentation

- **[Environment Setup](environment.md)** - Filesystem configuration
- **[Configuration Overview](../configuration.md)** - Application configuration
- **[Switch Management](../modules/switch-management.md)** - Switch control operations
- **[Architecture](../architecture.md)** - System design patterns

---

**Last Updated:** 2024-11-07  
**Document Version:** 1.0  
**Maintainer:** DEC Corporation
