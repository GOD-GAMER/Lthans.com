# Images Directory

This directory should contain images for your FiveM server website.

## Recommended Images

Add the following images to enhance your website:

### Required Images
- `server-preview.jpg` - Main server preview image (1200x600px recommended)
- `logo.png` - Server logo (square format, 200x200px)
- `favicon.ico` - Website favicon (16x16px, 32x32px, 48x48px)

### Optional Images
- `gallery/` - Server screenshots and gallery images
- `staff/` - Staff member photos
- `features/` - Feature highlight images
- `backgrounds/` - Additional background images

### Image Guidelines

1. **Optimization**: Compress images for web to reduce loading times
2. **Formats**: Use WebP when possible, fallback to JPG/PNG
3. **Responsive**: Provide different sizes for different screen resolutions
4. **Alt Text**: Always add descriptive alt text in HTML

### Example Usage

```html
<!-- In index.html, update the about section image -->
<div class="about-image">
    <img src="images/server-preview.jpg" alt="LtHans FiveM Server Preview" loading="lazy">
</div>

<!-- Add favicon to head section -->
<link rel="icon" type="image/x-icon" href="images/favicon.ico">
```

### File Naming Convention

Use descriptive, lowercase filenames with hyphens:
- `server-preview.jpg`
- `staff-team.jpg`
- `feature-custom-cars.jpg`
- `background-city.jpg`

Remember to update the corresponding HTML and CSS files when adding new images.