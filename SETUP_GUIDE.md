# LifeHub – Deploy to Your iPhone Home Screen
## One-time setup (~5 minutes)

---

### STEP 1 — Create a free Vercel account
1. Go to **vercel.com** on your phone or computer
2. Tap **Sign Up** → continue with your Apple ID or Google
3. That's it — free forever for personal use

---

### STEP 2 — Upload your project
1. Go to **vercel.com/new**
2. Tap **"Browse"** or drag the entire **lifehub-pwa** folder onto the page
3. Vercel will auto-detect it as a React app
4. Click **Deploy**
5. Wait ~60 seconds — you'll get a URL like:
   **https://lifehub-abc123.vercel.app**

---

### STEP 3 — Add to iPhone home screen
1. Open your Vercel URL in **Safari** (must be Safari, not Chrome)
2. Tap the **Share button** (box with arrow pointing up, bottom of screen)
3. Scroll down and tap **"Add to Home Screen"**
4. Name it **LifeHub** and tap **Add**
5. Done! The green leaf icon appears on your home screen

---

### STEP 4 — Using the app
- Opens full screen, no browser bar — feels like a real app
- Works offline after first load
- All your data saves automatically on your device
- Tap the **green + button** (bottom right) to quickly add items

---

## Updating the app later (super easy)

1. Come back to **Claude** and ask for changes
   e.g. "Add a Health category" or "Change the colour scheme"
2. Claude gives you updated files
3. Go to your Vercel project dashboard
4. Drag the new **src/App.js** file onto the project
5. Vercel redeploys in ~30 seconds — your app updates instantly

---

## Generating the app icon (optional but nice)

The app will work without a custom icon, but if you want a proper
icon on your home screen:

1. Go to **favicon.io** or **appicon.co**
2. Create a simple icon (green leaf or "LH" initials work great)
3. Download as PNG
4. Save two sizes:
   - **icon-192.png** (192×192 px) → put in the `public/` folder
   - **icon-512.png** (512×512 px) → put in the `public/` folder
5. Redeploy on Vercel

---

*Built with Claude · lifehub-pwa*
