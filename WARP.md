# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Overview

This is a **MkDocs-based documentation repository** for the Lighting Automation System (LAS). The documentation is created as part of a **turnover process** to help new development teams understand, maintain, and enhance the Laravel 8-based lighting control application.

## Source Code Location

The documented Laravel application is located at:
```
~/Documents/DEC/lighting_automation-main 2/
```

This documentation repository should reference that codebase when providing code examples and technical details.

## Common Commands

### Development
```bash
# Install dependencies
pip install -r requirements.txt

# Run local development server (auto-reloads on changes)
mkdocs serve

# Access at http://localhost:8000
```

### Building
```bash
# Build static site to site/ directory
mkdocs build

# Build and check for broken links
mkdocs build --strict
```

### Testing
```bash
# Validate YAML configuration
python -c "import yaml; yaml.safe_load(open('mkdocs.yml'))"

# Check for broken internal links (requires mkdocs build first)
mkdocs build --strict
```

## Documentation Architecture

### Content Structure
- **index.md** - Landing page with system overview and feature highlights
- **overview.md** - Detailed system architecture and business objectives
- **modules/** - Core module documentation (Switch, User Account, User List management)
- **configuration/** - Environment setup, email, config files
- **maintenance/** - Troubleshooting and known issues
- **appendices/** - Glossary and developer notes

### Mermaid Diagrams
This project uses Mermaid for flow diagrams. The Mermaid library is loaded via CDN and initialized through pymdownx.superfences.

**Important conventions:**
- Use `flowchart TB` (top-to-bottom) or `flowchart LR` (left-to-right) for process flows
- Use subgraphs for logical grouping of related components
- Use dotted lines (`-. context .-`) for annotations
- Apply the `note` class to annotation nodes for consistent styling
- Keep diagrams focused on high-level flows rather than implementation details

## Key Concepts & Domain Terms

### LAS-Specific Terms
- **LAS** - Lighting Automation System (the system being documented)
- **Switch** - Lighting switch/relay controlled by the system
- **Panel** - Physical panel containing switches
- **Module ID** - Identifier for hardware module controlling switches
- **Relay No** - Physical relay number on the module
- **Heart Beat** - Status update timestamp from switch (offline after 2 minutes)
- **Switch State** - ON (1) or OFF (0) state of the switch
- **Switch Timer** - Scheduled ON/OFF times for automated control

### Laravel/Technical Terms
- **Blade** - Laravel's templating engine
- **Eloquent** - Laravel's ORM (Object-Relational Mapping)
- **Migration** - Database schema version control
- **Middleware** - Request filtering (authentication, authorization)
- **DataTables** - JavaScript library for interactive tables (server-side processing)
- **Artisan** - Laravel's command-line tool

## Technology Stack

### Documentation Framework
- **MkDocs** (>=1.5.0) with Material theme
- **mkdocs-material** (>=9.5.0) for theme and UI components
- **pymdown-extensions** (>=10.7.0) for enhanced markdown (admonitions, code highlighting, superfences)

### Features Enabled
- Navigation tabs, sections, expand, indexes, and top-level navigation
- Code annotations, copy buttons, and syntax highlighting
- Mermaid diagram support via custom fence formatting
- Admonitions and collapsible details
- Search with suggestions and highlighting

### LAS Application Stack (Being Documented)

**Backend:**
- **Laravel 8** (PHP 7.3+ / 8.0+)
- **MySQL** database (`las_db`)
- **Blade templates** for frontend rendering
- **Laravel Mix** for asset compilation

**Key Packages:**
- **consoletvs/charts** - Chart visualization for monitoring
- **maatwebsite/excel** - Excel import/export functionality
- **yajra/laravel-datatables-oracle** - Server-side DataTables processing
- **spatie/laravel-activitylog** - Activity logging for audit trail

**Infrastructure:**
- Apache/Nginx web server
- MySQL 5.7+ / 8.0+
- PHP 7.3+ / 8.0+
- Hardware modules/relays for switch control

## ReadTheDocs Configuration

The project is configured for ReadTheDocs deployment via `.readthedocs.yaml`:
- Python 3.11 on Ubuntu 22.04
- Automatically builds from `mkdocs.yml`
- Installs dependencies from `requirements.txt`

## Writing Guidelines

### Content Principles
1. **Turnover focus** - Write for developers inheriting the project
2. **Code examples** - Reference actual files from the Laravel codebase
3. **Clear architecture** - Explain how components interact
4. **Practical guidance** - Include troubleshooting and maintenance info
5. **Assume Laravel knowledge** - Readers should have basic Laravel experience

### Markdown Conventions
- Use emoji prefixes for section headers (e.g., 💡, 🔑, ✅, 🔐, ⚙️)
- Use tables for technical comparisons and feature matrices
- Use admonitions for important notes, warnings, and tips
- Use Mermaid for architecture diagrams and data flows
- Keep paragraphs concise and scannable

### Code Blocks
When referencing code from the Laravel application:
```php
// Reference actual file paths
// File: app/Http/Controllers/LASSwitchController.php
public function switch() {
    // ...
}
```

### Document Organization
- Start with high-level overview and purpose
- Provide table of contents for long documents
- Use horizontal rules (`---`) to separate major sections
- Include "Next Steps" or "Related Documentation" sections where appropriate

## Development Workflow

### Adding New Documentation
1. Create markdown file in appropriate `docs/` subdirectory
2. Add entry to `nav:` section in `mkdocs.yml`
3. Test locally with `mkdocs serve`
4. Verify Mermaid diagrams render correctly
5. Check internal links work properly

### Modifying Existing Content
1. Always preserve emoji prefixes and heading structure
2. Maintain consistent table formatting
3. Test Mermaid diagram changes in browser before committing
4. Update cross-references if page structure changes

## Important Notes

- **No backend code** - This is a static documentation site for the Laravel application
- **Reference actual code** - When documenting features, reference the actual source files
- **Turnover context** - This is documentation for knowledge transfer to new developers
- **Mermaid rendering** - Requires JavaScript enabled; diagrams won't render in plain markdown viewers
- **Laravel 8 context** - All examples should be Laravel 8 compatible
- **Database name** - The production database is `las_db`

## Documentation TODO

Priority areas to document:
1. ✅ Initial structure setup (completed)
2. Installation and system requirements
3. Database schema and model relationships
4. Core module documentation (Switch, User Account, User List management)
5. Web interface settings and branding
6. User management and authentication
7. Configuration and customization
8. Troubleshooting guide
9. Developer notes with code insights

## Reference Materials

When documenting the LAS application, refer to:
- `routes/web.php` - All route definitions
- `app/Http/Controllers/` - Controller logic
- `app/Models/` - Eloquent models
- `database/migrations/` - Database schema
- `composer.json` - Dependency list
- `.env` - Configuration variables
- Hardware module documentation (if available)

## Key Controllers

- `LASSwitchController` - Switch management and control operations
- `LASUserAccountController` - User account management
- `LASUserListController` - User list operations
- `LASWebpageController` - Web interface settings and branding
- `UserAuthController` - Authentication

## Key Models

- `SwitchModel` - Lighting switches (`las_switch_tb` table)
- `User` - System users
- `UserAccountModel` - User account details (`user_tb` table)
- `WebPageSettingsModel` - Web interface customization (`web_page_settings` table)

## Key Features

- **Switch Control** - ON/OFF control of lighting switches
- **Timer Control** - Scheduled ON/OFF times for switches
- **Heart Beat Monitoring** - Real-time status monitoring (2-minute timeout)
- **User Management** - Admin and regular user roles
- **Activity Logging** - Audit trail using Spatie Activity Log
- **Web Customization** - Logo and branding settings
- **DataTables** - Server-side processing for switch lists
