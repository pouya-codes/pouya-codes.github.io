# 🌟 Personal Portfolio Website

A modern, responsive personal portfolio website built with HTML, CSS, and JavaScript. Features smooth animations, interactive elements, and a clean design.

## ✨ Features

- 📱 Fully responsive design that works on all devices
- 🎨 Modern gradient design with smooth animations
- 🎯 Smooth scrolling navigation
- 💼 Portfolio/projects showcase
- 🛠️ Skills display with interactive tags
- 📧 Contact form with mailto integration
- ⚡ Fast loading and optimized performance
- 🎭 Custom cursor effect
- 📜 Scroll-to-top button
- ⌨️ Typing effect for hero subtitle

## 🚀 Quick Start

### View Locally

1. Clone or download this repository
2. Open `index.html` in your web browser
3. That's it! No build process required.

## 📦 Deployment to GitHub Pages

### Method 1: Using GitHub Web Interface (Easiest)

1. **Create a New Repository on GitHub**
   - Go to [GitHub](https://github.com) and sign in
   - Click the `+` icon in the top right and select "New repository"
   - Name your repository: `pouya-codes.github.io` (using your GitHub username)
   - Make sure it's set to **Public**
   - Don't initialize with README, .gitignore, or license
   - Click "Create repository"

2. **Upload Your Files**
   - On the repository page, click "uploading an existing file"
   - Drag and drop all files (`index.html`, `style.css`, `script.js`)
   - Add a commit message like "Initial commit"
   - Click "Commit changes"

3. **Enable GitHub Pages**
   - Go to repository Settings → Pages (left sidebar)
   - Under "Source", select "main" branch
   - Click "Save"
   - Wait a few minutes for deployment
   - Your site will be live at: `https://pouya-codes.github.io`

### Method 2: Using Git Command Line (Recommended)

1. **Initialize Git in Your Project**
   ```bash
   cd /home/pouya/personal-webpage
   git init
   git add .
   git commit -m "Initial commit: Personal portfolio website"
   ```

2. **Create a New Repository on GitHub**
   - Go to [GitHub](https://github.com) and create a new repository
   - Name it: `pouya-codes.github.io` (replace with your username)
   - Don't initialize with any files

3. **Push to GitHub**
   ```bash
   git branch -M main
   git remote add origin https://github.com/pouya-codes/pouya-codes.github.io.git
   git push -u origin main
   ```

4. **Enable GitHub Pages**
   - Go to repository Settings → Pages
   - Source: Select "main" branch
   - Click "Save"
   - Your site will be live at: `https://pouya-codes.github.io`

### Method 3: Alternative Custom Domain

If you want to use a custom repository name (not username.github.io):

1. Create a repository with any name (e.g., `portfolio`)
2. Upload your files
3. Go to Settings → Pages
4. Select "main" branch
5. Your site will be at: `https://pouya-codes.github.io/portfolio`

## 🎨 Customization Guide

### Personal Information

Edit `index.html` to update:

1. **Hero Section** (Lines 29-58)
   - Update your name, title, and description
   - Add your social media links (GitHub, LinkedIn, Email)

2. **About Section** (Lines 66-89)
   - Update your bio and description
   - Modify the highlight items

3. **Skills Section** (Lines 94-149)
   - Add or remove programming languages
   - Update frameworks and tools you use

4. **Projects Section** (Lines 154-226)
   - Add your own projects
   - Update project titles, descriptions, and links
   - Change icons (Font Awesome icons)

5. **Contact Section** (Lines 231-268)
   - Update your email address
   - Update social media links

### Colors & Styling

Edit `style.css` to customize:

```css
:root {
    --primary-color: #6366f1;      /* Main theme color */
    --secondary-color: #8b5cf6;    /* Secondary accent */
    --accent-color: #ec4899;       /* Additional accent */
    /* Modify these to change the entire color scheme */
}
```

### Adding Your Photo

Replace the placeholder in `index.html`:

```html
<!-- Find this section around line 53 -->
<div class="image-placeholder">
    <i class="fas fa-user-circle"></i>
</div>

<!-- Replace with: -->
<img src="your-photo.jpg" alt="Your Name" style="width: 100%; height: 100%; object-fit: cover; border-radius: 50%;">
```

## 📁 Project Structure

```
personal-webpage/
│
├── index.html          # Main HTML file
├── style.css          # Styles and animations
├── script.js          # Interactive functionality
└── README.md          # This file
```

## 🛠️ Technologies Used

- **HTML5** - Structure and content
- **CSS3** - Styling and animations
- **JavaScript** - Interactivity and dynamic features
- **Font Awesome** - Icons (CDN)

## 🔧 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## 📝 To-Do After Deployment

- [ ] Update email address in contact section
- [ ] Add your professional photo
- [ ] Update LinkedIn URL (if different)
- [ ] Customize bio and descriptions
- [ ] Add more of your projects
- [ ] Update skills based on your expertise
- [ ] Test contact form functionality
- [ ] Add Google Analytics (optional)
- [ ] Add a favicon
- [ ] Consider adding a blog section

## 💡 Tips for Customization

1. **Add a Favicon**: Create a `favicon.ico` and add to `<head>`:
   ```html
   <link rel="icon" type="image/x-icon" href="favicon.ico">
   ```

2. **Add Google Analytics**: Insert before `</head>`:
   ```html
   <!-- Google Analytics code here -->
   ```

3. **Add More Sections**: Create new sections following the existing pattern

4. **Optimize Images**: Use compressed images for faster loading

5. **SEO Optimization**: Update meta tags in `<head>`:
   ```html
   <meta name="description" content="Your custom description">
   <meta name="keywords" content="your, keywords, here">
   ```

## 🐛 Troubleshooting

**Site not showing up?**
- Wait 5-10 minutes after enabling GitHub Pages
- Check Settings → Pages to confirm it's enabled
- Ensure repository is public
- Clear browser cache

**Contact form not working?**
- The form uses mailto: protocol (opens email client)
- For a real backend, integrate with services like Formspree or Netlify Forms

**Styling looks broken?**
- Ensure all files are in the same directory
- Check browser console for errors
- Verify file names match exactly (case-sensitive)

## 📧 Contact

If you have questions or need help, feel free to reach out!

- GitHub: [@pouya-codes](https://github.com/pouya-codes)
- Email: pouya@example.com

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

**Made with ❤️ by Pouya Ahmadvand**

*Feel free to fork, customize, and use this template for your own portfolio!*
