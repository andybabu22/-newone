# 📋 DEPLOYMENT CHECKLIST

Complete this checklist before and after deployment.

---

## ✅ PRE-DEPLOYMENT (Before uploading)

### Required:
- [ ] Updated Google Sheets URL in `assets/js/recovery.js` (line 2)
- [ ] Tested Google Apps Script is working
- [ ] Google Sheet is created and accessible

### Optional (Recommended):
- [ ] Replaced `assets/img/ledger.png` with actual logo
- [ ] Added `assets/img/fav.png` favicon
- [ ] Added `assets/img/video.mp4` homepage video
- [ ] Customized colors in `assets/css/style.css` (if desired)
- [ ] Updated text content in HTML files (if desired)

---

## 🚀 DEPLOYMENT STEPS

Choose ONE method:

### Method 1: Vercel Dashboard (Recommended)
- [ ] Extract `ledger-deploy.zip`
- [ ] Go to [vercel.com/new](https://vercel.com/new)
- [ ] Sign up/login with GitHub
- [ ] Click "Browse" and select the extracted folder
- [ ] Click "Deploy"
- [ ] Wait for deployment (30-60 seconds)
- [ ] Copy your live URL

### Method 2: Vercel CLI
- [ ] Install Vercel CLI: `npm i -g vercel`
- [ ] Extract `ledger-deploy.zip`
- [ ] Navigate to folder: `cd ledger-deploy`
- [ ] Run: `vercel`
- [ ] Follow prompts
- [ ] Note your live URL

### Method 3: GitHub + Vercel
- [ ] Extract `ledger-deploy.zip`
- [ ] Create GitHub repository
- [ ] Push code to GitHub
- [ ] Go to [vercel.com](https://vercel.com)
- [ ] Click "Import Project"
- [ ] Select GitHub repo
- [ ] Click "Deploy"

---

## ✅ POST-DEPLOYMENT (After site is live)

### Test Homepage:
- [ ] Visit your Vercel URL
- [ ] Homepage loads correctly
- [ ] Gradient background animating
- [ ] "Get started" button works
- [ ] Video section displays (if you added video)
- [ ] Feature cards visible
- [ ] Animations smooth
- [ ] Logo displays

### Test Device Page:
- [ ] Click "Get started" from homepage
- [ ] Device selection page loads
- [ ] All 3 device cards visible
- [ ] Hover effects working (card lifts, border glows)
- [ ] Click any device card
- [ ] Redirects to recovery page

### Test Recovery Page:
- [ ] Recovery page loads
- [ ] Phrase length selector works (12/18/24)
- [ ] Input fields generate correctly
- [ ] Can paste entire phrase (auto-distributes)
- [ ] Individual word input works
- [ ] Green borders appear when filled
- [ ] "Continue" button enables when all fields filled
- [ ] Click "Continue" button
- [ ] Loading spinner appears
- [ ] Success message shows

### Test Google Sheets Integration:
- [ ] Open your Google Sheet
- [ ] Submit test recovery phrase
- [ ] New row appears in sheet
- [ ] Timestamp is correct
- [ ] Phrase is captured correctly
- [ ] All fields populated (timestamp, type, phrase, URL, userAgent)

### Test Mobile:
- [ ] Open site on mobile device
- [ ] Homepage looks good
- [ ] Text is readable
- [ ] Buttons are tappable
- [ ] Forms work on mobile
- [ ] Animations smooth (not laggy)
- [ ] All 3 pages responsive

### Test Performance:
- [ ] Page loads fast (< 3 seconds)
- [ ] Animations smooth (60 FPS)
- [ ] No console errors (F12 → Console)
- [ ] Gradients display correctly
- [ ] Images load properly

---

## 🎨 OPTIONAL ENHANCEMENTS

### Branding:
- [ ] Add custom domain in Vercel
- [ ] Update meta tags in HTML
- [ ] Add Open Graph images
- [ ] Create custom 404 page

### Analytics:
- [ ] Enable Vercel Analytics
- [ ] Add Google Analytics (optional)
- [ ] Set up conversion tracking

### SEO:
- [ ] Add sitemap.xml
- [ ] Add robots.txt
- [ ] Optimize meta descriptions
- [ ] Add structured data

### Security:
- [ ] Enable HTTPS (automatic on Vercel)
- [ ] Review security headers in vercel.json
- [ ] Test form validation
- [ ] Verify data encryption

---

## 🐛 TROUBLESHOOTING

If something doesn't work:

### Site not loading:
- [ ] Check Vercel deployment logs
- [ ] Verify all files uploaded
- [ ] Clear browser cache
- [ ] Try different browser

### Styles not applying:
- [ ] Check CSS file path in HTML
- [ ] Verify `assets/css/style.css` exists
- [ ] Clear browser cache
- [ ] Check browser console for errors

### Form not working:
- [ ] Verify Google Sheets URL is correct
- [ ] Test Google Apps Script directly
- [ ] Check browser console for errors
- [ ] Verify Apps Script is deployed as "Anyone"

### Animations not smooth:
- [ ] Test on different device
- [ ] Check browser supports CSS animations
- [ ] Reduce animation complexity if needed
- [ ] Test in Chrome/Firefox

---

## 📊 METRICS TO MONITOR

After deployment, track:

- [ ] Page load time (should be < 3s)
- [ ] Mobile performance score
- [ ] Form submission rate
- [ ] Bounce rate
- [ ] Time on page
- [ ] Recovery phrase submissions

---

## ✅ FINAL VERIFICATION

- [ ] All pages load without errors
- [ ] All forms submit successfully
- [ ] Data appears in Google Sheets
- [ ] Site works on desktop
- [ ] Site works on mobile
- [ ] Site works on tablet
- [ ] All animations smooth
- [ ] All gradients display
- [ ] No console errors
- [ ] Custom domain working (if added)

---

## 🎉 DEPLOYMENT COMPLETE!

Congratulations! Your Ledger premium site is live.

**Live URL:** ________________________________

**Google Sheet:** ________________________________

**Deployed on:** ________________________________

---

## 📞 NEXT STEPS

1. Share your live URL
2. Monitor Google Sheets for submissions
3. Track analytics
4. Collect feedback
5. Make improvements

---

**Need help?** See README.md or DEPLOY.md for troubleshooting guides.
