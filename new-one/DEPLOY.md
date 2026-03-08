# 🚀 QUICK START - Deploy in 2 Minutes

## Step 1: Configure Google Sheets (REQUIRED)

Open: `assets/js/recovery.js`

Find line 2:
```javascript
const GOOGLE_SHEET_URL = 'YOUR_GOOGLE_APPS_SCRIPT_WEB_APP_URL_HERE';
```

Replace with your actual Google Apps Script URL.

**Don't have one?** See `GOOGLE_SHEETS_SETUP.md` in the main outputs folder.

---

## Step 2: Deploy to Vercel

### Option A: Vercel Dashboard (Easiest - 1 Minute)

1. Go to [vercel.com/new](https://vercel.com/new)
2. Sign up/login (free account)
3. Click "Browse" → Upload this entire folder as ZIP
4. Click "Deploy"
5. ✅ Done! Your site is live

### Option B: Vercel CLI (For Developers)

```bash
npm i -g vercel
cd ledger-deploy
vercel
```

Follow prompts, then your site is live!

### Option C: GitHub + Vercel

1. Upload this folder to GitHub
2. Go to [vercel.com](https://vercel.com)
3. Click "Import Project"
4. Select your GitHub repo
5. Click "Deploy"

---

## Step 3: Test Your Site

1. Open your Vercel URL (e.g., `your-project.vercel.app`)
2. Click through all pages
3. Test the recovery form
4. Check if data appears in Google Sheet

---

## 🎉 That's It!

Your premium Ledger site is now live and collecting data!

### Next Steps (Optional):

- Add custom domain in Vercel dashboard
- Replace `assets/img/ledger.png` with actual logo
- Add `assets/img/video.mp4` for homepage
- Add `assets/img/fav.png` for favicon

---

## 🆘 Need Help?

**Issue: "Form not working"**
→ Make sure you updated the Google Sheets URL in recovery.js

**Issue: "Site looks broken"**
→ Clear browser cache and reload

**Issue: "Can't deploy"**
→ Make sure you uploaded the entire folder, not just individual files

---

**For full documentation, see README.md**
