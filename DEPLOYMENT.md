# 🚀 GitHub Pages Deployment Guide

## Quick Summary

Your personal portfolio website is ready! Follow these steps to deploy it to GitHub Pages.

---

## 📋 Prerequisites

- A GitHub account (create one at [github.com](https://github.com) if you don't have one)
- Git installed on your computer (check with `git --version`)

---

## 🎯 Step-by-Step Deployment

### Step 1: Initialize Git Repository

Open a terminal in your project folder and run:

```bash
cd /home/pouya/personal-webpage
git init
git add .
git commit -m "Initial commit: Personal portfolio website"
```

### Step 2: Create GitHub Repository

1. Go to [GitHub](https://github.com) and sign in
2. Click the **+** icon (top right) → **New repository**
3. **Repository name**: `pouya-codes.github.io`
   - ⚠️ Important: Use your exact GitHub username
   - This makes it your main GitHub Pages site
4. Keep it **Public**
5. **DO NOT** initialize with README or any other files
6. Click **Create repository**

### Step 3: Connect and Push

Copy the commands shown on GitHub, or use these:

```bash
git branch -M main
git remote add origin https://github.com/pouya-codes/pouya-codes.github.io.git
git push -u origin main
```

If prompted, enter your GitHub credentials.

### Step 4: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top right)
3. Click **Pages** (left sidebar)
4. Under **Source**:
   - Branch: Select **main**
   - Folder: Select **/ (root)**
5. Click **Save**

### Step 5: Wait and Visit

- Wait 2-5 minutes for GitHub to build your site
- Visit: `https://pouya-codes.github.io`
- 🎉 Your site is live!

---

## 🔄 Making Updates

After making changes to your website:

```bash
cd /home/pouya/personal-webpage
git add .
git commit -m "Update: describe your changes"
git push
```

Changes will appear on your live site within a few minutes.

---

## 🆘 Troubleshooting

### "Permission denied" error
```bash
# Use HTTPS with personal access token
# Or set up SSH keys: https://docs.github.com/en/authentication
```

### Site shows 404
- Wait 5-10 minutes after pushing
- Check repository is public
- Verify GitHub Pages is enabled
- Check branch name is correct (main, not master)

### Files not uploading
- Ensure you're in the correct directory
- Check all files are committed: `git status`
- Verify remote URL: `git remote -v`

---

## 📱 Alternative: Upload via Web Interface

If you prefer not to use command line:

1. Create repository on GitHub (same as Step 2 above)
2. Click **"uploading an existing file"**
3. Drag and drop: `index.html`, `style.css`, `script.js`, `README.md`
4. Click **"Commit changes"**
5. Enable GitHub Pages (Step 4 above)

---

## 🎨 Next Steps

1. **Customize Content**:
   - Update your email in `index.html`
   - Add your photo
   - Modify bio and projects

2. **Add Features**:
   - Add a favicon
   - Connect real contact form (Formspree, Netlify)
   - Add Google Analytics
   - Add more projects

3. **SEO & Performance**:
   - Add meta tags
   - Optimize images
   - Test on mobile devices

---

## 📚 Useful Resources

- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Git Tutorial](https://git-scm.com/docs/gittutorial)
- [Font Awesome Icons](https://fontawesome.com/icons)
- [CSS Gradient Generator](https://cssgradient.io/)

---

## 💡 Pro Tips

1. **Custom Domain**: You can use a custom domain (e.g., pouyaahmadvand.com)
   - Add a `CNAME` file with your domain
   - Configure DNS settings

2. **Multiple Projects**: Create separate repos for other projects
   - They'll be at: `yourusername.github.io/project-name`

3. **Preview Changes**: Test locally by opening `index.html` in browser

4. **Version Control**: Commit often with clear messages

---

**Need Help?**

- GitHub Support: [support.github.com](https://support.github.com)
- Stack Overflow: Search for "GitHub Pages"
- GitHub Community: [github.community](https://github.community)

---

Good luck with your portfolio! 🚀
