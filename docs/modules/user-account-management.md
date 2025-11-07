# 👤 User Account Management

User Account Management handles individual user account operations including password management and profile updates.

## Overview

**Controller:** `LASUserAccountController.php`  
**Model:** `UserAccountModel.php`  
**Table:** `user_tb`

**Features:**
- View own account details
- Update own profile
- Change password
- Activity logging

## Database Schema

**Table:** `user_tb`

| Column | Type | Description |
|--------|------|-------------|
| `user_id` | INT (PK) | Auto-increment |
| `user_name` | TEXT | Login username (unique) |
| `user_real_name` | TEXT | Display name |
| `user_password` | TEXT | Hashed password (bcrypt) |
| `user_type` | VARCHAR(100) | 'Admin' or 'User' |
| `created_at` | TEXT | Creation timestamp |
| `created_by_user_idx` | INT | Creator user ID |
| `updated_at` | TEXT | Update timestamp |
| `modified_by_user_idx` | INT | Modifier user ID |

## Update Own Account

**Route:** `POST /user_account_post`

**Method:** `user_account_post()`

**Fields:**
- Real Name (required)
- Username (required, unique excluding current)
- Password (optional, min 6, max 20 chars)

**Validation:**

```php
// If password provided
[
    'user_real_name' => 'required|unique:user_tb,user_real_name,{userID},user_id',
    'user_name' => 'required|unique:user_tb,user_name,{userID},user_id',
    'user_password' => 'required|min:6|max:20'
]

// If password not provided
[
    'user_real_name' => 'required|unique:user_tb,user_real_name,{userID},user_id',
    'user_name' => 'required|unique:user_tb,user_name,{userID},user_id'
]
```

## Password Handling

**Conditional Update:**
```php
// Only update password if provided
if($request->user_password != '') { 
    $UserList->user_password = Hash::make($request->user_password); 
}
```

**Security:**
- Passwords hashed using Laravel's `Hash::make()` (bcrypt)
- Never stored in plain text
- Minimum 6 characters required
- Maximum 20 characters

## Implementation

```php
public function user_account_post(Request $request) {
    // Validate based on whether password is provided
    if($request->user_password != '') {
        $request->validate([
            'user_real_name' => 'required|unique:user_tb,user_real_name,'.$request->userID.',user_id',
            'user_name' => 'required|unique:user_tb,user_name,'.$request->userID.',user_id',
            'user_password' => 'required|min:6|max:20'
        ]);
    } else {
        $request->validate([
            'user_real_name' => 'required|unique:user_tb,user_real_name,'.$request->userID.',user_id',
            'user_name' => 'required|unique:user_tb,user_name,'.$request->userID.',user_id'
        ]);
    }
    
    // Update user
    $UserList = UserAccountModel::find($request->userID);
    $UserList->user_real_name = $request->user_real_name;
    $UserList->user_name = $request->user_name;
    
    // Conditionally update password
    if($request->user_password != '') {
        $UserList->user_password = Hash::make($request->user_password);
    }
    
    $result = $UserList->update();
    
    return response()->json(['success' => 'Account Updated!']);
}
```

## Activity Logging

**Model Configuration:**
```php
class UserAccountModel extends Model {
    use LogsActivity;
    
    protected static $logName = 'User Details';
    protected static $logOnlyDirty = true;
    
    protected static $logAttributes = [
        'user_real_name',
        'user_name',
        'user_password',  // Logged as hash
        'user_type'
    ];
}
```

**Logged Events:**
- Account updated
- Password changed (hash logged, not plain text)
- Profile changes

## User Interface

**Access:** All authenticated users can update their own account

**Form Fields:**
- Real Name input
- Username input
- Password input (optional)
- Submit button

## Best Practices

### Password Management
- Require strong passwords in production
- Change default passwords immediately
- Don't reuse passwords
- Update password periodically

### Username Guidelines
- Use unique, identifiable usernames
- Avoid spaces in usernames
- Use consistent naming convention

## Troubleshooting

### Cannot Update Account

**Symptoms:** Validation errors on update

**Checks:**
1. Username not already taken by another user
2. Real name not already taken
3. Password meets requirements (if provided)

**Solution:** Ensure unique validation excludes current user

### Password Not Updating

**Symptoms:** Password unchanged after update

**Cause:** Empty password field submitted

**Solution:** Ensure password field has value if intending to change

## Next Steps

- [User List Management](user-list-management.md)
- [Authentication](../authentication.md)
- [Switch Management](switch-management.md)
