# Lighting Automation System Documentation

MkDocs-based documentation for the Lighting Automation System (LAS).

## Purpose

This documentation was created as part of a **turnover process** to help new development teams understand, maintain, and enhance the Laravel 8-based Lighting Automation application located at:

```
~/Documents/DEC/lighting_automation-main 2/
```

## Quick Start

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Run development server:**
   ```bash
   mkdocs serve
   ```

3. **View documentation:**
   Open http://localhost:8000 in your browser

## What's Included

### Documentation Structure
The documentation is organized into the following sections:

1. **Getting Started** - Overview, requirements, and installation
2. **System Architecture** - Technical design and data flow
3. **Core Modules** - Switch, User Account, and User List management
4. **User Management** - Authentication and user accounts
5. **Database** - Schema and models
6. **Configuration** - Environment setup and customization
7. **Web Interface** - Web page settings and branding
8. **Maintenance** - Troubleshooting and known issues
9. **Appendices** - Glossary and developer notes

## Technology Stack

### Documentation Framework
- **MkDocs** with Material theme
- **Mermaid** for diagrams
- **Python 3.11+**

### LAS Application Stack (Being Documented)
- **Laravel 8** (PHP 7.3+ / 8.0+)
- **MySQL** database (`las_db`)
- **Blade templates** for frontend rendering
- **Laravel Mix** for asset compilation

**Key Packages:**
- **consoletvs/charts** - Chart visualization
- **maatwebsite/excel** - Excel import/export functionality
- **yajra/laravel-datatables-oracle** - Server-side DataTables processing
- **spatie/laravel-activitylog** - Activity logging for audit trail

## Building the Docs

```bash
# Build static site
mkdocs build

# Build with strict link checking
mkdocs build --strict
```

Output will be in the `site/` directory.

## Source Code Analysis

The Lighting Automation System has the following structure:

### Key Controllers
- `LASSwitchController` - Switch management and control
- `LASUserAccountController` - User account management
- `LASUserListController` - User list operations
- `LASWebpageController` - Web interface settings
- `UserAuthController` - Authentication

### Key Models
- `SwitchModel` - Lighting switches
- `User` - System users
- `UserAccountModel` - User account details
- `WebPageSettingsModel` - Web interface customization

### Database
- Database name: `las_db`
- Migration files defining schema
- Focus on switch control and user management

## Contributing

When adding documentation:

1. Create markdown files in appropriate `docs/` subdirectories
2. Update `mkdocs.yml` navigation
3. Test locally with `mkdocs serve`
4. Follow the conventions in `WARP.md`

## Support

For questions about the Lighting Automation System or this documentation, refer to:
- The documentation itself
- Laravel codebase at `~/Documents/DEC/lighting_automation-main 2/`
- `WARP.md` for AI-assisted documentation guidance
