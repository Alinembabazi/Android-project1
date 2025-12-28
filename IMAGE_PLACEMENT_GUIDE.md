# Image Placement Guide for Spares Shop UI

## Overview
This guide explains where to place images for the Spares Shop mobile application UI.

## Image Directory Location
All images should be placed in:
```
app/src/main/res/drawable/
```

## Category Images (8 images required)

### Location in Code
The category images are loaded in `MainActivity.java` in the `setupCategories()` method.

### Required Images

1. **Body Parts** (`category_body_parts.png` or `.jpg`)
   - **Description**: Red car bumper
   - **Size**: Recommended 160x160dp (320x320px for xhdpi)
   - **Usage**: Displayed in horizontal scrollable categories section

2. **Side mirror** (`category_side_mirror.png` or `.jpg`)
   - **Description**: Car side mirror
   - **Size**: Recommended 160x160dp (320x320px for xhdpi)
   - **Usage**: Displayed in horizontal scrollable categories section

3. **Brakes** (`category_brakes.png` or `.jpg`)
   - **Description**: Red brake disc with caliper
   - **Size**: Recommended 160x160dp (320x320px for xhdpi)
   - **Usage**: Displayed in horizontal scrollable categories section

4. **Oils & F** (`category_oils_f.png` or `.jpg`)
   - **Description**: Yellow bottle (motor oil)
   - **Size**: Recommended 160x160dp (320x320px for xhdpi)
   - **Usage**: Displayed in horizontal scrollable categories section

5. **Lights** (`category_lights.png` or `.jpg`)
   - **Description**: Car headlight
   - **Size**: Recommended 160x160dp (320x320px for xhdpi)
   - **Usage**: Displayed in horizontal scrollable categories section

6. **AC Parts** (`category_ac_parts.png` or `.jpg`)
   - **Description**: Car AC control knob
   - **Size**: Recommended 160x160dp (320x320px for xhdpi)
   - **Usage**: Displayed in horizontal scrollable categories section

7. **Suspension** (`category_suspension.png` or `.jpg`)
   - **Description**: Two blue shock absorbers
   - **Size**: Recommended 160x160dp (320x320px for xhdpi)
   - **Usage**: Displayed in horizontal scrollable categories section

8. **Filter** (`category_filter.png` or `.jpg`)
   - **Description**: Black rectangular object (air filter)
   - **Size**: Recommended 160x160dp (320x320px for xhdpi)
   - **Usage**: Displayed in horizontal scrollable categories section

### How to Add Category Images

1. Place your image files in `app/src/main/res/drawable/`
2. Name them exactly as shown above (e.g., `category_body_parts.png`)
3. Open `MainActivity.java`
4. In the `setupCategories()` method, uncomment and update the image loading code:

```java
// Replace this TODO section:
// categoryImage.setImageResource(R.drawable.category_body_parts);

// With actual code for each category:
switch (i) {
    case 0: // Body Parts
        categoryImage.setImageResource(R.drawable.category_body_parts);
        break;
    case 1: // Side mirror
        categoryImage.setImageResource(R.drawable.category_side_mirror);
        break;
    case 2: // Brakes
        categoryImage.setImageResource(R.drawable.category_brakes);
        break;
    case 3: // Oils & F
        categoryImage.setImageResource(R.drawable.category_oils_f);
        break;
    case 4: // Lights
        categoryImage.setImageResource(R.drawable.category_lights);
        break;
    case 5: // AC Parts
        categoryImage.setImageResource(R.drawable.category_ac_parts);
        break;
    case 6: // Suspension
        categoryImage.setImageResource(R.drawable.category_suspension);
        break;
    case 7: // Filter
        categoryImage.setImageResource(R.drawable.category_filter);
        break;
}
```

---

## Brand Images (4 images required)

### Location in Code
The brand images are loaded in `MainActivity.java` in the `setupBrands()` method.

### Required Images

1. **BLAUPUNKT** (`brand_blaupunkt.png` or `.jpg`)
   - **Description**: Logo + car stereo head unit + two speakers
   - **Size**: Recommended width match_parent, height 240dp (480px for xhdpi)
   - **Usage**: Displayed in brand card grid (top-left)

2. **Infinity** (`brand_infinity.png` or `.jpg`)
   - **Description**: Logo + two car speakers + small amplifier
   - **Size**: Recommended width match_parent, height 240dp (480px for xhdpi)
   - **Usage**: Displayed in brand card grid (top-right)

3. **Pioneer** (`brand_pioneer.png` or `.jpg`)
   - **Description**: Logo + car stereo head unit + audio components
   - **Size**: Recommended width match_parent, height 240dp (480px for xhdpi)
   - **Usage**: Displayed in brand card grid (bottom-left)

4. **SONY** (`brand_sony.png` or `.jpg`)
   - **Description**: Logo + car stereo head unit + two speakers
   - **Size**: Recommended width match_parent, height 240dp (480px for xhdpi)
   - **Usage**: Displayed in brand card grid (bottom-right)

### How to Add Brand Images

1. Place your image files in `app/src/main/res/drawable/`
2. Name them exactly as shown above (e.g., `brand_blaupunkt.png`)
3. Open `MainActivity.java`
4. In the `setupBrands()` method, uncomment and update the image loading code:

```java
// Replace this TODO section:
// brandLogo.setImageResource(R.drawable.brand_blaupunkt);

// With actual code for each brand:
switch (i) {
    case 0: // BLAUPUNKT
        brandLogo.setImageResource(R.drawable.brand_blaupunkt);
        break;
    case 1: // Infinity
        brandLogo.setImageResource(R.drawable.brand_infinity);
        break;
    case 2: // Pioneer
        brandLogo.setImageResource(R.drawable.brand_pioneer);
        break;
    case 3: // SONY
        brandLogo.setImageResource(R.drawable.brand_sony);
        break;
}
```

---

## Image Format Recommendations

### Supported Formats
- **PNG** (recommended for images with transparency)
- **JPEG/JPG** (recommended for photos)
- **WebP** (recommended for smaller file sizes)

### Image Density Support
For best quality across all devices, provide images in multiple densities:

- **mdpi**: 1x (baseline)
- **hdpi**: 1.5x
- **xhdpi**: 2x (recommended minimum)
- **xxhdpi**: 3x
- **xxxhdpi**: 4x

### Directory Structure (Optional - for multiple densities)
```
app/src/main/res/
  ├── drawable-mdpi/
  ├── drawable-hdpi/
  ├── drawable-xhdpi/
  ├── drawable-xxhdpi/
  └── drawable-xxxhdpi/
```

**Note**: If you place images directly in `drawable/`, Android will scale them automatically. For production apps, it's better to provide multiple densities.

---

## Quick Start Checklist

- [ ] Create/obtain 8 category images
- [ ] Create/obtain 4 brand images
- [ ] Place all images in `app/src/main/res/drawable/`
- [ ] Name images according to the naming convention above
- [ ] Update `MainActivity.java` to load images (uncomment and modify the TODO sections)
- [ ] Test the app to verify images display correctly

---

## Current Implementation Status

✅ **Layout Structure**: Complete
✅ **UI Components**: Complete
✅ **Resource Files**: Complete (colors, strings, drawables)
✅ **MainActivity Setup**: Complete (with TODO comments for images)
⏳ **Images**: **YOU NEED TO ADD THESE**

The UI is fully implemented and ready. You just need to:
1. Add the image files to the drawable folder
2. Uncomment and update the image loading code in `MainActivity.java`

---

## Troubleshooting

### Images not showing?
1. Check that image names match exactly (case-sensitive)
2. Verify images are in `app/src/main/res/drawable/`
3. Check that `setImageResource()` calls use correct resource IDs
4. Rebuild the project (Build > Rebuild Project)
5. Clean the project (Build > Clean Project)

### Images look blurry?
- Provide higher resolution images
- Use multiple density folders (hdpi, xhdpi, xxhdpi, etc.)

### Out of memory errors?
- Optimize image sizes
- Use WebP format for better compression
- Consider using image loading libraries (Glide, Coil) for better memory management

---

## Additional Notes

- The category images are displayed in a horizontal scrollable view
- The brand images are displayed in a 2x2 grid
- All images use `centerCrop` or `fitCenter` scale type for proper display
- The layout is responsive and will adapt to different screen sizes

