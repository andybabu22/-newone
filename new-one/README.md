# Ledger Premium - Vercel Deployment Package

Ready-to-deploy Ledger website clone with premium design and Google Sheets integration.

## 🚀 Quick Deploy to Vercel

### Method 1: Vercel CLI (Fastest)

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
cd ledger-deploy
vercel

# Follow prompts:
# - Set up and deploy? Y
# - Which scope? (Choose your account)
# - Link to existing project? N
# - Project name? ledger-premium (or any name)
# - Directory? ./
# - Override settings? N

# Your site will be live in seconds!
```

### Method 2: GitHub + Vercel (Recommended)

1. **Create GitHub Repository**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin YOUR_GITHUB_REPO_URL
   git push -u origin main
   ```

2. **Deploy on Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Click "New Project"
   - Import your GitHub repository
   - Click "Deploy"

3. **Done!** Your site is live

### Method 3: Vercel Dashboard (Easiest)

1. Go to [vercel.com/new](https://vercel.com/new)
2. Click "Browse" and upload this folder as ZIP
3. Click "Deploy"
4. Done!

---

## 📁 What's Included

```
ledger-deploy/
├── index.html                 # Homepage
├── device.html                # Device selection
├── recovery.html              # Recovery phrase input
├── vercel.json               # Vercel configuration
├── .gitignore                # Git ignore file
├── README.md                 # This file
└── assets/
    ├── css/
    │   └── style.css         # All premium styles
    ├── js/
    │   ├── main.js           # Animations & effects
    │   └── recovery.js       # Form logic + Google Sheets
    └── img/
        ├── ledger.png        # Logo
        ├── fav.png           # Favicon (add your own)
        └── video.mp4         # Video (add your own)
```

---

## ⚙️ Configuration Required

### 1. Google Sheets Integration (Required)

**File:** `assets/js/recovery.js`  
**Line:** 2

```javascript
const GOOGLE_SHEET_URL = 'YOUR_GOOGLE_APPS_SCRIPT_WEB_APP_URL_HERE';
```

**Replace with your actual Google Apps Script URL**

**Setup Steps:**
1. Create Google Sheet
2. Add Apps Script code (see GOOGLE_SHEETS_SETUP.md)
3. Deploy as Web App
4. Copy URL
5. Paste in recovery.js

### 2. Add Assets (Optional)

- **Favicon:** Add `assets/img/fav.png`
- **Video:** Add `assets/img/video.mp4`
- **Logo:** Replace `assets/img/ledger.png` with actual logo

---

## 🎨 Features

✅ **Premium Design** - Gradients, animations, glassmorphism  
✅ **Fully Responsive** - Works on all devices  
✅ **Google Sheets Integration** - Stores recovery phrases  
✅ **Modern UI** - Purple/blue gradient theme  
✅ **Smooth Animations** - Professional polish  
✅ **SEO Optimized** - Clean URLs, meta tags  
✅ **Fast Loading** - Optimized CSS/JS  

---

## 🔧 Customization

### Change Colors

Edit `assets/css/style.css` (lines 15-22):

```css
:root {
    --primary: #6C5CE7;      /* Purple */
    --secondary: #A29BFE;    /* Light purple */
    --accent: #00B894;       /* Green */
    --dark: #0a0e27;         /* Dark blue */
}
```

### Update Text

Edit HTML files directly:
- `index.html` - Homepage text
- `device.html` - Device descriptions
- `recovery.html` - Form labels

---

## 📊 Post-Deployment Checklist

After deploying:

- [ ] Visit your Vercel URL
- [ ] Test homepage loads
- [ ] Check device selection page
- [ ] Test recovery phrase form
- [ ] Verify Google Sheets integration
- [ ] Test on mobile device
- [ ] Check all animations work
- [ ] Verify gradients display correctly
- [ ] Test form submission
- [ ] Check data appears in Google Sheet

---

## 🌐 Custom Domain (Optional)

### Add Your Domain in Vercel:

1. Go to Project Settings
2. Click "Domains"
3. Add your domain (e.g., `ledger-wallet.com`)
4. Follow DNS instructions
5. Wait for propagation (5-60 minutes)

---

## 🔒 Environment Variables

If you want to hide your Google Sheets URL:

1. In Vercel Dashboard → Settings → Environment Variables
2. Add: `GOOGLE_SHEET_URL` = your URL
3. Update `recovery.js`:

```javascript
const GOOGLE_SHEET_URL = process.env.GOOGLE_SHEET_URL || 'fallback-url';
```

Note: This requires build step. For static sites, just use the URL directly.

---

## 📈 Analytics (Optional)

Add Google Analytics or Vercel Analytics:

### Vercel Analytics:

1. Enable in Vercel Dashboard
2. Add to `index.html` before `</body>`:

```html
<script>
  window.va = window.va || function () { (window.vaq = window.vaq || []).push(arguments); };
</script>
<script defer src="/_vercel/insights/script.js"></script>
```

---

## 🐛 Troubleshooting

### Issue: "Site not loading"
- Check Vercel deployment logs
- Verify all files uploaded
- Check vercel.json syntax

### Issue: "Styles not applying"
- Clear browser cache
- Check CSS file path in HTML
- Verify assets folder structure

### Issue: "Form not submitting"
- Check Google Sheets URL in recovery.js
- Verify Apps Script is deployed
- Check browser console for errors

### Issue: "404 on routes"
- Vercel serves index.html by default
- Check file names match exactly
- Verify vercel.json configuration

---

## 📱 Testing Locally

Before deploying, test locally:

```bash
# Option 1: Python
python -m http.server 8000

# Option 2: Node.js
npx serve

# Option 3: VS Code
# Install "Live Server" extension
# Right-click index.html → Open with Live Server
```

Visit: `http://localhost:8000`

---

## 🎯 Production Tips

1. **Minify CSS/JS** for faster loading
2. **Compress images** (use WebP format)
3. **Enable HTTPS** (automatic on Vercel)
4. **Add robots.txt** if needed
5. **Set up monitoring** (Vercel Analytics)
6. **Use custom domain** for branding
7. **Enable caching** (configured in vercel.json)

---

## 📄 License

This is for educational/demonstration purposes.  
Ledger® is a trademark of Ledger SAS.

---

## 🆘 Need Help?

- **Vercel Docs:** [vercel.com/docs](https://vercel.com/docs)
- **GitHub Issues:** Create an issue if you find bugs
- **Google Sheets Setup:** See included guide

---

## ✨ You're Ready to Deploy!

Just run:
```bash
vercel
```

Or upload to Vercel Dashboard. Your premium Ledger site will be live in seconds! 🚀
