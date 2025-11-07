# 💡 Lighting Automation System Documentation

Welcome to the **Lighting Automation System (LAS)** documentation. This comprehensive guide is designed to help developers understand, maintain, and enhance the Laravel-based lighting control application.

## 🎯 Purpose

This documentation was created as part of a **turnover project** to provide complete technical knowledge transfer to new development teams. It covers everything from system architecture to detailed implementation guides.

## ✨ System Overview

The Lighting Automation System is a web-based application that provides centralized control and management of lighting switches across facilities. Built on Laravel 8, it offers:

- **Real-time switch control** - Turn lights ON/OFF remotely
- **Automated scheduling** - Set ON/OFF timers for switches
- **Status monitoring** - Track switch status with heart beat monitoring
- **User management** - Admin and regular user roles
- **Activity logging** - Complete audit trail of all operations
- **Web customization** - Branded interface with custom logos

---

## 🔑 Key Features

| Feature | Description |
|---------|-------------|
| **Switch Management** | Create, update, and delete lighting switches |
| **Remote Control** | Control switches via web interface |
| **Timer Scheduling** | Set automated ON/OFF times |
| **Heart Beat Monitoring** | Real-time status (offline after 2 minutes) |
| **Batch Operations** | Toggle all switches at once |
| **User Roles** | Admin (full access) and User (view/control only) |
| **Activity Logging** | Audit trail using Spatie Activity Log |
| **Custom Branding** | Upload logos and customize interface |
| **DataTables** | Server-side processing for large datasets |
| **Excel Export** | Export switch data to Excel |

---

## 🏗️ Technology Stack

**Backend:**
- Laravel 8 (PHP 7.3+/8.0+)
- MySQL database (`las_db`)
- Blade templating engine

**Key Packages:**
- **consoletvs/charts** - Chart visualization
- **maatwebsite/excel** - Excel operations
- **yajra/laravel-datatables-oracle** - DataTables
- **spatie/laravel-activitylog** - Activity logging

**Frontend:**
- HTML/CSS/JavaScript
- Bootstrap (implied from typical Laravel 8 setups)
- jQuery (for DataTables)
- RemixIcon (icon library)

---

## 📊 System Architecture

```mermaid
flowchart TB
    subgraph "User Interface"
        WEB[Web Browser]
    end
    
    subgraph "Laravel Application"
        AUTH[Authentication Layer]
        CTRL[Controllers]
        MODEL[Eloquent Models]
        VIEW[Blade Views]
    end
    
    subgraph "Data Layer"
        DB[(MySQL Database)]
        FILES[File Storage]
    end
    
    subgraph "Hardware Layer"
        MODULES[Hardware Modules]
        RELAYS[Switch Relays]
    end
    
    WEB --> AUTH
    AUTH --> CTRL
    CTRL --> MODEL
    MODEL --> DB
    CTRL --> VIEW
    VIEW --> WEB
    CTRL --> FILES
    FILES -.-> MODULES
    MODULES --> RELAYS
```

---

## 📚 Documentation Structure

### Getting Started
- [Overview](overview.md) - Detailed system architecture
- [System Requirements](system-requirements.md) - Hardware and software requirements
- [Installation Guide](installation.md) - Step-by-step installation

### System Architecture
- [Application Structure](architecture.md) - Code organization
- [Technology Stack](technology-stack.md) - Frameworks and libraries
- [Data Flow](data-flow.md) - Request/response flows

### Core Modules
- [Switch Management](modules/switch-management.md) - Switch CRUD operations
- [User Account Management](modules/user-account-management.md) - User management
- [User List Management](modules/user-list-management.md) - User administration

### User Management
- [User Accounts](user-management.md) - User roles and permissions
- [Authentication](authentication.md) - Login and session management

### Database
- [Database Schema](database-schema.md) - Table structures
- [Models](models.md) - Eloquent model details

### Configuration
- [Configuration Overview](configuration.md) - Configuration guide
- [Environment Setup](configuration/environment.md) - Environment variables
- [Email Configuration](configuration/email.md) - Email settings
- [Configuration Files](configuration/config-files.md) - Laravel config files

### Web Interface
- [Web Page Settings](web-settings.md) - Interface customization
- [Custom Branding](branding.md) - Logo and branding

### Maintenance
- [Troubleshooting](maintenance/troubleshooting.md) - Common issues
- [Known Issues](maintenance/known-issues.md) - Known limitations

### Appendices
- [Glossary](appendices/glossary.md) - Technical terms
- [Developer Notes](appendices/developer-notes.md) - Implementation insights

---

## 🚀 Quick Start

```bash
# Clone the documentation
git clone <repo-url>

# Install dependencies
pip install -r requirements.txt

# Run documentation server
mkdocs serve

# Visit http://localhost:8000
```

---

## 👥 User Roles

| Role | Permissions |
|------|-------------|
| **Admin** | Full access: manage switches, users, and settings |
| **User** | Limited access: view switches, control switches only |

---

## 📞 Support

For questions or issues:

1. Check the [Troubleshooting Guide](maintenance/troubleshooting.md)
2. Review the [Known Issues](maintenance/known-issues.md)
3. Consult the [Developer Notes](appendices/developer-notes.md)
4. Contact the development team

---

## 📝 License

This documentation is part of the Lighting Automation System turnover project.

**Documentation Version:** 1.0  
**Last Updated:** November 2024  
**Maintained by:** DEC Corporation
