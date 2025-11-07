# 🚀 Installation Guide

## Prerequisites

Before installing the Lighting Automation System, ensure you have:

- [x] Web server (Apache/Nginx) installed and configured
- [x] PHP 7.3+ with required extensions
- [x] MySQL 5.7+ or 8.0+
- [x] Composer installed
- [x] Git installed

---

## Step 1: Clone the Repository

```bash
cd /var/www/html
git clone <repository-url> lighting_automation
cd lighting_automation
```

Or copy from the source location:

```bash
cp -r ~/Documents/DEC/lighting_automation-main\ 2/ /var/www/html/lighting_automation
cd /var/www/html/lighting_automation
```

---

## Step 2: Install Dependencies

### Install PHP Dependencies

```bash
composer install
```

### Install Node Dependencies

```bash
npm install
```

---

## Step 3: Configure Environment

### Copy Environment File

```bash
cp .env .env.backup  # If .env exists
# Or create new .env from example
```

### Edit Environment Variables

```bash
nano .env
```

**Key Configuration:**

```ini
APP_NAME="Lighting Automation System"
APP_ENV=production
APP_KEY=  # Will generate in next step
APP_DEBUG=false
APP_URL=http://your-domain.com

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=las_db
DB_USERNAME=your_db_user
DB_PASSWORD=your_db_password

SESSION_DRIVER=database
SESSION_LIFETIME=120

MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=your_email@gmail.com
MAIL_PASSWORD=your_email_password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=your_email@gmail.com
MAIL_FROM_NAME="${APP_NAME}"
```

---

## Step 4: Generate Application Key

```bash
php artisan key:generate
```

This will set the `APP_KEY` in your `.env` file.

---

## Step 5: Create Database

### Via MySQL Command Line

```bash
mysql -u root -p
```

```sql
CREATE DATABASE las_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'las_user'@'localhost' IDENTIFIED BY 'secure_password';
GRANT ALL PRIVILEGES ON las_db.* TO 'las_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

---

## Step 6: Run Migrations

```bash
php artisan migrate
```

This will create the following tables:
- `activity_log`
- `las_panel_tb`
- `web_page_settings`
- `sessions`
- `user_tb`
- `las_switch_tb`

---

## Step 7: Set Permissions

### Set Ownership

```bash
sudo chown -R www-data:www-data /var/www/html/lighting_automation
```

### Set Directory Permissions

```bash
sudo chmod -R 755 /var/www/html/lighting_automation
sudo chmod -R 775 /var/www/html/lighting_automation/storage
sudo chmod -R 775 /var/www/html/lighting_automation/bootstrap/cache
```

### Create Directories for Hardware Communication

```bash
mkdir -p storage/app/switch_state
mkdir -p storage/app/switch_timer
chmod 775 storage/app/switch_state
chmod 775 storage/app/switch_timer
```

---

## Step 8: Configure Web Server

### Apache Configuration

Create `/etc/apache2/sites-available/lighting-automation.conf`:

```apache
<VirtualHost *:80>
    ServerName your-domain.com
    ServerAdmin admin@your-domain.com
    DocumentRoot /var/www/html/lighting_automation/public

    <Directory /var/www/html/lighting_automation/public>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/las-error.log
    CustomLog ${APACHE_LOG_DIR}/las-access.log combined
</VirtualHost>
```

Enable site and rewrite module:

```bash
sudo a2ensite lighting-automation.conf
sudo a2enmod rewrite
sudo systemctl restart apache2
```

### Nginx Configuration

Create `/etc/nginx/sites-available/lighting-automation`:

```nginx
server {
    listen 80;
    server_name your-domain.com;
    root /var/www/html/lighting_automation/public;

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

    location ~ \\.php$ {
        fastcgi_pass unix:/var/run/php/php8.0-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\\.(?!well-known).* {
        deny all;
    }
}
```

Enable site:

```bash
sudo ln -s /etc/nginx/sites-available/lighting-automation /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

---

## Step 9: Compile Assets

```bash
npm run production
```

---

## Step 10: Create Initial User

You'll need to manually insert an admin user into the database:

```sql
USE las_db;

INSERT INTO user_tb (user_name, user_real_name, user_password, user_type, created_at, updated_at)
VALUES (
    'admin',
    'System Administrator',
    '$2y$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi',  -- password: 'password'
    'admin',
    NOW(),
    NOW()
);
```

!!! warning "Change Default Password"
    Make sure to change this default password immediately after first login!

---

## Step 11: Test Installation

1. **Visit the application URL:**
   ```
   http://your-domain.com
   ```

2. **Login with default credentials:**
   - Username: `admin`
   - Password: `password`

3. **Verify functionality:**
   - Switch listing page loads
   - User management accessible
   - Settings page accessible

---

## Step 12: Hardware Module Setup

### File System Access

Ensure hardware modules have access to:

```
/var/www/html/lighting_automation/storage/app/switch_state/
/var/www/html/lighting_automation/storage/app/switch_timer/
```

### Database Access

Configure hardware modules with MySQL credentials to update heart beat:

```
Host: 127.0.0.1 (or server IP)
Database: las_db
Table: las_switch_tb
Column: heart_beat
```

---

## Troubleshooting

### Issue: 500 Internal Server Error

**Solution:**
```bash
php artisan cache:clear
php artisan config:clear
php artisan view:clear
```

### Issue: Permission Denied

**Solution:**
```bash
sudo chown -R www-data:www-data storage bootstrap/cache
sudo chmod -R 775 storage bootstrap/cache
```

### Issue: Database Connection Failed

**Solution:**
- Verify MySQL is running: `sudo systemctl status mysql`
- Check credentials in `.env`
- Test connection: `mysql -u las_user -p las_db`

### Issue: Session Not Working

**Solution:**
```bash
php artisan session:table
php artisan migrate
```

---

## Post-Installation

1. **Change default admin password**
2. **Create additional user accounts**
3. **Configure web page settings** (logo, title)
4. **Test switch creation and control**
5. **Verify hardware module communication**
6. **Set up backups** (database and files)

---

## Next Steps

- [Configuration Overview](configuration.md)
- [User Management](user-management.md)
- [Switch Management](modules/switch-management.md)