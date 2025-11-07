# 🎨 Custom Branding

This guide provides comprehensive information on customizing the Lighting Automation System's visual identity to match your organization's branding requirements.

---

## 📋 Overview

The Lighting Automation System supports full branding customization through:
- Custom logo upload
- Application title configuration
- Logo sizing controls
- Default DEC branding option

**Management:** Admin users via Web Page Settings  
**Implementation:** `web_page_settings` database table + Blade templates

---

## 🖼️ Logo Customization

### Supported Logo Formats

| Format | Extension | Recommended |
|--------|-----------|-------------|
| PNG | .png | ✅ Yes (supports transparency) |
| JPEG | .jpg, .jpeg | ✅ Yes |
| GIF | .gif | ❌ Not supported |
| SVG | .svg | ❌ Not supported |

### Logo Specifications

**File Size:**
- Maximum: 10MB (10,048 KB)
- Recommended: < 500KB for faster loading

**Dimensions:**
- Recommended Width: 200-300px
- Recommended Height: 50-80px
- Aspect Ratio: Wide/horizontal (3:1 to 5:1)
- Minimum Width: 100px
- Maximum Width: 500px

**Design Guidelines:**
- Use transparent background (PNG) for professional look
- Ensure logo works on both light backgrounds (login) and dark backgrounds (navigation)
- Keep design simple - complex logos may not scale well
- Test logo visibility at different sizes

### Logo Display Locations

1. **Navigation Header** (Top of every page)
   - Displayed at: `header_navigation_width` pixels
   - Default: 70px
   - Recommended: 60-100px

2. **Login Page** (Authentication screen)
   - Displayed at: `login_page_logo_width` pixels
   - Default: 100px
   - Recommended: 100-150px

---

## 📝 Title Customization

### Application Title

**Field:** `navigation_header_title`  
**Max Length:** 255 characters  
**Display Location:** Browser title bar, navigation header

**Examples:**
```
"Lighting Automation System" (default)
"Building Lighting Control"
"Smart Lighting - Main Campus"
"Facility Lights Management"
```

**Best Practices:**
- Keep it concise (3-5 words ideal)
- Include organization/building name if applicable
- Avoid special characters
- Consider SEO if public-facing

---

## 🎭 Branding Presets

### Default Branding (DEC)

**What's Included:**
- DEC company logo (base64 encoded)
- Title: "Lighting Automation System"
- Header logo width: 70px
- Login logo width: 100px

**When to Use:**
- Initial installation
- DEC-deployed systems
- Want to revert to original branding

**Activation:**
```
Check "Use Default Settings" in Web Settings page
```

### Custom Branding

**What's Required:**
- Your organization's logo file (PNG/JPG)
- Desired application title
- Logo width preferences

**When to Use:**
- White-label deployments
- Organization-specific installations
- Customer-facing systems

**Activation:**
```
Upload custom logo + configure title/widths in Web Settings page
```

---

## 🛠️ Implementation Guide

### Step 1: Prepare Logo File

**Requirements Checklist:**
- ✅ File format: PNG or JPEG
- ✅ File size: < 10MB (preferably < 500KB)
- ✅ Dimensions: 200-300px wide, 50-80px tall
- ✅ Transparent background (PNG recommended)
- ✅ High resolution (2x for retina displays)

**Tools for Logo Preparation:**
- Adobe Photoshop / Illustrator
- GIMP (free)
- Canva (online)
- Figma (online)

**Sample Logo Creation:**
```bash
# Using ImageMagick to resize logo
convert original-logo.png -resize 250x70 -background none -extent 250x70 logo.png

# Optimize file size
optipng -o7 logo.png
```

### Step 2: Access Web Settings

**Navigation:**
```
1. Login as Admin user
2. Navigate to: Settings → Web Page Settings
   (or direct URL: /web-settings)
```

**Access Requirements:**
- User type: Admin
- Authenticated session
- `authCheck` middleware pass

### Step 3: Upload Custom Branding

**Form Fields:**

| Field | Value Example | Required |
|-------|---------------|----------|
| Use Default Settings | ☐ Unchecked | - |
| Application Title | "Building Lighting Control" | Yes |
| Logo Image | [Upload File] logo.png | Optional* |
| Header Logo Width | 80 | Yes |
| Login Logo Width | 120 | Yes |

\* If not uploaded, DEC default logo is used

**Upload Process:**
```
1. Uncheck "Use Default Settings"
2. Enter custom title
3. Click "Choose File" and select logo
4. Enter header width (recommended: 70-100px)
5. Enter login width (recommended: 100-150px)
6. Click "Save Settings"
7. Wait for confirmation message
8. Refresh page to see changes
```

### Step 4: Verify Branding

**Verification Checklist:**
- ✅ Logo appears in navigation header
- ✅ Logo appears on login page
- ✅ Logo is properly sized (not stretched/pixelated)
- ✅ Title appears in browser tab
- ✅ Title appears in navigation header (if displayed)
- ✅ Logo is visible on both light/dark backgrounds

**Test on Multiple Devices:**
- Desktop browser
- Tablet
- Mobile phone
- Different browsers (Chrome, Firefox, Safari, Edge)

---

## 🎨 Brand Style Guidelines

### Color Scheme Considerations

**Navigation Header Background:**
- Default: Dark blue/navy (#1e3a8a or similar)
- Logo should be visible on dark backgrounds
- Consider white/light-colored logos

**Login Page Background:**
- Default: Light/white (#ffffff)
- Logo should be visible on light backgrounds
- Consider dark-colored or outlined logos

**Recommendation:** Use PNG with transparency + dark logo design

### Typography Matching

**Application Title Font:**
- Uses system default font stack
- Cannot be customized via Web Settings
- To customize: Edit CSS in theme files

**Logo Text:**
- Should be readable at small sizes
- Avoid thin/delicate fonts in logo
- Test legibility at 70px width

---

## 📊 Brand Assets Management

### Logo Version Control

**Recommended Approach:**
```
logos/
├── original/
│   └── company-logo-master.png (high-res)
├── web/
│   ├── logo-navbar.png (250x70)
│   └── logo-login.png (300x90)
└── backup/
    └── previous-logo-YYYYMMDD.png
```

### Logo Backup Strategy

**Before Changing Logo:**
```sql
-- Backup current logo
SELECT image_logo 
INTO OUTFILE '/backup/current-logo.txt'
FROM web_page_settings;
```

**Restore Previous Logo:**
```sql
-- Restore from backup (via admin UI recommended)
-- Or manually update database (advanced)
```

---

## 🔄 Branding Update Process

### Standard Update Workflow

```mermaid
flowchart TD
    Start([Need to Update Branding]) --> Prepare[Prepare Logo File]
    Prepare --> Specs{Meets Specs?}
    
    Specs -->|No| Resize[Resize/Optimize Logo]
    Specs -->|Yes| Login[Login as Admin]
    Resize --> Login
    
    Login --> Navigate[Go to Web Settings]
    Navigate --> Backup[Screenshot Current Branding]
    Backup --> Upload[Upload New Logo]
    
    Upload --> Configure[Configure Title & Widths]
    Configure --> Save[Save Settings]
    
    Save --> Test{Test Display}
    Test -->|Issues| Adjust[Adjust Widths]
    Test -->|Good| Document[Document Changes]
    
    Adjust --> Save
    Document --> End([Branding Updated])
    
    style Start fill:#e1f5ff
    style End fill:#e8f5e9
```

### Rollback Procedure

**If New Branding Has Issues:**

1. **Option A: Revert to Default**
   ```
   1. Go to Web Settings
   2. Check "Use Default Settings"
   3. Save
   ```

2. **Option B: Re-upload Previous Logo**
   ```
   1. Go to Web Settings
   2. Upload backup logo file
   3. Restore previous title/widths
   4. Save
   ```

3. **Option C: Database Restore** (Advanced)
   ```sql
   -- Restore from backup
   UPDATE web_page_settings 
   SET image_logo = (SELECT image_logo FROM web_page_settings_backup)
   WHERE id = 1;
   ```

---

## 🔒 Security & Best Practices

### File Upload Security

**Validation:**
```php
// Server-side validation
$request->validate([
    'image_logo' => 'image|mimes:jpg,png,jpeg|max:10048'
]);

// Additional checks
$mimeType = $request->file('image_logo')->getMimeType();
if (!in_array($mimeType, ['image/jpeg', 'image/png'])) {
    throw new ValidationException('Invalid file type');
}
```

**Storage Security:**
- Logo stored as base64 in database (not as file)
- Temporary upload file deleted after processing
- CSRF protection on upload form
- Admin-only access to upload functionality

### Brand Consistency

**Maintain Consistency:**
- Use same logo across all company systems
- Keep aspect ratio consistent
- Use same color scheme
- Document branding standards

**Logo Usage Guidelines:**
```
✅ DO:
- Use official company logo
- Maintain aspect ratio
- Use appropriate file format
- Test on multiple devices

❌ DON'T:
- Stretch or distort logo
- Use low-resolution images
- Mix different logo versions
- Ignore brand guidelines
```

---

## 🛠️ Troubleshooting

### Issue: Logo Not Displaying

**Possible Causes:**
1. Image too large (> 10MB)
2. Invalid file format
3. Upload failed
4. Cache issue

**Solutions:**
```bash
# 1. Check file size
ls -lh logo.png

# 2. Verify file format
file logo.png  # Should show: PNG image data

# 3. Clear browser cache
Ctrl+Shift+R (Windows/Linux)
Cmd+Shift+R (Mac)

# 4. Clear Laravel cache
php artisan cache:clear
php artisan view:clear
```

### Issue: Logo Appears Distorted

**Cause:** Incorrect width setting or non-proportional logo

**Solution:**
```
1. Check logo aspect ratio
2. Adjust header_navigation_width
3. Adjust login_page_logo_width
4. Try different values (70-100 for header, 100-150 for login)
```

### Issue: Logo Too Small/Large

**Solution:**
```
Navigation Header:
- Too small? Increase header_navigation_width (try 80-100)
- Too large? Decrease header_navigation_width (try 50-70)

Login Page:
- Too small? Increase login_page_logo_width (try 120-150)
- Too large? Decrease login_page_logo_width (try 80-100)
```

### Issue: Logo Not Visible on Dark Background

**Cause:** Dark logo on dark navbar background

**Solution:**
```
1. Use PNG with transparency
2. Create light-colored version of logo
3. Add white outline/drop shadow
4. Use logo with white text/elements
```

---

## 📖 Examples

### Example 1: Corporate Branding

**Scenario:** Large corporation deploying system

**Settings:**
```
Title: "Acme Corporation - Lighting Control"
Logo: acme-logo-white.png (transparent background)
Header Width: 90px
Login Width: 130px
```

### Example 2: Building-Specific Branding

**Scenario:** Multi-building facility

**Settings:**
```
Title: "North Campus - Building A Lights"
Logo: building-a-logo.png
Header Width: 75px
Login Width: 110px
```

### Example 3: White-Label Deployment

**Scenario:** System integrator deploying for client

**Settings:**
```
Title: "Client Name - Lighting System"
Logo: client-logo.png
Header Width: 85px
Login Width: 125px
```

---

## 🔗 Related Documentation

- **[Web Page Settings](web-settings.md)** - Detailed settings documentation
- **[Configuration](configuration.md)** - Application configuration
- **[Models](models.md)** - WebPageSettingsModel
- **[User Management](user-management.md)** - Admin user access

---

**Last Updated:** 2024-11-07  
**Document Version:** 1.0  
**Maintainer:** DEC Corporation
