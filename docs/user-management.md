# 👥 User Management

Two-tier role-based access control (RBAC) with Admin and User roles.

## User Roles

### Admin Role

**Full System Access:**
- ✅ Switch CRUD + Control
- ✅ User CRUD
- ✅ Settings management
- ✅ All features

### User Role

**Limited Access:**
- ✅ View switches
- ✅ Control switches (ON/OFF only)
- ✅ Update own account
- ❌ No create/edit/delete
- ❌ No user management
- ❌ No settings access

## Database Structure

```sql
user_type VARCHAR(100)
-- Values: 'Admin' or 'User'
```

## Role Implementation

### In Views (Blade)

```php
<?php if($data->user_type != "User") { ?>
    <!-- Admin-only elements -->
    <button>Create Switch</button>
    <button>Edit</button>
    <button>Delete</button>
<?php } ?>
```

### In Controllers

**Current:** No explicit role checks (UI-enforced only)

**Recommended:**
```php
if($user->user_type != 'Admin') {
    return response()->json(['error' => 'Unauthorized'], 403);
}
```

## Session User Data

**Retrieve Current User:**
```php
$loginID = Session::get('loginID');
$user = User::find($loginID);

// Access:
$user->user_type  // 'Admin' or 'User'
$user->user_name
$user->user_real_name
```

## Access Control

### Navigation Menu

**Admin:**
- Switch Management ✅
- User Management ✅
- Settings ✅
- My Account ✅

**User:**
- Switch Management ✅ (limited)
- My Account ✅

### Route Protection

**Current:** All routes use `isLoggedIn` middleware

**Missing:** Role-specific middleware

**Recommendation:** Add `isAdmin` middleware for admin routes

## Activity Logging

All actions logged with user ID (causer):

```php
public function tapActivity(Activity $activity, string $eventName) {
    $activity->causer_id = Session::get('loginID');
}
```

## Security Considerations

**Strengths:**
- Password hashing
- Session-based auth
- Activity logging

**Weaknesses:**
- No server-side role checks
- UI-only access control
- No permission granularity

**Recommendations:**
1. Add role middleware
2. Server-side permission checks
3. Log authentication events
4. Audit logs regularly

## Common Tasks

**Promote to Admin:**
```sql
UPDATE user_tb SET user_type = 'Admin' WHERE user_id = 5;
```

**List All Admins:**
```sql
SELECT user_name, user_real_name FROM user_tb WHERE user_type = 'Admin';
```

**Count by Role:**
```sql
SELECT user_type, COUNT(*) FROM user_tb GROUP BY user_type;
```

## Best Practices

1. **Minimize admin accounts**
2. **Regular audits** of user roles
3. **Immediate revocation** for terminated users
4. **Strong password policy**
5. **Log review** monthly

## Troubleshooting

### No Admin Features Visible

Check:
```sql
SELECT user_type FROM user_tb WHERE user_id = 1;
```

Ensure `user_type = 'Admin'` (case-sensitive)

### Regular User Can Access Admin Routes

**Cause:** No server-side role checking

**Solution:** Implement role middleware

## Next Steps

- [Authentication](authentication.md)
- [User List Management](modules/user-list-management.md)
- [User Account Management](modules/user-account-management.md)
