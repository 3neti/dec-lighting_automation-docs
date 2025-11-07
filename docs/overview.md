# 📋 System Overview

## Introduction

The **Lighting Automation System (LAS)** is a web-based application designed to provide centralized control and automation of lighting systems across facilities. Built on Laravel 8, it combines real-time control capabilities with scheduled automation and comprehensive monitoring.

---

## Business Objectives

### Primary Goals

1. **Centralized Control** - Manage all facility lighting from a single interface
2. **Energy Efficiency** - Reduce energy consumption through automated schedules
3. **Real-time Monitoring** - Track switch status and detect offline devices
4. **Audit Trail** - Maintain complete logs of all control operations
5. **User Access Control** - Role-based access for administrators and operators

### Target Users

- **Facility Managers** - Monitor and control lighting across properties
- **Building Operations** - Day-to-day switch control and scheduling
- **IT Administrators** - System configuration and user management
- **Maintenance Teams** - Troubleshoot offline switches using heart beat data

---

## System Architecture

### High-Level Architecture

```mermaid
flowchart TB
    subgraph "Client Layer"
        ADMIN[Admin Users]
        USER[Regular Users]
    end
    
    subgraph "Application Layer"
        WEB[Web Server<br/>Apache/Nginx]
        APP[Laravel 8 Application]
        AUTH[Auth Middleware]
        CTRL[Controllers]
        MODEL[Eloquent ORM]
    end
    
    subgraph "Data Layer"
        DB[(MySQL Database<br/>las_db)]
        STORAGE[File Storage<br/>switch_state/<br/>switch_timer/]
        LOG[Activity Logs]
    end
    
    subgraph "Hardware Layer"
        MODULE[Hardware Modules]
        RELAY[Switch Relays]
        LIGHTS[Physical Lights]
    end
    
    ADMIN --> WEB
    USER --> WEB
    WEB --> APP
    APP --> AUTH
    AUTH --> CTRL
    CTRL --> MODEL
    MODEL --> DB
    MODEL --> LOG
    CTRL --> STORAGE
    STORAGE -.File Polling.-> MODULE
    MODULE --> RELAY
    RELAY --> LIGHTS
    MODULE -.Heart Beat.-> DB
```

### Component Breakdown

#### Web Application Layer
- **Laravel 8 Framework** - MVC architecture
- **Blade Templates** - Server-side rendering
- **Session Management** - Database-backed sessions
- **Middleware** - Authentication and authorization

#### Data Persistence Layer
- **MySQL Database** - Structured data storage
- **File Storage** - Switch state and timer files
- **Activity Logs** - Spatie Activity Log package

#### Hardware Integration Layer
- **Module Communication** - File-based communication
- **Heart Beat Mechanism** - 2-minute status updates
- **Relay Control** - Physical switch activation

---

## Core Features

### 1. 💡 Switch Management

**Capabilities:**
- Create, read, update, delete (CRUD) lighting switches
- Assign switches to hardware modules and relay numbers
- Group switches by panel names
- Real-time state management (ON/OFF)

**User Interface:**
- DataTables-powered listing with server-side processing
- Inline switch controls (lightbulb icons)
- Modal forms for create/edit/view operations
- Bulk operations (toggle all)

### 2. ⏰ Timer Scheduling

**Capabilities:**
- Set ON time for automatic switch activation
- Set OFF time for automatic switch deactivation
- Send timer configurations to hardware modules
- File-based timer storage (`switch_timer/` directory)

**File Format:**
```
{module_id}_{relay_no}
Content: HH:MM:SS,HH:MM:SS
Example: 14:30:00,22:00:00  (ON at 2:30 PM, OFF at 10:00 PM)
```

### 3. 🔄 Real-time Control

**ON/OFF Control:**
- Immediate state changes via web interface
- File-based command transmission (`switch_state/` directory)
- Database state synchronization
- Activity log recording

**File Format:**
```
{module_id}_{relay_no}
Content: 1 (ON) or 0 (OFF)
```

### 4. 💓 Heart Beat Monitoring

**Status Tracking:**
- Hardware modules update `heart_beat` timestamp
- System checks if last update < 2 minutes ago
- Online/Offline status indicators
- Visual heart beat icons (pulse = online, static = offline)

**Status Determination:**
```php
$fiveMinutes = 60 * 2; // 2 minutes in seconds
if (($heart_beat_date + $fiveMinutes) >= $server_time) {
    // Online
} else {
    // Offline
}
```

### 5. 👥 User Management

**User Roles:**

| Role | Access Level |
|------|--------------|
| **Admin** | Full CRUD on switches, users, settings |
| **User** | View switches, control switches only |

**Authentication:**
- Custom authentication (not Laravel Auth)
- Session-based login
- Middleware protection (`isLoggedIn`, `alreadyLoggedIn`)
- User account management

### 6. 📊 Activity Logging

**Logged Actions:**
- Switch create/update/delete
- User create/update/delete
- State changes (ON/OFF)
- Timer updates
- Settings modifications

**Implementation:**
- Spatie Activity Log package
- Tracks causer (user who performed action)
- Logs only changed attributes (`$logOnlyDirty`)
- Separate log names per model

---

## Data Flow

### Switch Control Flow

```mermaid
flowchart LR
    USER[User Clicks<br/>Switch Button] --> REQ[AJAX Request<br/>ONSwitch/OFFSwitch]
    REQ --> CTRL[LASSwitchController]
    CTRL --> DB[Update Database<br/>switch_state = 1/0]
    CTRL --> FILE[Create File<br/>/switch_state/{module}_{relay}]
    FILE --> HW[Hardware Module<br/>Polls File]
    HW --> RELAY[Activate Relay]
    RELAY --> LIGHT[Light ON/OFF]
    HW --> UPDATE[Update Heart Beat<br/>in Database]
    CTRL --> RESP[JSON Response]
    RESP --> UI[Update UI]
```

### Timer Scheduling Flow

```mermaid
flowchart LR
    ADMIN[Admin Sets<br/>Timer] --> FORM[Timer Form<br/>ON: 14:30<br/>OFF: 22:00]
    FORM --> SAVE[Save to Database]
    SAVE --> SEND[Click Send Button]
    SEND --> CTRL[SENDSwitch]
    CTRL --> FILE[Create File<br/>/switch_timer/{module}_{relay}]
    FILE --> HW[Hardware Module<br/>Polls File]
    HW --> EXEC[Execute Schedule<br/>at Set Times]
    EXEC --> RELAY[Trigger Relay]
```

---

## Database Structure

### Core Tables

1. **las_switch_tb** - Switch definitions
2. **user_tb** - User accounts
3. **web_page_settings** - Interface customization
4. **activity_log** - Audit trail
5. **sessions** - User sessions
6. **las_panel_tb** - Panel information (reference)

---

## Technology Choices

### Why Laravel 8?

- **Mature Framework** - Stable, well-documented
- **Eloquent ORM** - Elegant database interactions
- **Blade Templating** - Clean view separation
- **Middleware** - Built-in auth protection
- **Package Ecosystem** - Rich third-party libraries

### Why File-Based Hardware Communication?

- **Simplicity** - No complex networking protocols
- **Reliability** - File system is robust
- **Polling Model** - Hardware reads at own pace
- **Debugging** - Easy to inspect file contents

### Why DataTables?

- **Performance** - Server-side processing for large datasets
- **Features** - Search, sort, paginate out-of-the-box
- **UX** - Familiar, professional interface
- **Integration** - Laravel package available (yajra)

---

## Security Considerations

### Authentication
- Session-based authentication
- Password hashing (Laravel's Hash facade)
- Middleware route protection
- Automatic session timeout (120 minutes)

### Authorization
- Role-based access control (Admin vs User)
- User type checked in controllers
- Different views based on user type

### Audit Trail
- All modifications logged via Spatie Activity Log
- Causer ID tracked for accountability
- Timestamps for all records

---

## Deployment Architecture

### Typical Setup

```
[Web Server] Apache/Nginx
    ↓
[PHP Application] Laravel 8
    ↓
[Database] MySQL (las_db)
    ↓
[File System] /storage/app/switch_state, /storage/app/switch_timer
    ↓
[Hardware Modules] Poll files, update database
    ↓
[Relay Boards] Physical switch control
```

### Requirements

- **Web Server:** Apache 2.4+ or Nginx 1.15+
- **PHP:** 7.3 - 8.0
- **Database:** MySQL 5.7+ or 8.0+
- **Storage:** Local file system accessible by web server and hardware modules
- **Network:** Connectivity between web server and hardware modules

---

## Next Steps

- [System Requirements](system-requirements.md) - Detailed technical requirements
- [Installation Guide](installation.md) - Step-by-step setup instructions
- [Architecture Deep Dive](architecture.md) - Code organization details
