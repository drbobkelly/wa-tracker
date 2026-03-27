# WA Days Tracker — Installation Guide

A private, GPS-based Washington State day tracker that installs on your iPhone home screen.
**All data stays on your device. Nothing is ever sent anywhere.**

---

## What You Need

- A free [GitHub](https://github.com) account (for hosting)
- Your iPhone with Safari

---

## Step 1 — Upload to GitHub Pages (5 minutes)

GitHub Pages gives you free HTTPS hosting, which iPhones require for PWA installation.

1. Go to [github.com](https://github.com) and sign in (or create a free account)
2. Click **+** → **New repository**
3. Name it `wa-tracker` → check **Public** → click **Create repository**
4. Click **uploading an existing file** (shown on the empty repo page)
5. Drag and drop all three files:
   - `index.html`
   - `sw.js`
   - `manifest.json`
6. Click **Commit changes**
7. Go to **Settings** → **Pages** (left sidebar)
8. Under **Branch**, select `main` → `/ (root)` → click **Save**
9. Wait ~60 seconds, then your app URL will appear:
   `https://YOUR-USERNAME.github.io/wa-tracker/`

---

## Step 2 — Install on iPhone

1. Open **Safari** on your iPhone (must be Safari, not Chrome)
2. Navigate to your GitHub Pages URL above
3. Tap the **Share** button (box with arrow pointing up)
4. Scroll down and tap **"Add to Home Screen"**
5. Name it `WA Days` → tap **Add**
6. The app icon will appear on your home screen

---

## How to Use

### Daily routine when in Washington:
1. Open the **WA Days** app from your home screen
2. Tap **"Detect Location"** — it will read your GPS and auto-log the day if you're in WA
3. Done — takes under 5 seconds

### Manual entry:
- Tap **"Log WA Day"** to manually log today without GPS
- Tap any day on the calendar to add or remove it

### Settings (gear icon):
- **Day Limit** — change the default 183 days to whatever threshold you want to track against
- **Export** — copies your full day list to clipboard
- **Clear** — wipes the current year's data

---

## Important Notes

### iOS Background Tracking Limitation
Apple does not allow web apps to track your location in the background. You **must open the app** while you're in Washington to log a day. The recommended habit: open it once in the morning when you arrive in WA.

### GPS Accuracy
The app uses a polygon boundary of Washington State. It is accurate for all major populated areas. The southeastern corner (near Walla Walla/Tri-Cities) uses a simplified border approximation — if you're near the OR/ID border, verify manually.

### Day Limit Reference
- **183 days** is the common threshold used for domicile/residency determinations
- Consult your attorney or tax advisor for your specific situation

---

## Privacy

- Zero external connections
- All data in iPhone's local storage (Safari)
- Deleting the app from your home screen does NOT delete data (it's in Safari storage)
- To fully delete: Settings → Safari → Advanced → Website Data → search "github.io"
