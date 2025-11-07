# 🌐 Web Page Settings

The Lighting Automation System provides administrative controls to customize the web interface appearance, including the application title, logo, and logo dimensions. These settings are managed through the `web_page_settings` table and controlled via the `LASWebpageController`.

---

## 📋 Overview

**Controller:** `LASWebpageController.php`  
**Model:** `WebPageSettingsModel.php`  
**Table:** `web_page_settings`  
**Access:** Admin users only

**Customizable Elements:**
- Navigation header title
- Logo image
- Header navigation logo width
- Login page logo width
- Default vs. Custom settings

---

## 🗃️ Database Structure

### web_page_settings Table

| Column | Type | Default | Description |
|--------|------|---------|-------------|
| default_web_settings | INT | 1 | 1=default (DEC logo), 0=custom |
| navigation_header_title | VARCHAR(255) | "Lighting Automation System" | Application title |
| image_logo | LONGBLOB | DEC logo (base64) | Logo image data |
| header_navigation_width | DOUBLE | 70 | Logo width in nav (pixels) |
| login_page_logo_width | DOUBLE | 100 | Logo width on login (pixels) |
| created_at | DATETIME | NULL | Creation timestamp |
| created_by_user_idx | INT | NULL | Creator user ID |
| updated_at | DATETIME | NULL | Last update timestamp |
| modified_by_user_idx | INT | NULL | Last modifier user ID |

**Important:** This is a **single-row table** - only one settings record exists.

---

## ⚙️ Settings Management

### Fetch Current Settings

**API Endpoint:** `GET /web_settings_info`

**Controller Method:**
```php
public function web_settings_info(Request $request)
{
    $data = WebPageSettingsModel::first();
    return response()->json($data);
}
```

**Response Example:**
```json
{
    "default_web_settings": 0,
    "navigation_header_title": "Building Lighting Control",
    "image_logo": "iVBORw0KGgoAAAANSUhEU...",
    "header_navigation_width": 80,
    "login_page_logo_width": 120,
    "created_at": "2024-11-07 10:00:00",
    "created_by_user_idx": 1,
    "updated_at": "2024-11-07 15:30:00",
    "modified_by_user_idx": 1
}
```

### Update Settings

**API Endpoint:** `POST /update_web_navigation_header_title_settings_post`

**Request Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| default_web_settings | checkbox | No | If checked="on", resets to default |
| navigation_header_title | string | Yes* | Application title |
| image_logo | file | No | Logo image file (JPG/PNG) |
| header_navigation_width | number | Yes* | Nav logo width (pixels) |
| login_page_logo_width | number | Yes* | Login logo width (pixels) |

\* Required when `default_web_settings` is not checked

**Validation Rules:**
```php
'image_logo' => 'image|mimes:jpg,png,jpeg|max:10048',  // Max 10MB
'navigation_header_title' => 'required',
'header_navigation_width' => 'required',
'login_page_logo_width' => 'required',
```

---

## 🎨 Customization Options

### Option 1: Use Default Settings

**What Happens:**
- Resets to DEC branding
- Title: "Lighting Automation System"
- Logo: DEC company logo (hardcoded base64)
- Header width: 70px
- Login width: 100px
- `default_web_settings` = 1

**Form Action:**
```html
<form method="POST" action="/update_web_navigation_header_title_settings_post">
    @csrf
    <input type="checkbox" name="default_web_settings" checked>
    Use Default Settings
    <button type="submit">Save</button>
</form>
```

**Controller Logic:**
```php
if ($request->default_web_settings == 'on') {
    $WebPageSettings = WebPageSettingsModel::first();
    $WebPageSettings->default_web_settings = 1;
    $WebPageSettings->navigation_header_title = 'Lighting Automation System';
    $WebPageSettings->header_navigation_width = '70';
    $WebPageSettings->login_page_logo_width = '100';
    $WebPageSettings->image_logo = "iVBORw0KGgoAAAA...";  // DEC logo base64
    $WebPageSettings->update();
}
```

### Option 2: Upload Custom Logo

**What Happens:**
- Uploads new logo image
- Sets custom title and widths
- Image stored as base64 LONGBLOB
- `default_web_settings` = 0

**Form Example:**
```html
<form method="POST" action="/update_web_navigation_header_title_settings_post" 
      enctype="multipart/form-data">
    @csrf
    
    <label>Application Title:</label>
    <input type="text" name="navigation_header_title" 
           value="Building Lighting Control" required>
    
    <label>Upload Logo:</label>
    <input type="file" name="image_logo" accept="image/jpeg,image/png">
    
    <label>Header Logo Width (px):</label>
    <input type="number" name="header_navigation_width" value="80" required>
    
    <label>Login Logo Width (px):</label>
    <input type="number" name="login_page_logo_width" value="120" required>
    
    <button type="submit">Save Custom Settings</button>
</form>
```

**Controller Logic:**
```php
if ($request->hasFile('image_logo')) {
    // Get uploaded file
    $path = $request->file('image_logo')->getRealPath();
    $logo = file_get_contents($path);
    $image_blob = base64_encode($logo);
    
    // Update settings
    $WebPageSettings = WebPageSettingsModel::first();
    $WebPageSettings->default_web_settings = 0;
    $WebPageSettings->navigation_header_title = $request->navigation_header_title;
    $WebPageSettings->header_navigation_width = $request->header_navigation_width;
    $WebPageSettings->login_page_logo_width = $request->login_page_logo_width;
    $WebPageSettings->image_logo = $image_blob;
    $WebPageSettings->modified_by_user_idx = Session::get('loginID');
    $WebPageSettings->update();
}
```

### Option 3: Update Title/Widths Only

**What Happens:**
- Updates title and widths
- Keeps existing logo (default DEC logo used if not set)
- `default_web_settings` = 0

**Controller Logic:**
```php
// No file uploaded
$WebPageSettings = WebPageSettingsModel::first();
$WebPageSettings->default_web_settings = 0;
$WebPageSettings->navigation_header_title = $request->navigation_header_title;
$WebPageSettings->header_navigation_width = $request->header_navigation_width;
$WebPageSettings->login_page_logo_width = $request->login_page_logo_width;
$WebPageSettings->image_logo = "iVBORw0KGgoAAAA...";  // Default DEC logo
$WebPageSettings->update();
```

---

## 🖼️ Logo Requirements

### Supported Formats
- **JPEG** (.jpg, .jpeg)
- **PNG** (.png)

### File Size
- **Maximum:** 10MB (10,048 KB)

### Recommended Dimensions
- **Width:** 200-300 pixels
- **Height:** 50-80 pixels
- **Aspect Ratio:** Wide/horizontal orientation

### Image Processing

**Upload Flow:**
1. File uploaded via `multipart/form-data` form
2. File validation (mime type, size)
3. File saved temporarily to `storage/app/public/files/`
4. File content read and converted to base64
5. Base64 string stored in `image_logo` LONGBLOB column
6. Temporary file can be deleted

**Storage Code:**
```php
$path = 'files/';
$file = $request->file('image_logo');
$file_name = time() . '_' . $file->getClientOriginalName();

// Save to storage/app/public/files/
$upload = $file->storeAs($path, $file_name, 'public');

// Read file content
$path = $request->file('image_logo')->getRealPath();
$logo = file_get_contents($path);

// Convert to base64
$image_blob = base64_encode($logo);

// Store in database
$WebPageSettings->image_logo = $image_blob;
```

---

## 🎭 Displaying Settings in Views

### Retrieve Settings

**In Controller:**
```php
public function index()
{
    $WebPageSettingsdata = WebPageSettingsModel::first();
    return view('dashboard', compact('WebPageSettingsdata'));
}
```

### Display in Blade Template

**Navigation Header:**
```blade
@if($WebPageSettingsdata)
    {{-- Custom title --}}
    <title>{{ $WebPageSettingsdata->navigation_header_title }}</title>
    
    {{-- Custom logo --}}
    <img src="data:image/png;base64,{{ $WebPageSettingsdata->image_logo }}" 
         width="{{ $WebPageSettingsdata->header_navigation_width }}" 
         alt="Logo">
@else
    {{-- Fallback defaults --}}
    <title>Lighting Automation System</title>
    <img src="{{ asset('images/default-logo.png') }}" width="70" alt="Logo">
@endif
```

**Login Page:**
```blade
@php
    $settings = App\Models\WebPageSettingsModel::first();
@endphp

@if($settings && $settings->image_logo)
    <img src="data:image/png;base64,{{ $settings->image_logo }}" 
         width="{{ $settings->login_page_logo_width ?? 100 }}" 
         alt="Logo">
@else
    <img src="{{ asset('images/default-logo.png') }}" width="100" alt="Logo">
@endif
```

---

## 🔄 Complete Update Flow

```mermaid
flowchart TD
    Start([Admin Clicks Web Settings]) --> Form[Display Settings Form]
    Form --> LoadCurrent[Load Current Settings]
    LoadCurrent --> Display[Display: Title, Logo, Widths]
    
    Display --> UserAction{User Action?}
    
    UserAction -->|Check Default| ResetDefault[Set default_web_settings = on]
    UserAction -->|Upload Logo| UploadFile[Select Image File]
    UserAction -->|Update Title/Widths| ModifyFields[Change Text Fields]
    
    ResetDefault --> Submit[Submit Form]
    UploadFile --> Submit
    ModifyFields --> Submit
    
    Submit --> Validate{Validation}
    
    Validate -->|Fail| Error[Display Error Message]
    Validate -->|Pass| CheckDefault{default_web_settings?}
    
    CheckDefault -->|on| SetDefaults[Set Default Values]
    CheckDefault -->|off| CheckFile{File Uploaded?}
    
    CheckFile -->|Yes| ProcessFile[Read & Base64 Encode]
    CheckFile -->|No| UseExisting[Keep Existing Logo]
    
    ProcessFile --> SaveCustom[Save Custom Settings]
    UseExisting --> SaveCustom
    SetDefaults --> SaveDB[Update Database]
    SaveCustom --> SaveDB
    
    SaveDB --> Success[Return Success JSON]
    Error --> Form
    Success --> End([Settings Updated])
    
    style Start fill:#e1f5ff
    style End fill:#e8f5e9
    style Error fill:#ffebee
    style Success fill:#c8e6c9
```

---

## 🛠️ Implementation Example

### Admin Settings Page

**Route:**
```php
Route::middleware(['authCheck'])->group(function() {
    Route::get('/web-settings', [LASWebpageController::class, 'web_settings_page']);
    Route::get('/web_settings_info', [LASWebpageController::class, 'web_settings_info']);
    Route::post('/update_web_navigation_header_title_settings_post', 
        [LASWebpageController::class, 'update_web_navigation_header_title_settings_post']);
});
```

**View: resources/views/admin/web-settings.blade.php**
```blade
@extends('layouts.app')

@section('content')
<div class="container">
    <h1>Web Page Settings</h1>
    
    <form method="POST" action="/update_web_navigation_header_title_settings_post" 
          enctype="multipart/form-data" id="settingsForm">
        @csrf
        
        <!-- Default Settings Checkbox -->
        <div class="form-group">
            <input type="checkbox" name="default_web_settings" id="default_settings">
            <label for="default_settings">Use Default Settings (DEC Branding)</label>
        </div>
        
        <!-- Custom Settings Fields -->
        <div id="customFields">
            <div class="form-group">
                <label>Application Title:</label>
                <input type="text" name="navigation_header_title" 
                       class="form-control" id="title" required>
            </div>
            
            <div class="form-group">
                <label>Logo Image:</label>
                <input type="file" name="image_logo" 
                       class="form-control" accept="image/jpeg,image/png">
                <small>Max 10MB, JPG/PNG only</small>
            </div>
            
            <div class="form-group">
                <label>Header Logo Width (px):</label>
                <input type="number" name="header_navigation_width" 
                       class="form-control" id="header_width" required>
            </div>
            
            <div class="form-group">
                <label>Login Logo Width (px):</label>
                <input type="number" name="login_page_logo_width" 
                       class="form-control" id="login_width" required>
            </div>
        </div>
        
        <button type="submit" class="btn btn-primary">Save Settings</button>
    </form>
    
    <!-- Current Logo Preview -->
    <div class="mt-4">
        <h3>Current Logo:</h3>
        <img id="current_logo" src="" alt="Current Logo">
    </div>
</div>

<script>
$(document).ready(function() {
    // Load current settings
    $.get('/web_settings_info', function(data) {
        $('#title').val(data.navigation_header_title);
        $('#header_width').val(data.header_navigation_width);
        $('#login_width').val(data.login_page_logo_width);
        $('#current_logo').attr('src', 'data:image/png;base64,' + data.image_logo);
        
        if (data.default_web_settings == 1) {
            $('#default_settings').prop('checked', true);
            $('#customFields').hide();
        }
    });
    
    // Toggle custom fields
    $('#default_settings').change(function() {
        if ($(this).is(':checked')) {
            $('#customFields').hide();
            $('#customFields').find('input').removeAttr('required');
        } else {
            $('#customFields').show();
            $('#customFields').find('input[type="text"], input[type="number"]').attr('required', 'required');
        }
    });
    
    // Submit form
    $('#settingsForm').submit(function(e) {
        e.preventDefault();
        
        var formData = new FormData(this);
        
        $.ajax({
            url: $(this).attr('action'),
            type: 'POST',
            data: formData,
            processData: false,
            contentType: false,
            success: function(response) {
                alert('Settings updated successfully!');
                location.reload();
            },
            error: function(xhr) {
                alert('Error: ' + xhr.responseText);
            }
        });
    });
});
</script>
@endsection
```

---

## 🔒 Security Considerations

### Access Control

**Middleware Protection:**
```php
// Only authenticated users can access
Route::middleware(['authCheck'])->group(function() {
    Route::get('/web-settings', [LASWebpageController::class, 'web_settings_page']);
});
```

**Admin-Only Access:**
```blade
@if($data->user_type == 'Admin')
    <a href="/web-settings">Web Settings</a>
@endif
```

### File Upload Security

**Validation:**
```php
// Validate file type and size
'image_logo' => 'image|mimes:jpg,png,jpeg|max:10048',
```

**Storage Location:**
```php
// Store in secure location
$file->storeAs('files/', $filename, 'public');
```

**MIME Type Check:**
```php
$mimeType = $file->getMimeType();
if (!in_array($mimeType, ['image/jpeg', 'image/png'])) {
    return response()->json(['error' => 'Invalid file type'], 400);
}
```

---

## 📝 Best Practices

### 1. Always Provide Fallbacks

```blade
@if($settings && $settings->navigation_header_title)
    <title>{{ $settings->navigation_header_title }}</title>
@else
    <title>Lighting Automation System</title>
@endif
```

### 2. Validate Image Dimensions

```php
list($width, $height) = getimagesize($request->file('image_logo')->getRealPath());

if ($width > 500 || $height > 200) {
    return response()->json(['error' => 'Image too large. Max 500x200px'], 400);
}
```

### 3. Optimize Image Size

```php
// Consider compressing images before storage
$image = Image::make($request->file('image_logo'))
              ->resize(300, null, function ($constraint) {
                  $constraint->aspectRatio();
              })
              ->encode('png', 80);
              
$image_blob = base64_encode($image);
```

### 4. Cache Settings

```php
// Cache settings to reduce database queries
$settings = Cache::remember('web_settings', 3600, function() {
    return WebPageSettingsModel::first();
});
```

---

## 🔗 Related Documentation

- **[Custom Branding](branding.md)** - Advanced branding customization
- **[Configuration](configuration.md)** - Application configuration
- **[Models](models.md)** - WebPageSettingsModel details
- **[Architecture](architecture.md)** - System design

---

**Last Updated:** 2024-11-07  
**Document Version:** 1.0  
**Maintainer:** DEC Corporation
