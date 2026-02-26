# Deploy to Netlify - Step by Step Guide

Your website is ready for Netlify! Here are multiple ways to deploy:

## Method 1: Drag & Drop (Easiest - No Git Required)

### Steps:
1. **Go to Netlify**
   - Visit [app.netlify.com](https://app.netlify.com)
   - Sign up or log in (free account)

2. **Deploy**
   - On the main dashboard, find "Sites" section
   - Look for "Want to deploy a new site without connecting to Git?"
   - Drag and drop your entire `Debbie-Notary` folder onto the deploy area
   - Wait for upload (usually 10-30 seconds)

3. **Done!**
   - Netlify will give you a URL like: `https://random-name-123.netlify.app`
   - Your site is live!

4. **Custom Domain (Optional)**
   - Go to Site settings → Domain management
   - Add your custom domain (e.g., `kinootary.com`)

---

## Method 2: Git Integration (Recommended for Updates)

### Steps:

1. **Create a Git Repository**
   ```bash
   cd /Users/doriancrutcher/Documents/Debbie-Notary
   git init
   git add .
   git commit -m "Initial commit"
   ```

2. **Push to GitHub**
   - Create a new repository on GitHub
   - Push your code:
   ```bash
   git remote add origin https://github.com/yourusername/debbie-notary.git
   git branch -M main
   git push -u origin main
   ```

3. **Connect to Netlify**
   - Go to [app.netlify.com](https://app.netlify.com)
   - Click "Add new site" → "Import an existing project"
   - Choose "GitHub" and authorize
   - Select your repository
   - Netlify will auto-detect settings (no build command needed)
   - Click "Deploy site"

4. **Auto-Deploy**
   - Every time you push to GitHub, Netlify will automatically redeploy
   - No manual uploads needed!

---

## Method 3: Netlify CLI (For Developers)

### Install Netlify CLI:
```bash
npm install -g netlify-cli
```

### Deploy:
```bash
cd /Users/doriancrutcher/Documents/Debbie-Notary
netlify deploy
```

For production:
```bash
netlify deploy --prod
```

---

## Important Files for Netlify

✅ **Already included:**
- `index.html` - Main page
- `styles.css` - Styling
- `script.js` - JavaScript
- `netlify.toml` - Netlify configuration (optional but helpful)
- `assets/` folder - Your images

## What Netlify Does Automatically:

- ✅ Serves your static files
- ✅ Provides HTTPS (free SSL certificate)
- ✅ CDN distribution (fast loading worldwide)
- ✅ Custom domain support
- ✅ Form handling (if you add Netlify Forms later)

## Troubleshooting

### Images Not Showing?
- Make sure image paths are relative: `assets/image.png` (not `/assets/image.png`)
- Check that `assets/` folder is included in deployment

### 404 Errors?
- The `_redirects` file handles this
- Make sure it's in the root directory

### Calendly Not Working?
- Make sure you've updated the Calendly URL in `index.html` (line 275)
- Calendly works fine on Netlify - no special setup needed

## After Deployment

1. **Test Everything:**
   - Visit your Netlify URL
   - Test navigation
   - Test Calendly booking
   - Test on mobile

2. **Customize:**
   - Change site name in Netlify dashboard
   - Add custom domain
   - Set up form handling (if needed)

3. **Monitor:**
   - Check Netlify analytics (free tier available)
   - Set up notifications for deployments

---

## Quick Checklist Before Deploying:

- [ ] Update Calendly URL in `index.html` (line 275)
- [ ] Add contact information (phone, email)
- [ ] Add commission number and expiration date
- [ ] Test locally (open `index.html` in browser)
- [ ] Make sure all images are in `assets/` folder

---

## Need Help?

- Netlify Docs: [docs.netlify.com](https://docs.netlify.com)
- Netlify Support: [support.netlify.com](https://support.netlify.com)

**Your site is ready to deploy!** 🚀
