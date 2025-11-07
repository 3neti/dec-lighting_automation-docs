# ⚙️ Environment Setup

The Lighting Automation System uses Laravel's **environment configuration** to manage application settings, database connections, and other environment-specific parameters. All sensitive configuration is stored in the `.env` file, which is excluded from version control.

---

## 📋 Overview

**Configuration File:** `.env` (project root)  
**Framework:** Laravel 8  
**PHP Version:** 7.3+ / 8.0+

**Purpose:** Centralize all environment-specific settings in a single file that can be customized per deployment environment (local, staging, production).

---

## 🔑 Required Environment Variables

### Application Settings

```bash
APP_NAME="Lighting Automation System"
APP_ENV=local
APP_KEY=base64:aX5Yg7cTEia7Y/egSkcb/f0ofcATkG4NeTHMuTj5Kkg=
APP_DEBUG=true
APP_URL=http://localhost
```

| Variable | Description | Values | Production Recommendation |
|----------|-------------|--------|---------------------------|
| `APP_NAME` | Application name | "Lighting Automation System" | "Lighting Automation System" |
| `APP_ENV` | Environment type | local, staging, production | production |
| `APP_KEY` | Encryption key | base64:... (32 chars) | Generate unique key |
| `APP_DEBUG` | Debug mode | true / false | **false** (security risk if true) |
| `APP_URL` | Base URL | http://localhost | https://las.yourdomain.com |

**Generate APP_KEY:**
```bash
php artisan key:generate
```

**Important:** Never expose `APP_KEY`. It's used for encryption and session security.

### Database Configuration

```bash
DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=3380
DB_DATABASE=las_db
DB_USERNAME=root
DB_PASSWORD=
```

| Variable | Description | Default | Production Example |
|----------|-------------|---------|---------------------|
| `DB_CONNECTION` | Database driver | mysql | mysql |
| `DB_HOST` | Database server | localhost | 192.168.1.100 |
| `DB_PORT` | Database port | 3380 | 3306 |
| `DB_DATABASE` | Database name | las_db | las_db |
| `DB_USERNAME` | Database user | root | las_user |
| `DB_PASSWORD` | Database password | (empty) | **Strong password required** |

**Security Note:** Never use `root` user in production. Create dedicated database user with minimal required privileges.

**Create Production User:**
```sql
CREATE DATABASE las_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

CREATE USER 'las_user'@'localhost' IDENTIFIED BY 'SecureP@ssword123!';
GRANT ALL PRIVILEGES ON las_db.* TO 'las_user'@'localhost';
FLUSH PRIVILEGES;
```

### Session & Cache Configuration

```bash
BROADCAST_DRIVER=log
CACHE_DRIVER=file
QUEUE_CONNECTION=sync
SESSION_DRIVER=database
SESSION_LIFETIME=120
```

| Variable | Description | Values | Recommendation |
|----------|-------------|--------|----------------|
| `CACHE_DRIVER` | Cache storage | file, database, redis | redis (for production) |
| `SESSION_DRIVER` | Session storage | file, database | database (for multi-server) |
| `SESSION_LIFETIME` | Session timeout (minutes) | 120 | 120 (2 hours) |
| `QUEUE_CONNECTION` | Queue driver | sync, database | sync (no queues needed) |

**Session Driver:** Uses `database` to store sessions in `sessions` table (recommended for production).

### Mail Configuration

```bash
MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=
MAIL_FROM_NAME=""
```

**Detailed in:** [Email Configuration](email.md)

### Logging

```bash
LOG_CHANNEL=stack
```

**Log Location:** `storage/logs/laravel.log`  
**Log Levels:** emergency, alert, critical, error, warning, notice, info, debug

**Log Rotation:**
```bash
# Add to crontab for automatic cleanup
0 0 * * * find /var/www/lighting_automation/storage/logs -name "*.log" -mtime +30 -delete
```

---

## 🖥️ Server Requirements

### PHP Requirements

**Minimum PHP Version:** 7.3  
**Recommended:** PHP 8.0+

**Required PHP Extensions:**
```bash
- BCMath PHP Extension
- Ctype PHP Extension
- Fileinfo PHP Extension
- JSON PHP Extension
- Mbstring PHP Extension
- OpenSSL PHP Extension
- PDO PHP Extension
- Tokenizer PHP Extension
- XML PHP Extension
```

**Check PHP Version:**
```bash
php -v
```

**Check Extensions:**
```bash
php -m | grep -E "(bcmath|ctype|fileinfo|json|mbstring|openssl|pdo|tokenizer|xml)"
```

### Web Server

**Supported:**
- Apache 2.4+ (with mod_rewrite)
- Nginx 1.18+

**Document Root:** `/path/to/lighting_automation/public`

**Apache .htaccess (included):**
```apache
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteRule ^(.*)$ public/$1 [L]
</IfModule>
```

**Nginx Configuration:**
```nginx
server {
    listen 80;
    server_name las.yourdomain.com;
    root /var/www/lighting_automation/public;

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";

    index index.php;

    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.0-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

### Database

**MySQL Version:** 5.7+ or 8.0+  
**Database:** `las_db`

**Create Database:**
```sql
CREATE DATABASE las_db 
CHARACTER SET utf8mb4 
COLLATE utf8mb4_unicode_ci;

CREATE USER 'las_user'@'localhost' IDENTIFIED BY 'secure_password';
GRANT ALL PRIVILEGES ON las_db.* TO 'las_user'@'localhost';
FLUSH PRIVILEGES;
```

---

## 🚀 Installation Steps

### 1. Clone/Extract Source Code

```bash
cd /var/www/
# Extract or clone the lighting_automation source
```

### 2. Install Dependencies

```bash
cd lighting_automation
composer install
```

### 3. Environment Configuration

```bash
# Create .env file
cp .env.example .env

# Or if no example exists, create manually
nano .env
```

### 4. Generate Application Key

```bash
php artisan key:generate
```

### 5. Configure .env File

Edit `.env` and update:
- Database credentials
- Application URL
- Debug mode (false for production)
- Timezone (Asia/Manila default)

### 6. Run Migrations

```bash
# Run database migrations
php artisan migrate

# No seeders available for this system
```

### 7. Set Permissions

```bash
# Storage and cache directories
chmod -R 775 storage bootstrap/cache
chown -R www-data:www-data storage bootstrap/cache

# Hardware communication directories
mkdir -p storage/app/switch_state
mkdir -p storage/app/switch_timer
chmod -R 775 storage/app/switch_state
chmod -R 775 storage/app/switch_timer
chown -R www-data:www-data storage/app/switch_state
chown -R www-data:www-data storage/app/switch_timer
```

### 8. Configure Web Server

- Point document root to `/path/to/lighting_automation/public`
- Enable `.htaccess` (Apache) or configure Nginx
- Restart web server

### 9. Test Installation

Navigate to `http://your-domain.com` and verify login page appears.

---

## 🔧 Environment-Specific Configurations

### Local Development

```bash
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost

DB_HOST=localhost
DB_PORT=3380  # MAMP/XAMPP custom port

MAIL_MAILER=log  # Log emails instead of sending
SESSION_DRIVER=file
CACHE_DRIVER=file
```

### Staging Environment

```bash
APP_ENV=staging
APP_DEBUG=true  # Can keep true for testing
APP_URL=https://staging.las.yourdomain.com

DB_HOST=staging-db.internal
DB_PORT=3306

MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com

SESSION_DRIVER=database
CACHE_DRIVER=file
```

### Production Environment

```bash
APP_ENV=production
APP_DEBUG=false  # CRITICAL: Must be false
APP_URL=https://las.yourdomain.com

DB_HOST=production-db.internal
DB_PORT=3306
DB_USERNAME=las_user  # NOT root!
DB_PASSWORD=SecurePassword123!

SESSION_DRIVER=database
CACHE_DRIVER=redis  # If available
QUEUE_CONNECTION=sync

MAIL_MAILER=smtp
MAIL_HOST=smtp.company.com
```

---

## 🛡️ Security Considerations

### Production Checklist

✅ **Set APP_DEBUG=false**
```bash
APP_DEBUG=false
```

✅ **Use HTTPS**
```bash
APP_URL=https://las.yourdomain.com
```

✅ **Strong Database Credentials**
```bash
DB_USERNAME=las_user  # Not root!
DB_PASSWORD=Str0ng!P@ssw0rd123
```

✅ **Restrict File Permissions**
```bash
chmod 644 .env
chmod 755 storage
chown -R www-data:www-data storage
```

✅ **Disable Directory Listing**
```apache
# Apache
Options -Indexes
```

```nginx
# Nginx
autoindex off;
```

✅ **Configure Firewall**
```bash
# Only allow HTTP/HTTPS and SSH
ufw allow 22/tcp
ufw allow 80/tcp
ufw allow 443/tcp
ufw enable
```

---

## 🛠️ Troubleshooting

### Issue: "No application encryption key"

**Error:** `RuntimeException: No application encryption key has been specified.`

**Solution:**
```bash
php artisan key:generate
php artisan config:cache
```

### Issue: Permission Denied

**Error:** `The stream or file "storage/logs/laravel.log" could not be opened`

**Solution:**
```bash
chmod -R 775 storage bootstrap/cache
chown -R www-data:www-data storage
```

### Issue: Database Connection Failed

**Error:** `SQLSTATE[HY000] [2002] Connection refused`

**Solution:**
```bash
# Check database is running
sudo systemctl status mysql

# Verify credentials in .env
# Test connection
php artisan tinker
>>> DB::connection()->getPdo();
```

### Issue: 500 Internal Server Error

**Causes:**
- `.htaccess` not working (Apache mod_rewrite disabled)
- File permissions incorrect
- APP_DEBUG=false hiding errors

**Solution:**
```bash
# Enable debug temporarily
APP_DEBUG=true

# Check Laravel logs
tail -f storage/logs/laravel.log

# Enable Apache mod_rewrite
sudo a2enmod rewrite
sudo systemctl restart apache2
```

### Issue: Session Not Persisting

**Cause:** Session driver misconfigured or permissions issue

**Solution:**
```bash
# If using database sessions
php artisan session:table
php artisan migrate

# If using file sessions
chmod -R 775 storage/framework/sessions
```

### Issue: Hardware Communication Files Not Working

**Problem:** Switch state/timer files not being created

**Solution:**
```bash
# Create directories
mkdir -p storage/app/{switch_state,switch_timer}

# Set permissions
chmod -R 775 storage/app/{switch_state,switch_timer}
chown -R www-data:www-data storage/app/{switch_state,switch_timer}

# Verify
ls -la storage/app/
```

---

## 📊 Performance Optimization

### Enable OpCache (Production)

```ini
; php.ini
opcache.enable=1
opcache.memory_consumption=128
opcache.max_accelerated_files=10000
opcache.revalidate_freq=60
```

### Cache Configuration

```bash
# Cache routes, config, views
php artisan config:cache
php artisan route:cache
php artisan view:cache

# Clear caches (after deployment)
php artisan cache:clear
php artisan config:clear
php artisan route:clear
php artisan view:clear
```

### Use Redis (Production - Optional)

```bash
CACHE_DRIVER=redis
SESSION_DRIVER=redis

REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379
```

**Install Redis:**
```bash
sudo apt-get install redis-server
sudo systemctl enable redis-server
sudo systemctl start redis-server
```

---

## 🔗 Related Documentation

- **[Email Configuration](email.md)** - Mail server setup
- **[Configuration Files](config-files.md)** - Hardware communication file structure
- **[Database Schema](../database-schema.md)** - Database structure
- **[Installation Guide](../installation.md)** - Complete setup guide
- **[Configuration Overview](../configuration.md)** - Application configuration overview

---

**Last Updated:** 2024-11-07  
**Document Version:** 1.0  
**Maintainer:** DEC Corporation
