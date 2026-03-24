# Deployment to GitHub Pages

This guide walks you through deploying the Michael O'Keeffe basketball portfolio to GitHub Pages for free hosting.

## Prerequisites

- GitHub account (free at github.com)
- Git installed on your computer
- Project folder ready with all files

## Step-by-Step Deployment

### 1. Create a GitHub Repository

1. Go to [github.com](https://github.com)
2. Click the **+** icon in top right → **New repository**
3. Name: `mjok-basketball` (or your preferred name)
4. Description: "Michael O'Keeffe Basketball Portfolio"
5. Make it **Public** (required for free GitHub Pages)
6. Click **Create repository**

### 2. Connect Your Local Folder to GitHub

Open a terminal/command prompt in your project folder and run:

```bash
# Initialize git
git init

# Add all files
git add .

# Create first commit
git commit -m "Initial commit: Michael O'Keeffe basketball portfolio"

# Rename branch to main (GitHub's default)
git branch -M main

# Add remote repository (replace with your repo URL)
git remote add origin https://github.com/YOUR-USERNAME/mjok-basketball.git

# Push to GitHub
git push -u origin main
```

### 3. Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top right)
3. Scroll to **Pages** (left sidebar)
4. Under "Source", select **main** branch
5. Leave folder as **/ (root)**
6. Click **Save**

### 4. Your Site is Live!

GitHub will show you the URL:
```
https://YOUR-USERNAME.github.io/mjok-basketball
```

Your portfolio is now live and can be shared with coaches!

## Using a Custom Domain (Optional)

If you have your own domain:

1. Go to your domain registrar (GoDaddy, Namecheap, etc.)
2. Update DNS settings to point to:
   - **A records**: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - **CNAME record**: YOUR-USERNAME.github.io

3. In GitHub repository settings → Pages
4. Add your domain name
5. Check "Enforce HTTPS"

See [GitHub's custom domain guide](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site) for details.

## Updating Your Portfolio

After deployment, you can make changes:

```bash
# Make edits to your HTML/CSS files

# Stage changes
git add .

# Commit changes
git commit -m "Update stats and photos"

# Push to GitHub
git push
```

Changes appear on your live site within minutes!

## Troubleshooting

**Problem: Site not loading**
- Wait a few minutes after enabling GitHub Pages
- Check that repository is public
- Verify branch is set to "main"

**Problem: CSS/Images not loading**
- Check file paths in HTML (should be relative paths)
- Ensure folder structure matches

**Problem: Contact form not working**
- GitHub Pages hosts static sites only
- For working forms, use a service like:
  - [Formspree](https://formspree.io)
  - [Basin](https://usebasin.com)
  - [Netlify Forms](https://www.netlify.com/products/forms/)

## Share Your Portfolio

Once live, share the URL:
- Email to coaches
- Add to recruiting profiles
- Share on social media
- Include in emails to colleges

---

✅ Your professional basketball portfolio is ready to share with the world!
