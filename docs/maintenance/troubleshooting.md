# 🔧 Troubleshooting

This guide provides comprehensive troubleshooting procedures for common issues encountered in the Lighting Automation System. Issues are categorized by component for easier navigation.

---

## 🔍 Diagnostic Starting Points

### Quick Diagnostics

Before diving into specific issues, run these quick checks:

```bash
# Check application status
php artisan about

# Check Laravel logs
tail -f storage/logs/laravel.log

# Check web server logs
# Apache:
tail -f /var/log/apache2/error.log
# Nginx:
tail -f /var/log/nginx/error.log

# Check MySQL status
sudo systemctl status mysql

# Test database connection
php artisan tinker
>>> DB::connection()->getPdo();
```

### Enable Debug Mode (Development Only)

```ini
# .env
APP_DEBUG=true
APP_ENV=local
```

**⚠️ Warning:** Never enable `APP_DEBUG=true` in production as it exposes sensitive information.

---

## 🗄️ Database Issues

### Issue 1: Database Connection Failed

**Symptoms:**
- "SQLSTATE[HY000] [2002] Connection refused"
- "SQLSTATE[HY000] [1045] Access denied for user"
- Application shows blank page or 500 error

**Diagnosis:**

```bash
# Check MySQL is running
sudo systemctl status mysql

# Test connection manually
mysql -u root -p -e "SHOW DATABASES;"

# Check Laravel can connect
php artisan tinker
>>> DB::connection()->getPdo();
```

**Solutions:**

**1. MySQL not running:**
```bash
sudo systemctl start mysql
sudo systemctl enable mysql  # Auto-start on boot
```

**2. Wrong credentials:**
```ini
# .env - Verify these settings
DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=3380
DB_DATABASE=las_db
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

**3. Database doesn't exist:**
```bash
mysql -u root -p -e "CREATE DATABASE las_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
```

**4. User lacks privileges:**
```sql
GRANT ALL PRIVILEGES ON las_db.* TO 'las_user'@'localhost';
FLUSH PRIVILEGES;
```

### Issue 2: Migration Failures

**Symptoms:**
- "SQLSTATE[42S01]: Base table or view already exists"
- "SQLSTATE[42S02]: Base table or view not found"
- Migrations hang or timeout

**Solutions:**

**1. Table already exists:**
```bash
# Check which migrations have run
php artisan migrate:status

# Rollback last batch
php artisan migrate:rollback

# Or start fresh (CAUTION: destroys data)
php artisan migrate:fresh
```

**2. Migration timeout:**
```ini
# .env - Increase timeout
DB_TIMEOUT=60
```

---

## 🔌 Switch Hardware Communication Issues

### Issue 3: Switch State Files Not Being Created

**Symptoms:**
- Switches don't respond to ON/OFF commands
- Hardware modules not reading commands
- Files missing from `storage/app/switch_state/`

**Diagnosis:**

```bash
# Check directories exist
ls -la storage/app/ | grep switch

# Check permissions
ls -la storage/app/switch_state/

# Check web server user
ps aux | grep php

# Test write access
sudo -u www-data touch storage/app/switch_state/test_file
```

**Solutions:**

**1. Directories don't exist:**
```bash
mkdir -p storage/app/switch_state
mkdir -p storage/app/switch_timer
```

**2. Permission issues:**
```bash
chmod -R 775 storage/app/switch_state
chmod -R 775 storage/app/switch_timer
chown -R www-data:www-data storage/app/switch_state
chown -R www-data:www-data storage/app/switch_timer
```

**3. Verify file creation:**
```bash
# After switch control
ls -lh storage/app/switch_state/
cat storage/app/switch_state/1_3  # Should show "1" or "2"
```

### Issue 4: Switches Show "Offline" Status

**Symptoms:**
- All/most switches show "Offline" in dashboard
- Heart_beat timestamps are old (>2 minutes)
- Hardware modules not updating database

**Diagnosis:**

```bash
# Check heartbeat timestamps
php artisan tinker
>>> DB::table('las_switch_tb')->select('switch_name', 'heart_beat')->get();

# Check if any switch is online (heart_beat < 2 min ago)
>>> DB::table('las_switch_tb')
    ->where('heart_beat', '>', now()->subMinutes(2))
    ->count();
```

**Causes & Solutions:**

**1. Hardware modules not running:**
- Check if hardware polling service is active
- Verify hardware can access database
- Check hardware logs

**2. Network connectivity:**
```bash
# From hardware module, test database connection
mysql -h localhost -u las_user -p las_db -e "SELECT 1;"
```

**3. Database connection from hardware:**
- Verify hardware has correct DB credentials
- Check firewall allows connection from hardware IP
- Verify MySQL bind-address allows remote connections

### Issue 5: Switches Not Responding to Commands

**Symptoms:**
- Click ON/OFF in UI but switch doesn't change state
- Database updates but hardware doesn't respond
- Files created but hardware not reading them

**Diagnosis:**

```bash
# Verify file was created
ls -lh storage/app/switch_state/

# Check file content
cat storage/app/switch_state/1_3  # Should match intended state (1 or 2)

# Verify database was updated
php artisan tinker
>>> SwitchModel::find($switch_id)->switch_state;
```

**Solutions:**

**1. File not being created:**
```php
// Check controller logic in LASSwitchController.php
// Verify Storage::put() is called
```

**2. Hardware not polling files:**
- Check hardware polling interval
- Verify file path matches hardware configuration
- Check hardware read permissions on directories

**3. Incorrect file format:**
```bash
# File should contain only "1" or "2", not "true/false" or "on/off"
echo "1" > storage/app/switch_state/1_3  # Correct
```

---

## 🌐 Web Server Issues

### Issue 6: 404 Not Found on All Routes

**Symptoms:**
- Homepage works but all other pages show 404
- "The requested URL was not found on this server"

**Cause:** `.htaccess` not working or `mod_rewrite` disabled

**Solutions:**

**Apache:**
```bash
# Enable mod_rewrite
sudo a2enmod rewrite
sudo systemctl restart apache2

# Check .htaccess exists
ls -la public/.htaccess

# Verify AllowOverride is set
# In /etc/apache2/sites-available/las.conf
<Directory /var/www/lighting_automation/public>
    AllowOverride All
</Directory>
```

**Nginx:**
```nginx
# Ensure try_files is configured
location / {
    try_files $uri $uri/ /index.php?$query_string;
}
```

### Issue 7: 500 Internal Server Error

**Symptoms:**
- Blank page or generic 500 error
- No detailed error message

**Diagnosis:**

```bash
# Check Laravel logs
tail -f storage/logs/laravel.log

# Check web server logs
# Apache
tail -f /var/log/apache2/error.log
# Nginx
tail -f /var/log/nginx/error.log

# Enable debug temporarily
# .env
APP_DEBUG=true
```

**Common Causes:**

**1. Permission issues:**
```bash
chmod -R 775 storage bootstrap/cache
chown -R www-data:www-data storage bootstrap/cache
```

**2. Missing .env file:**
```bash
cp .env.example .env
php artisan key:generate
```

**3. Composer dependencies:**
```bash
composer install --no-dev
```

**4. PHP memory limit:**
```ini
; php.ini
memory_limit = 256M
```

### Issue 8: CSS/JS Not Loading

**Symptoms:**
- Page loads but no styling
- JavaScript functionality broken
- Console shows 404 for asset files

**Solutions:**

**1. Cache issue:**
```bash
php artisan cache:clear
php artisan config:clear
php artisan view:clear
```

**2. Wrong asset URL:**
```ini
# .env
ASSET_URL=http://your-domain.com
```

**3. Clear browser cache:**
```
Ctrl+Shift+R (Windows/Linux)
Cmd+Shift+R (Mac)
```

---

## 🔐 Authentication Issues

### Issue 9: Cannot Login (Invalid Credentials)

**Symptoms:**
- Correct password doesn't work
- "Invalid username or password" error
- Password reset doesn't help

**Diagnosis:**

```bash
# Check user exists
php artisan tinker
>>> UserAccountModel::where('user_name', 'admin')->first();

# Check password hash
>>> $user = UserAccountModel::where('user_name', 'admin')->first();
>>> Hash::check('your-password', $user->user_password);
```

**Solutions:**

**1. Reset password manually:**
```bash
php artisan tinker
>>> $user = UserAccountModel::where('user_name', 'admin')->first();
>>> $user->user_password = Hash::make('newpassword123');
>>> $user->save();
```

**2. Check session configuration:**
```ini
# .env
SESSION_DRIVER=database
SESSION_LIFETIME=120
```

**3. Clear sessions:**
```bash
php artisan session:table
php artisan migrate
# If using database sessions
DB::table('sessions')->truncate();
```

### Issue 10: Logged Out Immediately After Login

**Symptoms:**
- Login succeeds but redirects back to login
- Session not persisting

**Solutions:**

**1. Session permissions:**
```bash
chmod -R 775 storage/framework/sessions
chown -R www-data:www-data storage/framework/sessions
```

**2. Session table missing (if using database driver):**
```bash
# Create sessions table
php artisan session:table
php artisan migrate
```

**3. Cookie domain mismatch:**
```php
// config/session.php
'domain' => env('SESSION_DOMAIN', null),
'secure' => env('SESSION_SECURE_COOKIE', false),
'same_site' => 'lax',
```

---

## 🎨 Web Page Settings Issues

### Issue 11: Logo Not Displaying

**Symptoms:**
- Logo upload succeeds but doesn't appear
- Broken image icon shown
- Default logo missing

**Diagnosis:**

```bash
# Check settings exist
php artisan tinker
>>> WebPageSettingsModel::first();

# Check image_logo field has data
>>> $settings = WebPageSettingsModel::first();
>>> strlen($settings->image_logo); // Should be > 0
```

**Solutions:**

**1. Image too large:**
- Reduce image size to < 10MB
- Optimize image before upload

**2. Invalid base64 encoding:**
```bash
# Re-upload logo through admin interface
```

**3. Cache issue:**
```bash
php artisan cache:clear
php artisan view:clear
# Clear browser cache
```

### Issue 12: Logo Appears Distorted

**Symptoms:**
- Logo stretched or squashed
- Wrong aspect ratio

**Solution:**

Adjust logo widths in Web Settings:
```
# Try different values
Header Width: 70-100px
Login Width: 100-150px
```

---

## 📊 DataTables Issues

### Issue 13: DataTables Not Loading / Shows "No data available"

**Symptoms:**
- Table shows "No data available in table"
- Loading indicator spins forever
- Console shows AJAX errors

**Diagnosis:**

```bash
# Check browser console for errors (F12)
# Look for AJAX request failures

# Check Laravel logs
tail -f storage/logs/laravel.log

# Test endpoint directly
curl http://your-domain.com/getSwitchList
```

**Solutions:**

**1. Route not defined:**
```bash
php artisan route:list | grep getSwitchList
```

**2. CSRF token mismatch:**
```javascript
// Verify CSRF token in JavaScript
$.ajaxSetup({
    headers: {
        'X-CSRF-TOKEN': $('meta[name="csrf-token"]').attr('content')
    }
});
```

**3. Query error:**
```bash
# Check logs for SQL errors
tail -f storage/logs/laravel.log
```

---

## 💾 Performance Issues

### Issue 14: Slow Page Load Times

**Symptoms:**
- Pages take >5 seconds to load
- DataTables very slow
- High server load

**Diagnosis:**

```bash
# Check server resources
top
df -h  # Disk space
free -h  # Memory
```

**Solutions:**

**1. Enable caching:**
```bash
php artisan config:cache
php artisan route:cache
php artisan view:clear
```

**2. Optimize database:**
```sql
-- Analyze tables
ANALYZE TABLE las_switch_tb, user_tb;

-- Optimize tables
OPTIMIZE TABLE las_switch_tb, user_tb;
```

**3. Add database indexes:**
```sql
-- Index for heartbeat queries
CREATE INDEX idx_heart_beat ON las_switch_tb(heart_beat);

-- Index for user queries
CREATE INDEX idx_user_name ON user_tb(user_name);
```

### Issue 15: Out of Memory Errors

**Symptoms:**
- "Allowed memory size exhausted"
- Process killed by system
- 500 error on specific pages

**Solutions:**

**1. Increase PHP memory:**
```ini
; php.ini
memory_limit = 512M  # or higher
```

```bash
sudo systemctl restart apache2  # or nginx/php-fpm
```

**2. Optimize queries:**
```php
// Use pagination
$switches = SwitchModel::paginate(100);

// Instead of get() for large datasets
$switches = SwitchModel::all();  // Bad
```

---

## 🛠️ Activity Log Issues

### Issue 16: Activity Log Growing Too Large

**Symptoms:**
- Database size growing rapidly
- Slow queries on activity_log table
- Disk space issues

**Solutions:**

**1. Clean old activity logs:**
```bash
php artisan tinker
>>> Activity::where('created_at', '<', now()->subMonths(6))->delete();
```

**2. Optimize table:**
```sql
OPTIMIZE TABLE activity_log;
```

**3. Schedule periodic cleanup:**
```php
// app/Console/Kernel.php
protected function schedule(Schedule $schedule)
{
    $schedule->call(function() {
        Activity::where('created_at', '<', now()->subMonths(3))->delete();
    })->monthly();
}
```

---

## 🔍 Diagnostic Commands

### Useful Artisan Commands

```bash
# Application info
php artisan about

# List all routes
php artisan route:list

# Test database connection
php artisan migrate:status

# Interactive shell
php artisan tinker

# Clear all caches
php artisan optimize:clear

# View Laravel logs in real-time
tail -f storage/logs/laravel.log
```

### Database Diagnostic Queries

```sql
-- Check table sizes
SELECT 
    table_name,
    ROUND(((data_length + index_length) / 1024 / 1024), 2) AS "Size (MB)"
FROM information_schema.TABLES
WHERE table_schema = "las_db"
ORDER BY (data_length + index_length) DESC;

-- Count records per table
SELECT COUNT(*) FROM las_switch_tb;
SELECT COUNT(*) FROM user_tb;
SELECT COUNT(*) FROM activity_log;

-- Find offline switches
SELECT switch_name, heart_beat 
FROM las_switch_tb 
WHERE heart_beat < DATE_SUB(NOW(), INTERVAL 2 MINUTE);

-- Check switch states
SELECT switch_state, COUNT(*) 
FROM las_switch_tb 
GROUP BY switch_state;
```

---

## 📞 Getting Help

### Log Files to Check

1. **Laravel Application:** `storage/logs/laravel.log`
2. **Apache Access:** `/var/log/apache2/access.log`
3. **Apache Error:** `/var/log/apache2/error.log`
4. **Nginx Access:** `/var/log/nginx/access.log`
5. **Nginx Error:** `/var/log/nginx/error.log`
6. **MySQL Error:** `/var/log/mysql/error.log`
7. **PHP-FPM:** `/var/log/php8.0-fpm.log`

### Information to Gather

```bash
# System info
php -v
mysql --version
composer --version

# Laravel info
php artisan --version
php artisan about

# Error details
tail -n 100 storage/logs/laravel.log

# Server resources
df -h
free -h
```

---

## 🔗 Related Documentation

- [Installation Guide](../installation.md) - Initial setup and configuration
- [Known Issues](known-issues.md) - Documented bugs and limitations
- [Configuration](../configuration.md) - System configuration guides
- [Database Schema](../database-schema.md) - Database structure reference
- [Architecture](../architecture.md) - System architecture overview

---

## 📝 Summary

This troubleshooting guide covers the most common issues encountered in Lighting Automation System deployments. For issues not covered here:

1. **Check logs first** - Most issues leave traces in Laravel or web server logs
2. **Enable debug mode temporarily** - Only in development environments
3. **Document your solution** - Help others by updating this guide

When reporting issues, always include:
- Laravel version (`php artisan --version`)
- PHP version (`php -v`)
- Error messages from logs
- Steps to reproduce
- Environment details (dev/staging/production)

---

**Last Updated:** 2024-11-07  
**Document Version:** 1.0  
**Maintainer:** DEC Corporation
