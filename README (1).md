# Portfolio Website

Pixel/Retro Y2K aesthetic portfolio website for Ogulcan Gurelli.

## 🚀 Deploy to GitHub Pages

### Step 1: Create a GitHub Repository

1. Go to [GitHub](https://github.com) and sign in
2. Click the **+** icon in the top right and select **New repository**
3. Name it `yourname.github.io` (replace `yourname` with your GitHub username)
   - Or use any name like `portfolio` for a project site
4. Make it **Public**
5. Click **Create repository**

### Step 2: Upload Files

#### Option A: Using GitHub Web Interface (Easiest)
1. On your new repository page, click **uploading an existing file**
2. Drag and drop `index.html` from your downloads
3. Scroll down and click **Commit changes**

#### Option B: Using Git Command Line
```bash
# In your terminal, navigate to where you downloaded the files
cd /path/to/downloaded/files

# Initialize git repository
git init

# Add the files
git add index.html

# Commit
git commit -m "Initial commit: Add portfolio website"

# Add your GitHub repository as remote (replace with your URL)
git remote add origin https://github.com/yourusername/yourname.github.io.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top navigation)
3. Click **Pages** (left sidebar)
4. Under **Source**, select **main** branch
5. Click **Save**
6. Wait 1-2 minutes for deployment

### Step 4: Access Your Site

- If you named it `yourname.github.io`: Visit `https://yourname.github.io`
- If you used a different name: Visit `https://yourname.github.io/repository-name`

## ✏️ Customization

Before deploying, make sure to update:

1. **Contact Information** (in `index.html`):
   - Email address
   - LinkedIn URL
   - GitHub URL

2. **Content** (optional):
   - Modify the About section
   - Add/remove skills
   - Update project descriptions

## 🎨 Features

- Pixel/Retro Y2K aesthetic
- Fully responsive design
- Clean, professional layout
- Animated elements
- Interactive hover effects
- Optimized for internship applications

## 📝 License

Feel free to use this template for your own portfolio!
