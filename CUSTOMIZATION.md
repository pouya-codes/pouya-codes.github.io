# 🎨 Customization Quick Reference

## 📝 What to Update First

### 1. Personal Information (index.html)

**Line 35:** Your name
```html
<h1 class="hero-title">Hi, I'm <span class="highlight">Your Name Here</span></h1>
```

**Line 36:** Your title
```html
<p class="hero-subtitle">Your Job Title | Your Skills</p>
```

**Lines 43-51:** Social media links
```html
<a href="https://github.com/your-username" target="_blank">
<a href="https://linkedin.com/in/your-profile" target="_blank">
<a href="mailto:your-email@example.com">
```

### 2. About Section (Lines 66-89)

Update the paragraphs with your own story and experience.

### 3. Skills Section (Lines 94-149)

Add or remove skills based on your expertise:
```html
<span class="skill-tag">YourSkill</span>
```

### 4. Projects Section (Lines 154-226)

Replace with your own projects:
- Project title
- Description
- Tags (technologies used)
- GitHub link

### 5. Contact Section (Lines 231-268)

**Line 242:** Update email
```html
<a href="mailto:your-email@example.com">your-email@example.com</a>
```

---

## 🎨 Color Customization (style.css)

**Lines 8-20:** Change theme colors
```css
:root {
    --primary-color: #6366f1;      /* Your color */
    --secondary-color: #8b5cf6;    /* Your color */
    --accent-color: #ec4899;       /* Your color */
}
```

**Popular Color Schemes:**

**Blue & Purple (Default)**
```css
--primary-color: #6366f1;
--secondary-color: #8b5cf6;
```

**Green & Teal**
```css
--primary-color: #10b981;
--secondary-color: #14b8a6;
```

**Orange & Red**
```css
--primary-color: #f97316;
--secondary-color: #ef4444;
```

**Pink & Purple**
```css
--primary-color: #ec4899;
--secondary-color: #a855f7;
```

---

## 📸 Adding Your Photo

Replace the placeholder icon in `index.html` (around line 54):

**Before:**
```html
<div class="image-placeholder">
    <i class="fas fa-user-circle"></i>
</div>
```

**After:**
```html
<div class="image-placeholder">
    <img src="your-photo.jpg" alt="Your Name" 
         style="width: 100%; height: 100%; object-fit: cover; border-radius: 50%;">
</div>
```

---

## 🔤 Font Customization

In `style.css`, find line 25:
```css
font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
```

**Options:**

**Modern Sans-Serif:**
```css
font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
```

**With Google Fonts (add to HTML head first):**
```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
```
```css
font-family: 'Inter', sans-serif;
```

---

## 🎬 Animation Adjustments

**Speed up/slow down animations (style.css):**

Line 11:
```css
--transition: all 0.3s ease;  /* Change 0.3s to your preference */
```

**Disable animations:**
```css
* {
    animation: none !important;
    transition: none !important;
}
```

---

## 📱 Adding New Sections

**Template for new section:**
```html
<section id="new-section" class="new-section">
    <div class="container">
        <h2 class="section-title">Section Title</h2>
        <div class="section-content">
            <!-- Your content here -->
        </div>
    </div>
</section>
```

**Add to navigation:**
```html
<li class="nav-item"><a href="#new-section" class="nav-link">New Section</a></li>
```

---

## 🏷️ Font Awesome Icons

Browse icons at: [fontawesome.com/icons](https://fontawesome.com/icons)

**Usage:**
```html
<i class="fas fa-icon-name"></i>  <!-- Solid -->
<i class="fab fa-icon-name"></i>  <!-- Brands -->
<i class="far fa-icon-name"></i>  <!-- Regular -->
```

**Common icons:**
- `fa-github` - GitHub logo
- `fa-linkedin` - LinkedIn logo
- `fa-envelope` - Email
- `fa-code` - Code
- `fa-rocket` - Rocket
- `fa-star` - Star

---

## 🔍 SEO Optimization

**Add to `<head>` in index.html:**

```html
<!-- Basic SEO -->
<meta name="description" content="Your portfolio description (150-160 chars)">
<meta name="keywords" content="your, keywords, here">
<meta name="author" content="Your Name">

<!-- Open Graph / Facebook -->
<meta property="og:type" content="website">
<meta property="og:url" content="https://yourusername.github.io/">
<meta property="og:title" content="Your Name - Portfolio">
<meta property="og:description" content="Your description">
<meta property="og:image" content="https://yourusername.github.io/preview-image.jpg">

<!-- Twitter -->
<meta property="twitter:card" content="summary_large_image">
<meta property="twitter:url" content="https://yourusername.github.io/">
<meta property="twitter:title" content="Your Name - Portfolio">
<meta property="twitter:description" content="Your description">
<meta property="twitter:image" content="https://yourusername.github.io/preview-image.jpg">
```

---

## 🎯 Quick Checklist

- [ ] Update name and title
- [ ] Change email address (3 places)
- [ ] Update social media links
- [ ] Add your bio
- [ ] Update skills list
- [ ] Add your projects
- [ ] Add your photo
- [ ] Change colors (optional)
- [ ] Add favicon
- [ ] Test on mobile
- [ ] Test all links
- [ ] Update meta tags for SEO

---

## 💡 Testing Locally

Open `index.html` directly in browser, or use:

```bash
# Python 3
python3 -m http.server 8000

# Then visit: http://localhost:8000
```

---

**Happy Customizing!** 🎨
