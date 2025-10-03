# Adding a Favicon to Your Website

A favicon is the small icon that appears in browser tabs, bookmarks, and mobile home screens.

## Quick Method: Use an Emoji

Add this to your `<head>` section in `index.html`:

```html
<link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><text y=%22.9em%22 font-size=%2290%22>👨‍💻</text></svg>">
```

Replace `👨‍💻` with any emoji you like:
- 👨‍💻 Developer
- 🚀 Rocket
- 💻 Laptop
- 🎯 Target
- ⚡ Lightning
- 🌟 Star

## Professional Method: Create Custom Favicon

### Step 1: Create Your Icon
- Use [Canva](https://www.canva.com) or [Figma](https://www.figma.com)
- Create a square design (512x512px recommended)
- Keep it simple and recognizable
- Use your brand colors

### Step 2: Convert to Favicon
- Visit [Favicon.io](https://favicon.io/) or [RealFaviconGenerator](https://realfavicongenerator.net/)
- Upload your image
- Download the generated files

### Step 3: Add Files
Place these files in your website root:
- `favicon.ico` (for older browsers)
- `favicon-16x16.png`
- `favicon-32x32.png`
- `apple-touch-icon.png` (for iOS)

### Step 4: Update HTML
Add to `<head>` in `index.html`:

```html
<link rel="icon" type="image/x-icon" href="favicon.ico">
<link rel="icon" type="image/png" sizes="16x16" href="favicon-16x16.png">
<link rel="icon" type="image/png" sizes="32x32" href="favicon-32x32.png">
<link rel="apple-touch-icon" sizes="180x180" href="apple-touch-icon.png">
```

## Quick Icons from Your Initials

Use [Favicon.io Text Generator](https://favicon.io/favicon-generator/):
1. Enter your initials (e.g., "PA")
2. Choose colors matching your site theme
3. Download and add files

## Simple Design Ideas
- Your initials in a circle
- Your logo simplified
- A symbol representing your work
- Geometric shapes in your brand colors

## Testing Your Favicon
1. Clear browser cache (Ctrl+Shift+Delete)
2. Reload your page (Ctrl+F5)
3. Check browser tab for your icon

## Note for GitHub Pages
After adding favicon files:
```bash
git add favicon.ico *.png
git commit -m "Add favicon"
git push
```

Wait a few minutes for GitHub Pages to update.
