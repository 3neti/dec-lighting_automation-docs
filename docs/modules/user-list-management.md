# 👥 User List Management

User List Management provides administrative capabilities for managing all system users including creation, modification, and deletion.

## Overview

**Controller:** `LASUserListController.php`  
**Model:** `UserAccountModel.php`  
**View:** `resources/views/las/user.blade.php`  
**Table:** `user_tb`  
**Access:** Admin only

## Features

- View all users (DataTables)
- Create new users
- Update existing users
- Delete users
- Manage user roles (Admin/User)
- Activity logging

## User Listing

### DataTables Interface

**Route:** `POST /user_list`  
**Method:** `getUserList()`

**Table Columns:**
1. **#** - Row index
2. **Username** - Login name
3. **Real Name** - Display name
4. **User Type** - Admin or User
5. **Created At** - Creation timestamp
6. **Updated At** - Last update timestamp
7. **Action** - Edit/Delete buttons

**Implementation:**
```php
public function getUserList(Request $request) {
    if ($request->ajax()) {
        $data = UserAccountModel::select(
            'user_id',
            'user_name',
            'user_real_name',
            'user_type',
            'created_at',
            'updated_at'
        );
        
        return DataTables::of($data)
            ->addIndexColumn()
            ->addColumn('action', function($row) {
                return '<div class="action_table_menu_switch">
                    <a href="#" data-id="'.$row->user_id.'" id="editUser">Edit</a>
                    <a href="#" data-id="'.$row->user_id.'" id="deleteUser">Delete</a>
                </div>';
            })
            ->addColumn('created_at_dt_format', function($row) {
                return $row->created_at;
            })
            ->addColumn('updated_at_dt_format', function($row) {
                if($row->updated_at == "0000-00-00 00:00:00") {
                    return "0000-00-00 00:00:00";
                } else {
                    return $row->updated_at;
                }
            })
            ->rawColumns(['action', 'created_at_dt_format', 'updated_at_dt_format'])
            ->make(true);
    }
}
```

## CRUD Operations

### Create User

**Route:** `POST /create_user_post`  
**Method:** `create_user_post()`  
**Access:** Admin only

**Validation Rules:**
```php
[
    'user_real_name' => 'required|unique:user_tb,user_real_name',
    'user_name' => 'required|unique:user_tb,user_name',
    'user_password' => 'required|min:6|max:20',
    'user_type' => 'required'  // 'Admin' or 'User'
]
```

**Form Fields:**
- Real Name (required, unique)
- Username (required, unique)
- Password (required, 6-20 chars)
- User Type (required, dropdown)

**Implementation:**
```php
public function create_user_post(Request $request) {
    $request->validate([
        'user_real_name' => 'required|unique:user_tb,user_real_name',
        'user_name' => 'required|unique:user_tb,user_name',
        'user_password' => 'required|min:6|max:20',
        'user_type' => 'required'
    ]);
    
    $UserList = new UserAccountModel();
    $UserList->user_real_name = $request->user_real_name;
    $UserList->user_name = $request->user_name;
    $UserList->user_password = Hash::make($request->user_password);
    $UserList->user_type = $request->user_type;
    
    $result = $UserList->save();
    
    return response()->json(['success' => 'User Created!']);
}
```

**Password Handling:**
- Always hash password on creation
- Use `Hash::make()` for bcrypt hashing
- Never store plain text passwords

### Get User Info

**Route:** `POST /user_info`  
**Method:** `user_info()`

**Returns:**
```json
{
    "user_name": "jsmith",
    "user_real_name": "John Smith",
    "user_type": "Admin"
}
```

**Note:** Password is NOT returned for security

### Update User

**Route:** `POST /update_user_post`  
**Method:** `update_user_post()`  
**Access:** Admin only

**Validation:**
```php
// If password provided
[
    'user_real_name' => 'required|unique:user_tb,user_real_name,{userID},user_id',
    'user_name' => 'required|unique:user_tb,user_name,{userID},user_id',
    'user_password' => 'required|min:6|max:20',
    'user_type' => 'required'
]

// If password empty (no change)
[
    'user_real_name' => 'required|unique:user_tb,user_real_name,{userID},user_id',
    'user_name' => 'required|unique:user_tb,user_name,{userID},user_id',
    'user_type' => 'required'
]
```

**Implementation:**
```php
public function update_user_post(Request $request) {
    // Conditional validation
    if($request->user_password != '') {
        $request->validate([...]);  // With password
    } else {
        $request->validate([...]);  // Without password
    }
    
    $UserList = UserAccountModel::find($request->userID);
    $UserList->user_real_name = $request->user_real_name;
    $UserList->user_name = $request->user_name;
    
    // Only update password if provided
    if($request->user_password != '') {
        $UserList->user_password = Hash::make($request->user_password);
    }
    
    $UserList->user_type = $request->user_type;
    $result = $UserList->update();
    
    return response()->json(['success' => 'User Updated!']);
}
```

### Delete User

**Route:** `POST /delete_user_confirmed`  
**Method:** `delete_user_confirmed()`  
**Access:** Admin only

**Confirmation Required:** Modal dialog

**Implementation:**
```php
public function delete_user_confirmed(Request $request) {
    $userID = $request->userID;
    UserAccountModel::find($userID)->delete();
    return 'Deleted';
}
```

**Considerations:**
- Hard delete (no soft delete)
- Cannot delete currently logged-in user (UI prevents)
- Activity log records deletion

## User Roles

### Admin Role

**Capabilities:**
- Full CRUD on switches
- Full CRUD on users
- Manage web settings
- Access all features

### User Role

**Capabilities:**
- View switches
- Control switches (ON/OFF)
- View own account
- Update own account
- Cannot manage other users
- Cannot delete switches

**Role Check in Blade:**
```php
<?php if($data->user_type != "User") { ?>
    <!-- Admin-only UI elements -->
    <button>Create Switch</button>
<?php } ?>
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
        'user_password',  // Hash only
        'user_type'
    ];
    
    public function tapActivity(Activity $activity, string $eventName) {
        $activity->causer_id = Session::get('loginID');
    }
}
```

**Logged Events:**
- User created (with all attributes)
- User updated (only changed fields)
- User deleted
- Role changes

## Best Practices

### User Creation
- Use meaningful real names
- Create unique usernames
- Assign appropriate role (Admin vs User)
- Set strong initial passwords
- Instruct users to change password on first login

### Role Assignment
- Minimize number of admins
- Review admin access periodically
- Use User role for day-to-day operators
- Only grant Admin to trusted personnel

### User Management
- Disable rather than delete inactive users (requires code modification)
- Regularly audit user list
- Remove terminated users promptly

## Security Considerations

### Password Security
- Passwords hashed with bcrypt
- Never logged in plain text
- Minimum 6 characters enforced
- Recommend strong password policy

### Session Management
- Session timeout: 120 minutes
- Session stored in database
- Logout clears session completely

### Access Control
- Admin-only routes protected by middleware
- UI elements hidden based on role
- Server-side authorization enforced

## Troubleshooting

### Cannot Create User

**Symptoms:** Validation errors

**Checks:**
1. Username not already taken
2. Real name not already taken
3. Password meets requirements
4. User type selected

### Cannot Update User

**Symptoms:** Unique constraint violation

**Cause:** Username/real name taken by another user

**Solution:** Ensure unique validation excludes current user ID

### Password Not Changing

**Symptoms:** Password unchanged after update

**Cause:** Empty password field or validation failure

**Solution:** Verify password field has value and meets requirements

## User Interface

**Page:** `/user`  
**View:** `resources/views/las/user.blade.php`

**Components:**
- User DataTable
- Create User modal
- Edit User modal
- Delete confirmation dialog
- Success/error notifications

**JavaScript Features:**
- AJAX CRUD operations
- Form validation
- Modal handling
- DataTables refresh

## Next Steps

- [User Account Management](user-account-management.md)
- [Authentication](../authentication.md)
- [Switch Management](switch-management.md)
- [Database Schema](../database-schema.md)
