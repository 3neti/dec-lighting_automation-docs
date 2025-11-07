# ⚠️ Known Issues

This document tracks known issues, limitations, and quirks in the Lighting Automation System. These are documented behaviors that may require workarounds or are scheduled for future resolution.

---

## 📌 Overview

**Purpose:** This page documents:

- Known bugs that have not been fixed
- System limitations by design
- Platform-specific issues
- Workarounds for common problems
- Issues scheduled for future releases

**Status Definitions:**

- 🔴 **Open** - Issue exists, no fix planned yet
- 🟡 **In Progress** - Fix is being developed
- 🟢 **Workaround Available** - Temporary solution exists
- 🔵 **By Design** - Intentional behavior, not a bug
- ⚪ **Deferred** - Fix postponed to future release

---

## 🔌 Hardware Communication Issues

### Issue #1: Switch State Values Limited to 1 and 2

**Status:** 🔵 By Design  
**Severity:** Low  
**Component:** Switch State Management

**Description:**

Switch states are represented by integer values `1` (ON) and `2` (OFF), not the more conventional `0` and `1` or boolean values. This can cause confusion during development and integration.

**Rationale:**
- Hardware modules expect values 1 and 2
- Predates current development team
- Changing would require hardware firmware updates

**Impact:**
- Developer confusion when implementing features
- Must remember to use 1/2 instead of 0/1 or true/false
- Conditional logic less intuitive

**Workaround:**

```php
// Always use constants for clarity
const SWITCH_STATE_ON = 1;
const SWITCH_STATE_OFF = 2;

// Or use helper functions
function isSwitchOn($state) {
    return $state == 1;
}

function isSwitchOff($state) {
    return $state == 2;
}
```

---

### Issue #2: No Automatic Offline Detection

**Status:** 🔴 Open  
**Severity:** Medium  
**Component:** Switch Monitoring / Heartbeat

**Description:**

Switches are marked as "Offline" only when the 2-minute heartbeat threshold is exceeded during query. There is no background process that automatically updates offline status, so switches may appear online until the next page load.

**Expected Behavior:**
- Background job checks heartbeat every minute
- Switches automatically marked offline after 2 minutes
- Admin notifications sent for offline switches

**Actual Behavior:**
- Offline detection only happens during DataTables queries
- No proactive monitoring
- Delayed awareness of hardware failures

**Impact:**
- Delayed notification of switch failures
- False "online" status until page refresh
- Cannot implement real-time alerts

**Workaround:**

Implement scheduled task for offline detection:

```php
// Create command: php artisan make:command DetectOfflineSwitches

// app/Console/Commands/DetectOfflineSwitches.php
namespace App\Console\Commands;

use Illuminate\Console\Command;
use App\Models\SwitchModel;
use Carbon\Carbon;

class DetectOfflineSwitches extends Command
{
    protected $signature = 'switches:detect-offline';
    protected $description = 'Mark switches offline based on heartbeat timeout';

    public function handle()
    {
        $thresholdTime = Carbon::now()->subMinutes(2);
        
        $updated = SwitchModel::where('heart_beat', '<', $thresholdTime)
                              ->where('heart_beat', '!=', null)
                              ->count();
        
        $this->info("Detected {$updated} offline switches");
        
        // Could add notifications here
        return 0;
    }
}
```

```php
// Schedule in app/Console/Kernel.php
protected function schedule(Schedule $schedule)
{
    $schedule->command('switches:detect-offline')->everyMinute();
}
```

---

### Issue #3: Hardware Communication Files Not Cleaned Up

**Status:** 🔴 Open  
**Severity:** Low  
**Component:** File System / Storage

**Description:**

Switch state and timer files in `storage/app/switch_state/` and `storage/app/switch_timer/` accumulate over time. Orphaned files (switches deleted from database) remain on filesystem.

**Example:**
- Switch with module_id=1, relay_no=3 deleted from database
- Files `1_3` remain in both state and timer directories
- No automatic cleanup process

**Impact:**
- Disk space waste (minimal - files are small)
- Confusion when debugging hardware issues
- Directory listing shows deleted switches

**Workaround:**

Manual cleanup script:

```bash
#!/bin/bash
# cleanup_orphaned_switch_files.sh

# Get list of valid switch files from database
php artisan tinker << EOF
\$switches = App\Models\SwitchModel::all();
foreach (\$switches as \$switch) {
    echo \$switch->switch_module_id . '_' . \$switch->switch_relay_no . "\n";
}
EOF > /tmp/valid_switches.txt

# Remove files not in database
cd storage/app/switch_state/
for file in *; do
    if ! grep -q "^$file$" /tmp/valid_switches.txt; then
        echo "Removing orphaned file: $file"
        rm "$file"
    fi
done

cd ../switch_timer/
for file in *; do
    if ! grep -q "^$file$" /tmp/valid_switches.txt; then
        echo "Removing orphaned file: $file"
        rm "$file"
    fi
done
```

---

### Issue #4: No Hardware Module Health Monitoring

**Status:** 🔴 Open  
**Severity:** Medium  
**Component:** Hardware Integration

**Description:**

System lacks visibility into hardware module status beyond switch heartbeats:
- No hardware module registration
- No hardware firmware version tracking
- No hardware error reporting
- No hardware performance metrics

**Impact:**
- Cannot identify failing hardware modules
- Difficult to troubleshoot hardware issues
- No early warning of hardware problems

**Workaround:**

Monitor via external means:
- Check hardware module logs directly
- Use network monitoring for module connectivity
- Manual inspection of heartbeat patterns

---

## 🗄️ Database Issues

### Issue #5: No Automatic Data Archival

**Status:** 🔴 Open  
**Severity:** Low  
**Component:** Database Management

**Description:**

Activity log grows indefinitely without automatic archival or cleanup. All activity records are retained forever, requiring manual intervention.

**Data Growth Rate:**
- ~10-50 activity log entries per day per user
- With 5 active users: ~250 entries/day
- ~91,250 entries/year

**Impact:**
- Database grows without bounds
- Slower queries on activity_log table
- Increased backup sizes and times

**Workaround:**

```php
// Create cleanup command
php artisan make:command CleanOldActivity

// app/Console/Commands/CleanOldActivity.php
public function handle()
{
    $cutoffDate = now()->subMonths(6);
    
    $deleted = \Spatie\Activitylog\Models\Activity::where('created_at', '<', $cutoffDate)
                                                   ->delete();
    
    $this->info("Deleted {$deleted} old activity log records");
}

// Schedule monthly
protected function schedule(Schedule $schedule)
{
    $schedule->command('activity:clean')->monthly();
}
```

---

### Issue #6: Session Table Not Auto-Cleaned

**Status:** 🔵 By Design  
**Severity:** Low  
**Component:** Session Management

**Description:**

When using database session driver, old session records accumulate in the `sessions` table. Laravel's automatic cleanup runs probabilistically (2 out of 100 requests), which may not be frequent enough.

**Impact:**
- Sessions table grows over time
- Slight performance degradation
- Unnecessary disk space usage

**Workaround:**

Force cleanup via cron:

```bash
# Add to crontab
0 2 * * * cd /var/www/lighting_automation && php artisan session:gc
```

---

## 🔐 Security & Authentication Issues

### Issue #7: No Role-Based Middleware

**Status:** 🟢 Workaround Available  
**Severity:** Medium  
**Component:** Authorization / Security

**Description:**

User type (Admin vs User) is checked in Blade views but not enforced by middleware at the route level. A User-type account could potentially access Admin functions by crafting direct HTTP requests.

**Example Vulnerability:**
```blade
{{-- View protection only --}}
@if($data->user_type == 'Admin')
    <a href="/delete-switch">Delete Switch</a>
@endif
```

But route is not protected:
```php
Route::post('/delete-switch', [Controller::class, 'delete']); // No role check!
```

**Impact:**
- Security risk if users discover admin endpoints
- No centralized role enforcement
- Inconsistent access control

**Workaround:**

Create role middleware:

```php
// app/Http/Middleware/CheckAdmin.php
namespace App\Http\Middleware;

use Closure;
use Session;
use App\Models\UserAccountModel;

class CheckAdmin
{
    public function handle($request, Closure $next)
    {
        $userId = Session::get('loginID');
        
        if (!$userId) {
            return redirect('/login');
        }
        
        $user = UserAccountModel::find($userId);
        
        if (!$user || $user->user_type != 'Admin') {
            abort(403, 'Access denied. Admin only.');
        }
        
        return $next($request);
    }
}
```

Register middleware:
```php
// app/Http/Kernel.php
protected $routeMiddleware = [
    'authCheck' => \App\Http\Middleware\AuthCheck::class,
    'adminCheck' => \App\Http\Middleware\CheckAdmin::class,
];
```

Apply to routes:
```php
Route::middleware(['authCheck', 'adminCheck'])->group(function() {
    Route::post('/delete-switch', [Controller::class, 'delete']);
    Route::get('/user-management', [Controller::class, 'users']);
});
```

---

### Issue #8: No Password Complexity Requirements

**Status:** 🔴 Open  
**Severity:** Medium  
**Component:** User Management / Security

**Description:**

Password validation only checks length (min: 6, max: 20). No requirements for:
- Uppercase letters
- Lowercase letters
- Numbers
- Special characters
- Password strength score

**Current Validation:**
```php
'user_password' => 'required|min:6|max:20'
```

**Impact:**
- Weak passwords allowed ("123456", "password")
- Security vulnerability
- Non-compliance with some security standards

**Workaround:**

Add custom validation rule:

```php
// In controller validation
'user_password' => [
    'required',
    'min:8',
    'regex:/[a-z]/',      // lowercase
    'regex:/[A-Z]/',      // uppercase
    'regex:/[0-9]/',      // digit
    'regex:/[@$!%*#?&]/', // special char
],
```

Or create custom rule:
```bash
php artisan make:rule StrongPassword
```

---

### Issue #9: No Account Lockout After Failed Logins

**Status:** 🔴 Open  
**Severity:** Medium  
**Component:** Authentication / Security

**Description:**

No protection against brute force attacks. Users can attempt unlimited login attempts without account lockout or IP blocking.

**Impact:**
- Vulnerable to brute force attacks
- Vulnerable to credential stuffing
- No audit trail of failed logins

**Workaround:**

Implement at infrastructure level:

**Option 1: Fail2ban**
```bash
# Install fail2ban
sudo apt-get install fail2ban

# Create filter: /etc/fail2ban/filter.d/las-auth.conf
[Definition]
failregex = Authentication attempt for username.*failed.*IP: <HOST>
ignoreregex =

# Create jail: /etc/fail2ban/jail.local
[las-auth]
enabled = true
filter = las-auth
logpath = /var/www/lighting_automation/storage/logs/laravel.log
maxretry = 5
bantime = 3600
findtime = 600
```

**Option 2: Laravel Throttle**
```php
// Add throttle middleware to login route
Route::post('/login', [UserAuthController::class, 'loginPost'])
     ->middleware('throttle:5,1'); // 5 attempts per minute
```

---

## 🎨 Web Interface Issues

### Issue #10: No Logo Validation on Upload

**Status:** 🟢 Workaround Available  
**Severity:** Low  
**Component:** Web Page Settings / Logo Upload

**Description:**

Logo upload validates file type and size but not image dimensions or aspect ratio. Very large or incorrectly proportioned images can cause display issues.

**Potential Issues:**
- 5000x100px image accepted (will look bad)
- Portrait orientation accepted (should be landscape)
- Excessive file size (within 10MB but still slow)

**Impact:**
- Poor logo display
- Slow page loading
- Distorted appearance

**Workaround:**

Add dimension validation:

```php
// In LASWebpageController
if ($request->hasFile('image_logo')) {
    $file = $request->file('image_logo');
    
    // Get image dimensions
    list($width, $height) = getimagesize($file->getRealPath());
    
    // Validate dimensions
    if ($width > 500 || $height > 200) {
        return response()->json([
            'error' => 'Image too large. Maximum dimensions: 500x200 pixels'
        ], 400);
    }
    
    // Validate aspect ratio (should be wide)
    $ratio = $width / $height;
    if ($ratio < 2) {
        return response()->json([
            'error' => 'Logo should be horizontal (width > 2x height)'
        ], 400);
    }
    
    // Process upload...
}
```

---

### Issue #11: DataTables State Not Persisted

**Status:** ⚪ Deferred  
**Severity:** Low  
**Component:** UI / DataTables

**Description:**

When navigating away from a DataTable (switch list, user list) and returning, page number, sorting, and search filters reset to defaults.

**Impact:**
- Poor user experience
- Must re-apply filters after navigation
- Frustrating for large datasets

**Workaround:**

Enable state saving in DataTables:

```javascript
$('#switchTable').DataTable({
    stateSave: true,
    stateDuration: 60 * 60,  // 1 hour
    // ... other options
});
```

---

### Issue #12: No Bulk Operations for Switches

**Status:** 🔴 Open  
**Severity:** Medium  
**Component:** Switch Management / UI

**Description:**

No ability to perform bulk operations:
- Bulk ON/OFF
- Bulk timer scheduling
- Bulk delete
- Bulk panel reassignment

**Impact:**
- Time-consuming for many switches
- Prone to manual errors
- Difficult to manage large deployments

**Workaround:**

Use Tinker for bulk operations:

```bash
# Bulk turn off switches
php artisan tinker
>>> SwitchModel::where('switch_panel_name', 'Floor 1')->update(['switch_state' => 2]);

# Bulk set schedule
>>> SwitchModel::where('switch_panel_name', 'Floor 1')
       ->update([
           'switch_on_time' => '06:00:00',
           'switch_off_time' => '22:00:00'
       ]);
```

---

### Issue #13: Mobile Responsiveness Issues

**Status:** 🔴 Open  
**Severity:** Low  
**Component:** UI / Responsive Design

**Description:**

Interface has limited mobile/tablet support:
- DataTables overflow on small screens
- Forms require horizontal scrolling
- Navigation issues on mobile
- Modal dialogs too large

**Impact:**
- Poor mobile experience
- Requires desktop for full functionality
- Difficult to use on tablets

**Workaround:**

Use desktop/laptop for:
- Switch configuration
- User management
- Bulk operations

Mobile acceptable for:
- Quick switch ON/OFF
- Status monitoring
- Dashboard viewing

---

## 🛠️ System Limitations

### Limitation #1: Single Database Server Only

**Status:** 🔵 By Design  
**Component:** Architecture

**Description:**

No built-in support for database replication, clustering, or read replicas. System designed for single database server.

**Implications:**
- Single point of failure
- Limited horizontal scaling
- No automatic failover

**Mitigation:**
- Implement MySQL replication manually
- Regular database backups
- Consider cloud database with HA

---

### Limitation #2: No Real-Time Updates

**Status:** 🔵 By Design  
**Component:** Dashboard / WebSocket

**Description:**

Dashboards and switch lists require manual refresh to see latest data. No WebSocket or Server-Sent Events for real-time push updates.

**Implications:**
- Users must refresh page
- Delayed awareness of changes
- No real-time monitoring capability

**Workaround:**

Implement auto-refresh:

```javascript
// In dashboard view
<script>
// Auto-refresh every 30 seconds
setInterval(function() {
    $('#switchTable').DataTable().ajax.reload(null, false);
}, 30000);
</script>
```

---

### Limitation #3: File-Based Hardware Communication

**Status:** 🔵 By Design  
**Component:** Hardware Integration

**Description:**

Hardware communication uses file system instead of API/WebSocket:
- Laravel writes files
- Hardware polls files
- No bidirectional communication
- No real-time control

**Reason:**
- Hardware module limitations
- Simple, proven design
- No network complexity

**Implications:**
- Polling delay (~1-30 seconds)
- File system dependencies
- Cannot use across network

---

### Limitation #4: Activity Log Only Tracks Database Changes

**Status:** 🔵 By Design  
**Component:** Activity Logging

**Description:**

Spatie Activity Log only tracks Eloquent model changes (create, update, delete). Does not log:
- Login/logout events
- Failed login attempts
- File uploads
- Manual database changes
- Hardware communication

**Impact:**
- Incomplete audit trail
- Cannot track all security events
- Missing important user actions

**Workaround:**

Manually log important events:

```php
// In UserAuthController login method
activity('Authentication')
    ->causedBy($user)
    ->log('User logged in');

// In failed login
activity('Authentication')
    ->withProperties(['ip' => $request->ip(), 'username' => $request->username])
    ->log('Failed login attempt');
```

---

## 📝 Reporting New Issues

When reporting a new issue, please include:

1. **Issue Description:** What is the problem?
2. **Steps to Reproduce:** How to trigger the issue?
3. **Expected Behavior:** What should happen?
4. **Actual Behavior:** What actually happens?
5. **Environment:**
   - Laravel version: `php artisan --version`
   - PHP version: `php -v`
   - MySQL version: `mysql --version`
   - Browser (for UI issues)
6. **Screenshots/Logs:** Visual evidence or error messages
7. **Workaround:** Any temporary solution found?

**Template:**

```markdown
## Issue: [Brief Description]

**Status:** 🔴 Open
**Severity:** [Low/Medium/High]
**Component:** [Component Name]

**Description:**
[Detailed description of the issue]

**Steps to Reproduce:**
1. Step 1
2. Step 2
3. Step 3

**Expected:** [What should happen]
**Actual:** [What actually happens]

**Impact:** [How this affects users]

**Workaround:** [Temporary solution, if any]
```

---

## 🔗 Related Documentation

- [Troubleshooting Guide](troubleshooting.md) - Common problems and solutions
- [Installation Guide](../installation.md) - Setup and configuration
- [Architecture](../architecture.md) - System design and components
- [Database Schema](../database-schema.md) - Database structure

---

## 📝 Summary

This document tracks known issues and limitations in the Lighting Automation System. Issues are categorized by severity and status, with workarounds provided where available.

**For urgent production issues**, refer to the [Troubleshooting Guide](troubleshooting.md) first.

**To contribute:** If you discover new issues or workarounds, please document them here to help other users and developers.

---

**Last Updated:** 2024-11-07  
**Document Version:** 1.0  
**Maintainer:** DEC Corporation
