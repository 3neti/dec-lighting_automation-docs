# ⚙️ System Requirements

## Server Requirements

### Web Server
- **Apache** 2.4+ or **Nginx** 1.15+
- mod_rewrite enabled (Apache)
- URL rewrite support

### PHP
- **Version:** 7.3, 7.4, 8.0, or 8.2
- **Required Extensions:**
  - OpenSSL
  - PDO
  - Mbstring
  - Tokenizer
  - XML
  - Ctype
  - JSON
  - BCMath
  - Fileinfo

### Database
- **MySQL** 5.7+ or 8.0+
- **Database:** `las_db`
- **Privileges:** CREATE, ALTER, SELECT, INSERT, UPDATE, DELETE

### Storage
- Minimum 500MB free disk space
- Write permissions for:
  - `storage/` directory
  - `bootstrap/cache/` directory
  - `storage/app/switch_state/` directory
  - `storage/app/switch_timer/` directory

---

## Hardware Requirements

### Minimum Specifications
- **CPU:** 2 cores @ 2.0 GHz
- **RAM:** 2 GB
- **Storage:** 10 GB
- **Network:** 100 Mbps

### Recommended Specifications
- **CPU:** 4 cores @ 2.5 GHz+
- **RAM:** 4 GB+
- **Storage:** 50 GB SSD
- **Network:** 1 Gbps

---

## Hardware Modules

### Requirements
- File system access to `storage/app/switch_state/` and `storage/app/switch_timer/`
- Database connectivity (MySQL) for heart beat updates
- Network connectivity to web server

### Specifications
- Module ID assignment
- Relay board with numbered relays
- Polling interval: < 60 seconds recommended

---

## Development Environment

### Required Software
- **Composer** (PHP dependency manager)
- **Node.js & npm** (for Laravel Mix)
- **Git** (version control)

### Optional Tools
- **PhpMyAdmin** or **MySQL Workbench** (database management)
- **Postman** (API testing)
- **VS Code** or **PHPStorm** (IDE)

---

## Browser Compatibility

### Supported Browsers
- **Chrome** 90+
- **Firefox** 88+
- **Safari** 14+
- **Edge** 90+

### Required Features
- JavaScript enabled
- Cookies enabled
- LocalStorage support

---

## Network Requirements

### Ports
- **HTTP:** 80
- **HTTPS:** 443 (recommended)
- **MySQL:** 3306 (internal only)

### Connectivity
- Web server accessible from client browsers
- Hardware modules can reach web server's file system
- Hardware modules can connect to MySQL database

---

## Security Requirements

### SSL/TLS
- SSL certificate recommended for production
- HTTPS enforcement recommended

### Firewall
- Allow ports 80/443 from client networks
- Restrict port 3306 to internal network only

### Permissions
- Web server user (www-data, apache) needs write access to storage
- Database user needs appropriate privileges only (no DROP, TRUNCATE)