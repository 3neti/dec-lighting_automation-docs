# 🗄️ Database Schema

Complete database schema documentation for the Lighting Automation System.

## Database Information

**Database Name:** `las_db`  
**DBMS:** MySQL 5.7+ / 8.0+  
**Storage Engine:** InnoDB  
**Character Set:** utf8mb4  
**Collation:** utf8mb4_unicode_ci

---

## Entity Relationship Diagram

```mermaid
erDiagram
    user_tb ||--o{ las_switch_tb : creates
    user_tb ||--o{ las_switch_tb : modifies
    user_tb ||--o{ activity_log : performs
    las_switch_tb ||--o{ activity_log : subject
    las_panel_tb ||--o{ las_switch_tb : contains
    web_page_settings ||--|| user_tb : modified_by
    
    user_tb {
        int user_id PK
        text user_name UK
        text user_real_name UK
        text user_password
        varchar user_type
        text created_at
        int created_by_user_idx FK
        text updated_at
        int modified_by_user_idx FK
    }
    
    las_switch_tb {
        int switch_id PK
        text switch_name UK
        int switch_state
        datetime heart_beat
        time switch_on_time
        time switch_off_time
        text switch_send_cmd
        int switch_module_id
        int switch_relay_no
        text switch_panel_name FK
        datetime created_at
        int created_by_user_idx FK
        datetime updated_at
        int modified_by_user_idx FK
    }
    
    las_panel_tb {
        int panel_id PK
        text panel_name UK
    }
    
    web_page_settings {
        int default_web_settings
        varchar navigation_header_title
        longblob image_logo
        double header_navigation_width
        double login_page_logo_width
        datetime created_at
        int created_by_user_idx FK
        datetime updated_at
        int modified_by_user_idx FK
    }
    
    activity_log {
        bigint id PK
        varchar log_name
        text description
        bigint subject_id
        varchar subject_type
        bigint causer_id FK
        varchar causer_type
        json properties
        datetime created_at
        datetime updated_at
    }
    
    sessions {
        varchar id PK
        bigint user_id FK
        varchar ip_address
        text user_agent
        text payload
        int last_activity
    }
```

---

## Tables

### 1. las_switch_tb

**Purpose:** Stores lighting switch definitions and state

**Migration:** `2024_10_21_083854_create_las_switch_tb_table.php`

| Column | Type | Null | Key | Default | Description |
|--------|------|------|-----|---------|-------------|
| switch_id | INT | NO | PK | Auto | Primary key |
| switch_name | TEXT | YES | UNI | NULL | Switch identifier (unique) |
| switch_state | INT | YES | | NULL | 1=ON, 2=OFF |
| heart_beat | DATETIME | YES | | NULL | Last status update from hardware |
| switch_on_time | TIME | YES | | NULL | Scheduled ON time (HH:MM:SS) |
| switch_off_time | TIME | YES | | NULL | Scheduled OFF time (HH:MM:SS) |
| switch_send_cmd | TEXT | YES | | NULL | Command buffer |
| switch_module_id | INT | YES | | NULL | Hardware module identifier |
| switch_relay_no | INT | YES | | NULL | Relay number on module |
| switch_panel_name | TEXT | YES | | NULL | Panel grouping |
| created_at | DATETIME | YES | | NULL | Creation timestamp |
| created_by_user_idx | INT | YES | FK | NULL | Creator user ID |
| updated_at | DATETIME | YES | | NULL | Last update timestamp |
| modified_by_user_idx | INT | YES | FK | NULL | Last modifier user ID |

**Indexes:**
- PRIMARY: switch_id
- UNIQUE: switch_name

**Important Notes:**
- `switch_state` values: 1 (ON), 2 (OFF) - NOT 0!
- `heart_beat` updated by hardware every ~30 seconds
- Offline if heart_beat > 2 minutes ago
- `switch_module_id` + `switch_relay_no` = unique hardware address

**Example Data:**
```sql
INSERT INTO las_switch_tb (
    switch_name, switch_state, switch_on_time, switch_off_time,
    switch_module_id, switch_relay_no, switch_panel_name
) VALUES (
    'Main Lobby Lights', 1, '06:00:00', '22:00:00',
    1, 3, 'Lobby Panel'
);
```

---

### 2. user_tb

**Purpose:** User accounts and authentication

**Migration:** `2024_10_21_083853_create_user_tb_table.php`

| Column | Type | Null | Key | Default | Description |
|--------|------|------|-----|---------|-------------|
| user_id | INT | NO | PK | Auto | Primary key |
| user_name | TEXT | NO | UNI | | Login username (unique) |
| user_real_name | TEXT | NO | UNI | | Display name (unique) |
| user_password | TEXT | NO | | | Hashed password (bcrypt) |
| user_type | VARCHAR(100) | NO | | | 'Admin' or 'User' |
| created_at | TEXT | NO | | | Creation timestamp |
| created_by_user_idx | INT | YES | FK | NULL | Creator user ID |
| updated_at | TEXT | NO | | | Last update timestamp |
| modified_by_user_idx | INT | YES | FK | NULL | Modifier user ID |

**Indexes:**
- PRIMARY: user_id
- UNIQUE: user_name
- UNIQUE: user_real_name

**Important Notes:**
- Passwords MUST be bcrypt hashed (starts with `$2y$`)
- `user_type` is case-sensitive: 'Admin' or 'User'
- Both username and real name must be unique

**Example Data:**
```sql
INSERT INTO user_tb (
    user_name, user_real_name, user_password, user_type,
    created_at, updated_at
) VALUES (
    'admin', 'System Administrator',
    '$2y$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi',
    'Admin', NOW(), NOW()
);
```

---

### 3. web_page_settings

**Purpose:** Web interface customization

**Migration:** `2024_10_21_083851_create_web_page_settings_table.php`

| Column | Type | Null | Key | Default | Description |
|--------|------|------|-----|---------|-------------|
| default_web_settings | INT | YES | | 1 | 1=default, 0=custom |
| navigation_header_title | VARCHAR(255) | YES | | 'Lighting Automation System' | Page title |
| image_logo | LONGBLOB | YES | | | Logo image (base64) |
| header_navigation_width | DOUBLE | YES | | 70 | Logo width in nav (px) |
| login_page_logo_width | DOUBLE | YES | | NULL | Logo width on login (px) |
| created_at | DATETIME | YES | | NULL | Creation timestamp |
| created_by_user_idx | INT | YES | FK | NULL | Creator user ID |
| updated_at | DATETIME | YES | | NULL | Update timestamp |
| modified_by_user_idx | INT | YES | FK | NULL | Modifier user ID |

**Important Notes:**
- Single row table (only one settings record)
- `image_logo` stored as LONGBLOB (base64 encoded)
- Default logo is DEC logo (hardcoded in controller)

---

### 4. activity_log

**Purpose:** Audit trail for all operations

**Migration:** `2024_10_21_083849_create_activity_log_table.php`  
**Package:** Spatie Laravel Activity Log

| Column | Type | Null | Key | Default | Description |
|--------|------|------|-----|---------|-------------|
| id | BIGINT UNSIGNED | NO | PK | Auto | Primary key |
| log_name | VARCHAR(255) | YES | | NULL | Log category |
| description | TEXT | NO | | | Action performed |
| subject_id | BIGINT | YES | IDX | NULL | Subject entity ID |
| subject_type | VARCHAR(255) | YES | IDX | NULL | Subject entity class |
| causer_id | BIGINT | YES | IDX | NULL | User who performed action |
| causer_type | VARCHAR(255) | YES | | NULL | Causer entity class |
| properties | JSON | YES | | NULL | Old/new values |
| created_at | DATETIME | YES | | NULL | Action timestamp |
| updated_at | DATETIME | YES | | NULL | Record update |

**Indexes:**
- PRIMARY: id
- INDEX: subject (subject_type, subject_id)
- INDEX: causer (causer_type, causer_id)
- INDEX: log_name

**Log Names:**
- "Switch Details"
- "User Details"

**Example Data:**
```json
{
    "log_name": "Switch Details",
    "description": "updated",
    "subject_id": 5,
    "subject_type": "App\\Models\\SwitchModel",
    "causer_id": 1,
    "causer_type": "App\\Models\\User",
    "properties": {
        "attributes": {"switch_state": 1},
        "old": {"switch_state": 2}
    },
    "created_at": "2024-11-07 15:30:00"
}
```

---

### 5. sessions

**Purpose:** Database-backed user sessions

**Migration:** `2024_10_21_083852_create_sessions_table.php`

| Column | Type | Null | Key | Default | Description |
|--------|------|------|-----|---------|-------------|
| id | VARCHAR(255) | NO | PK | | Session ID |
| user_id | BIGINT UNSIGNED | YES | IDX | NULL | Logged-in user ID |
| ip_address | VARCHAR(45) | YES | | NULL | Client IP |
| user_agent | TEXT | YES | | NULL | Browser info |
| payload | TEXT | NO | | | Serialized session data |
| last_activity | INT | NO | IDX | | Unix timestamp |

**Indexes:**
- PRIMARY: id
- INDEX: user_id
- INDEX: last_activity

**Session Lifetime:** 120 minutes

**Cleanup Query:**
```sql
DELETE FROM sessions 
WHERE last_activity < UNIX_TIMESTAMP(DATE_SUB(NOW(), INTERVAL 2 HOUR));
```

---

### 6. las_panel_tb

**Purpose:** Panel grouping (reference data)

**Migration:** `2024_10_21_083850_create_las_panel_tb_table.php`

| Column | Type | Null | Key | Default | Description |
|--------|------|------|-----|---------|-------------|
| panel_id | INT | NO | PK | Auto | Primary key |
| panel_name | TEXT | YES | UNI | NULL | Panel name (unique) |

**Note:** Referenced by `las_switch_tb.switch_panel_name` but no formal FK constraint

---

## Relationships

### User → Switch (Created By)

```sql
SELECT s.*, u.user_real_name as creator
FROM las_switch_tb s
LEFT JOIN user_tb u ON s.created_by_user_idx = u.user_id;
```

### User → Activity Log (Causer)

```sql
SELECT a.*, u.user_real_name
FROM activity_log a
JOIN user_tb u ON a.causer_id = u.user_id
WHERE a.log_name = 'Switch Details';
```

### Switch → Activity Log (Subject)

```sql
SELECT a.*, s.switch_name
FROM activity_log a
JOIN las_switch_tb s ON a.subject_id = s.switch_id
WHERE a.subject_type = 'App\\Models\\SwitchModel';
```

---

## Common Queries

### Active Switches with Status

```sql
SELECT 
    switch_id,
    switch_name,
    switch_state,
    CASE 
        WHEN heart_beat IS NULL THEN 'No Data'
        WHEN TIMESTAMPDIFF(MINUTE, heart_beat, NOW()) < 2 THEN 'Online'
        ELSE 'Offline'
    END as status,
    heart_beat,
    switch_on_time,
    switch_off_time
FROM las_switch_tb
ORDER BY switch_name;
```

### Users by Role

```sql
SELECT 
    user_type,
    COUNT(*) as count,
    GROUP_CONCAT(user_real_name ORDER BY user_real_name) as users
FROM user_tb
GROUP BY user_type;
```

### Recent Activity

```sql
SELECT 
    a.created_at,
    u.user_real_name as user,
    a.log_name,
    a.description,
    a.subject_type,
    a.subject_id
FROM activity_log a
LEFT JOIN user_tb u ON a.causer_id = u.user_id
ORDER BY a.created_at DESC
LIMIT 50;
```

### Offline Switches

```sql
SELECT 
    switch_name,
    heart_beat,
    TIMESTAMPDIFF(MINUTE, heart_beat, NOW()) as minutes_offline
FROM las_switch_tb
WHERE heart_beat IS NOT NULL
    AND TIMESTAMPDIFF(MINUTE, heart_beat, NOW()) >= 2
ORDER BY heart_beat ASC;
```

---

## Migrations

**Migration Order:**
1. `2024_10_21_083849_create_activity_log_table.php`
2. `2024_10_21_083850_create_las_panel_tb_table.php`
3. `2024_10_21_083851_create_web_page_settings_table.php`
4. `2024_10_21_083852_create_sessions_table.php`
5. `2024_10_21_083853_create_user_tb_table.php`
6. `2024_10_21_083854_create_las_switch_tb_table.php`

**Run Migrations:**
```bash
php artisan migrate
```

**Rollback:**
```bash
php artisan migrate:rollback
```

---

## Database Maintenance

### Backup

```bash
mysqldump -u username -p las_db > las_db_backup_$(date +%Y%m%d).sql
```

### Restore

```bash
mysql -u username -p las_db < las_db_backup_20241107.sql
```

### Clean Old Sessions

```sql
DELETE FROM sessions 
WHERE last_activity < UNIX_TIMESTAMP(DATE_SUB(NOW(), INTERVAL 1 WEEK));
```

### Vacuum Activity Log

```sql
-- Archive old logs (optional)
CREATE TABLE activity_log_archive LIKE activity_log;

INSERT INTO activity_log_archive
SELECT * FROM activity_log
WHERE created_at < DATE_SUB(NOW(), INTERVAL 1 YEAR);

DELETE FROM activity_log
WHERE created_at < DATE_SUB(NOW(), INTERVAL 1 YEAR);
```

---

## Next Steps

- [Models](models.md) - Eloquent model documentation
- [Architecture](architecture.md) - Application structure
