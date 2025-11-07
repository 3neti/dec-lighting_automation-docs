# 📧 Email Configuration

The Lighting Automation System uses Laravel's **Mail** facade for email functionality. While the current implementation does not have active email features, the mail configuration is in place for future enhancements such as user notifications, password resets, or system alerts.

---

## 📋 Overview

**Configuration:** `.env` file + `config/mail.php`  
**Default Driver:** SMTP (Gmail)  
**Current Usage:** Not actively implemented  
**Future Use Cases:** 
- Password reset emails
- System alert notifications
- Hardware offline alerts
- User account notifications

---

## 🔑 SMTP Configuration

### Environment Variables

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

| Variable | Description | Example | Required |
|----------|-------------|---------|----------|
| `MAIL_MAILER` | Mail driver | smtp, mailgun, ses, log | Yes |
| `MAIL_HOST` | SMTP server | smtp.gmail.com | Yes |
| `MAIL_PORT` | SMTP port | 587 (TLS), 465 (SSL) | Yes |
| `MAIL_USERNAME` | SMTP username | your-email@gmail.com | Yes |
| `MAIL_PASSWORD` | SMTP password | App-specific password | Yes |
| `MAIL_ENCRYPTION` | Encryption type | tls, ssl | Yes |
| `MAIL_FROM_ADDRESS` | From email | noreply@company.com | Yes |
| `MAIL_FROM_NAME` | From name | "Lighting Automation System" | Yes |

---

## ⚙️ Provider-Specific Setup

### Gmail Configuration

**Requirements:**
1. Gmail account
2. **App Password** (if 2FA enabled)
3. "Less secure app access" enabled (if not using app password)

**Setup Steps:**

1. **Enable 2-Step Verification** (Recommended)
   - Go to [Google Account Security](https://myaccount.google.com/security)
   - Security → 2-Step Verification → Enable

2. **Generate App Password**
   - Security → App passwords
   - Select app: Mail
   - Select device: Other (Lighting Automation System)
   - Copy generated 16-character password

3. **Configure .env**
   ```bash
   MAIL_MAILER=smtp
   MAIL_HOST=smtp.gmail.com
   MAIL_PORT=587
   MAIL_USERNAME=your-email@gmail.com
   MAIL_PASSWORD=abcd efgh ijkl mnop  # App password
   MAIL_ENCRYPTION=tls
   MAIL_FROM_ADDRESS=your-email@gmail.com
   MAIL_FROM_NAME="Lighting Automation System"
   ```

**Port Options:**
- **587** - TLS/STARTTLS (Recommended)
- **465** - SSL (Alternative)

### Microsoft 365 / Outlook

```bash
MAIL_MAILER=smtp
MAIL_HOST=smtp.office365.com
MAIL_PORT=587
MAIL_USERNAME=your-email@yourdomain.com
MAIL_PASSWORD=your-password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=your-email@yourdomain.com
MAIL_FROM_NAME="Lighting Automation System"
```

### Custom SMTP Server

```bash
MAIL_MAILER=smtp
MAIL_HOST=mail.yourdomain.com
MAIL_PORT=587
MAIL_USERNAME=las@yourdomain.com
MAIL_PASSWORD=secure_password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=noreply@yourdomain.com
MAIL_FROM_NAME="LAS - Your Company"
```

### Development (Log Driver)

For local development, log emails instead of sending:

```bash
MAIL_MAILER=log
```

Emails will be written to `storage/logs/laravel.log`

---

## 🧪 Testing Email Configuration

### Test via Tinker

```bash
php artisan tinker
```

```php
// Send test email
Mail::raw('This is a test email from Lighting Automation System', function($message) {
    $message->to('recipient@example.com')
            ->subject('LAS Test Email');
});

// Check for errors
// If no exception thrown, email sent successfully
```

### Test via Route

Create temporary test route:

```php
// routes/web.php
Route::get('/test-email', function() {
    Mail::raw('Test email from LAS', function($message) {
        $message->to('test@example.com')
                ->subject('Test Email');
    });
    return 'Email sent!';
});
```

Navigate to: `http://your-domain.com/test-email`

### Check Logs

If using `log` driver:

```bash
tail -f storage/logs/laravel.log
```

Look for email content in logs.

---

## 🛠️ Troubleshooting

### Issue: "Failed to authenticate on SMTP server"

**Error:** `Swift_TransportException: Failed to authenticate`

**Causes:**
- Incorrect username/password
- 2FA enabled without app password
- "Less secure apps" disabled

**Solution:**
```bash
# Gmail: Generate app password
# Or enable less secure apps (not recommended)

# Verify credentials
MAIL_USERNAME=correct-email@gmail.com
MAIL_PASSWORD=correct-app-password

# Test connection
telnet smtp.gmail.com 587
```

### Issue: "Connection refused"

**Error:** `Connection refused [smtp.gmail.com #587]`

**Causes:**
- Firewall blocking port 587/465
- Incorrect host/port
- Network restrictions

**Solution:**
```bash
# Test SMTP connectivity
telnet smtp.gmail.com 587

# If fails, check firewall
sudo ufw allow out 587/tcp

# Try alternative port (SSL)
MAIL_PORT=465
MAIL_ENCRYPTION=ssl
```

### Issue: "Could not instantiate mail function"

**Error:** `Could not instantiate mail function`

**Cause:** PHP mail() function not configured (when using `mail` driver)

**Solution:**
```bash
# Switch to SMTP driver
MAIL_MAILER=smtp

# Or configure sendmail
apt-get install sendmail
```

### Issue: Emails Go to Spam

**Causes:**
- No SPF/DKIM records
- Sending from generic domain
- High spam score

**Solution:**
1. **Add SPF Record:**
   ```dns
   TXT  @  "v=spf1 include:_spf.google.com ~all"
   ```

2. **Add DKIM Record:**
   - Configure in Gmail/provider settings
   - Add TXT record to DNS

3. **Use Company Domain:**
   ```bash
   MAIL_FROM_ADDRESS=noreply@yourcompany.com
   ```

4. **Verify Sender Reputation:**
   - Use services like MXToolbox
   - Check if IP is blacklisted

---

## 🔒 Security Best Practices

### 1. Use App Passwords

❌ **Don't:**
```bash
MAIL_PASSWORD=my_gmail_password
```

✅ **Do:**
```bash
MAIL_PASSWORD=abcd efgh ijkl mnop  # App-specific password
```

### 2. Secure Credentials

```bash
# Restrict .env file permissions
chmod 600 .env

# Never commit .env to git
echo ".env" >> .gitignore
```

### 3. Use TLS Encryption

```bash
MAIL_ENCRYPTION=tls  # Encrypt connection
MAIL_PORT=587        # TLS port
```

### 4. Rate Limiting

Prevent email abuse (if implementing email features):

```php
// In routes/web.php
Route::post('/send-notification', [NotificationController::class, 'send'])
    ->middleware('throttle:5,60'); // 5 emails per hour
```

### 5. Validate Email Format

```php
$request->validate([
    'email' => 'required|email:rfc,dns'
]);
```

---

## 📝 Future Implementation Examples

### Example 1: Switch Offline Notification

```php
// app/Mail/SwitchOfflineAlert.php
use Illuminate\Mail\Mailable;

class SwitchOfflineAlert extends Mailable
{
    public $switchName;
    public $lastHeartbeat;

    public function __construct($switchName, $lastHeartbeat)
    {
        $this->switchName = $switchName;
        $this->lastHeartbeat = $lastHeartbeat;
    }

    public function build()
    {
        return $this->subject('Switch Offline Alert')
                    ->view('emails.switch-offline');
    }
}
```

**Email Template:** `resources/views/emails/switch-offline.blade.php`
```html
<p>Switch {{ $switchName }} is offline.</p>
<p>Last heartbeat: {{ $lastHeartbeat }}</p>
```

**Usage:**
```php
Mail::to('admin@example.com')->send(
    new SwitchOfflineAlert('Main Lobby Lights', '2024-11-07 15:30:00')
);
```

### Example 2: Daily Status Report

```php
// app/Mail/DailyStatusReport.php
use Illuminate\Mail\Mailable;

class DailyStatusReport extends Mailable
{
    public $totalSwitches;
    public $onlineSwitches;
    public $offlineSwitches;

    public function build()
    {
        return $this->subject('Daily Status Report')
                    ->view('emails.daily-report');
    }
}
```

### Example 3: User Password Reset

```php
// app/Mail/PasswordReset.php (if implementing)
use Illuminate\Mail\Mailable;

class PasswordReset extends Mailable
{
    public $userName;
    public $tempPassword;

    public function build()
    {
        return $this->subject('Password Reset - Lighting Automation System')
                    ->view('emails.password-reset');
    }
}
```

---

## 📊 Production Configuration

### Recommended Settings

```bash
# Use company SMTP server
MAIL_MAILER=smtp
MAIL_HOST=smtp.company.com
MAIL_PORT=587
MAIL_USERNAME=las@company.com
MAIL_PASSWORD=${MAIL_PASSWORD}  # From secrets manager
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=noreply@company.com
MAIL_FROM_NAME="Lighting Automation System"
```

### Email Queue Setup (Optional)

If implementing email notifications with queues:

```bash
# Create jobs table
php artisan queue:table
php artisan migrate

# Update .env
QUEUE_CONNECTION=database

# Process queue
php artisan queue:work --tries=3
```

### Supervisor Configuration (Optional)

```ini
; /etc/supervisor/conf.d/las-queue.conf
[program:las-queue-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/lighting_automation/artisan queue:work --sleep=3 --tries=3
autostart=true
autorestart=true
user=www-data
numprocs=1
redirect_stderr=true
stdout_logfile=/var/www/lighting_automation/storage/logs/queue-worker.log
```

---

## 🔗 Related Documentation

- **[Environment Setup](environment.md)** - Mail configuration variables
- **[Configuration Overview](../configuration.md)** - Application configuration
- **[User Management](../user-management.md)** - User email management

---

**Last Updated:** 2024-11-07  
**Document Version:** 1.0  
**Maintainer:** DEC Corporation
