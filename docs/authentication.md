# 🔐 Authentication

Custom session-based authentication system built on Laravel's session management.

## Overview

**Controller:** `UserAuthController.php`  
**Session Driver:** Database  
**Session Lifetime:** 120 minutes

**Key Features:**
- Custom authentication (not Laravel Auth)
- Session-based (no tokens)
- Password hashing with bcrypt
- Database-backed sessions

## Login Process

**Route:** `POST /login-user`

**Validation:**
- Username: required, 1-40 chars
- Password: required, 6-20 chars

**Flow:**
1. Validate input
2. Find user by username
3. Check password hash
4. Create session with `loginID`
5. Redirect to `/switch`

**Implementation:**
```php
public function loginUser(Request $request) {
    $request->validate([
        'user_name' => 'required|min:1|max:40',
        'InputPassword' => 'required|min:6|max:20'
    ]);
    
    $user = User::where('user_name', $request->user_name)->first();
    
    if ($user && Hash::check($request->InputPassword, $user->user_password)) {
        $request->session()->put('loginID', $user->user_id);
        return redirect('switch');
    }
    
    return back()->with('fail', 'Incorrect credentials');
}
```

## Session Management

**Session Key:** `loginID` = user_id

**Configuration:**
```ini
SESSION_DRIVER=database
SESSION_LIFETIME=120  # minutes
```

**Check Session:**
```php
if(Session::has('loginID')) {
    $user = User::find(Session::get('loginID'));
}
```

## Logout

**Route:** `GET /logout`

```php
public function logout() {
    if(Session::has('loginID')) {
        Session::pull('loginID');
        return redirect('/');
    }
}
```

## Middleware Protection

### AuthCheck (isLoggedIn)

Protects authenticated routes:

```php
if(!Session()->has('loginID')) {
    return redirect('/')->with('fail', "You Have to Login First");
}
```

### AlreadyLoggedIn

Prevents accessing login when logged in:

```php
if(Session()->has('loginID') && (url('/')==$request->url())) {
    return back();
}
```

## Password Security

**Algorithm:** bcrypt (Laravel default)

**Hashing:**
```php
Hash::make($password);  // Create hash
Hash::check($plain, $hash);  // Verify
```

## Session Expiration

- **Automatic:** 120 minutes of inactivity
- **Manual:** User logout
- **AJAX:** HTTP 440 response on expiration

## Security Best Practices

1. Use strong passwords (6+ chars currently)
2. Enable HTTPS in production
3. Regular password updates
4. Monitor active sessions
5. Implement rate limiting (recommended)

## Troubleshooting

### Cannot Login

Check:
1. Username spelling (case-sensitive)
2. Password correct
3. User exists in database
4. Password is hashed

### Session Expires Quickly

Solutions:
1. Increase `SESSION_LIFETIME` in .env
2. Check system clock sync
3. Verify session table writable

## Next Steps

- [User Management](user-management.md)
- [User List Management](modules/user-list-management.md)
