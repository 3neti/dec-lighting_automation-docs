# 💡 Switch Management

The Switch Management module provides comprehensive control over lighting switches including CRUD operations, real-time control, timer scheduling, and monitoring.

## Overview

**Controller:** `LASSwitchController.php`  
**Model:** `SwitchModel.php`  
**Table:** `las_switch_tb`

**Key Features:**
- Switch CRUD operations
- Real-time ON/OFF control  
- Timer scheduling
- Batch operations
- Heart beat monitoring
- Activity logging

## CRUD Operations

### Create Switch

**Route:** `POST /create_switch_post`

**Fields:**
- Switch Name (required, unique)
- ON Time (optional, HH:MM)
- OFF Time (optional, HH:MM)
- Module ID (required, numeric)
- Relay # (required, numeric)
- Panel Name (required)

### Update Switch

**Route:** `POST /update_switch_post`

Updates all switch attributes. Activity log records only changed fields.

### Delete Switch

**Route:** `POST /delete_switch_confirmed`

Hard delete with activity logging.

## Switch Control

### Turn ON/OFF

**Routes:**
- `POST /ONSwitch` - Turn switch ON (state = 1)
- `POST /OFFSwitch` - Turn switch OFF (state = 2)

**Process:**
1. Update database `switch_state`
2. Create file: `storage/app/switch_state/{module_id}_{relay_no}`
3. Hardware polls file and activates relay

### Timer Scheduling

**Route:** `POST /SENDSwitch`

**File Format:**
```
storage/app/switch_timer/{module_id}_{relay_no}
Content: HH:MM:SS,HH:MM:SS (ON time, OFF time)
Example: 14:30:00,22:00:00
```

## Batch Operations

**Routes:**
- `POST /toggle_all_state` - Turn all switches ON/OFF
- `POST /toggle_all_send` - Send all timer configs

## Heart Beat Monitoring

**Status Logic:**
- Last update < 2 minutes: **Online** (green pulse icon)
- Last update ≥ 2 minutes: **Offline** (red heart icon)

Hardware modules update `heart_beat` timestamp every 30 seconds.

## DataTables Integration

**Route:** `POST /switch_list` (Admin) or `POST /switch_list_user` (User)

**Features:**
- Server-side processing
- Custom action buttons
- State icons (lightbulb)
- Heart beat status
- Role-based display

## Activity Logging

All operations logged via Spatie Activity Log:
- Switch created/updated/deleted
- State changes
- Records causer (user who performed action)
- Logs only changed attributes

## Next Steps

- [User Account Management](user-account-management.md)
- [Architecture](../architecture.md)
