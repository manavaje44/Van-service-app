# 🔧 Troubleshooting Guide

Quick solutions to common problems.

## Installation & Setup

### Problem: "npm: command not found" or "npm is not recognized"

**Cause**: Node.js is not installed or not in system PATH

**Solution**:
1. Install Node.js from https://nodejs.org/ (download v18 or v20)
2. Restart your terminal/command prompt
3. Run `node --version` to verify
4. Try `npm install` again

---

### Problem: "Cannot find module 'firebase'" or similar after npm install

**Cause**: Dependencies not properly installed

**Solution**:
```bash
rm -rf node_modules package-lock.json
npm install
```

---

### Problem: .env file not working / config not loading

**Cause**: .env file not created correctly or in wrong location

**Solution**:
1. Make sure .env file is in the **root** directory (not in src/)
2. File name should be exactly `.env` (starts with dot)
3. Format should be: `VITE_FIREBASE_API_KEY=value` (no quotes)
4. Restart dev server after creating/editing .env

Example .env:
```
VITE_FIREBASE_API_KEY=AIzaSyD...
VITE_FIREBASE_AUTH_DOMAIN=van-service.firebaseapp.com
```

---

## Running the App

### Problem: "Port 5173 is already in use" or similar

**Cause**: Another app is using that port

**Solution**:
```bash
npm run dev -- --port 3000
```
Then open http://localhost:3000

Or kill the process using port 5173:
```bash
# On Mac/Linux
lsof -i :5173
kill -9 <PID>

# On Windows
netstat -ano | findstr :5173
taskkill /PID <PID> /F
```

---

### Problem: App shows blank page or white screen

**Cause**: React not loading, or build error

**Solution**:
1. Open browser DevTools (F12)
2. Check Console tab for red error messages
3. Check Network tab - is app.js loading?
4. Try hard refresh: Ctrl+Shift+R (or Cmd+Shift+R on Mac)
5. Clear browser cache: Ctrl+Shift+Delete

If that doesn't work:
```bash
npm run dev
# Watch the terminal output for errors
```

---

### Problem: Styles not showing (page looks ugly/plain)

**Cause**: Tailwind CSS not compiling

**Solution**:
1. Check that `npm run dev` is running successfully
2. Clear browser cache (Ctrl+Shift+Delete)
3. Hard refresh (Ctrl+Shift+R)
4. Check terminal for Tailwind warnings

If issue persists:
```bash
npm run dev
# Stop it (Ctrl+C)
rm -rf node_modules
npm install
npm run dev
```

---

## Firebase Setup

### Problem: "Invalid API key" error or "Firebase config is not valid"

**Cause**: Wrong Firebase config in .env

**Solution**:
1. Go to Firebase Console: https://console.firebase.google.com/
2. Click gear icon ⚙️ → Project Settings
3. Copy the correct config values
4. Update .env with exact values
5. Restart dev server

---

### Problem: "User doesn't have permission" when logging in

**Cause**: Email/Password auth not enabled in Firebase

**Solution**:
1. Go to Firebase Console
2. **Authentication** → **Sign-in method**
3. Look for "Email/Password"
4. If disabled, click it and toggle "Enable"
5. Click "Save"

---

### Problem: Can't create account / "Auth domain not configured"

**Cause**: Firebase auth not properly initialized

**Solution**:
1. Check that `src/config/firebase.js` exists
2. Verify .env file has correct `VITE_FIREBASE_AUTH_DOMAIN`
3. Restart dev server: Ctrl+C and `npm run dev`

---

### Problem: "No Firestore database found" or blank Firestore console

**Cause**: Firestore database not created

**Solution**:
1. Go to Firebase Console
2. **Firestore Database**
3. Click **"Create database"**
4. Select **"Start in test mode"**
5. Choose region (pick closest to you)
6. Click **"Create"**
7. Wait 1-2 minutes

---

### Problem: "Permission denied" after login, can't see data

**Cause**: Firestore security rules not deployed

**Solution**:
1. Firebase Console → **Firestore Database** → **Rules** tab
2. Copy content from `firestore.rules` file
3. Paste into rules editor
4. Click **"Publish"**
5. Refresh app in browser

---

## App Functionality

### Problem: Can't add student / "Field is required" error

**Cause**: Not filling all required fields

**Solution**:
- **Name** - required
- **School** - required  
- **Monthly Fee Amount** - required

Other fields (age, location, etc.) are optional. Fill these three minimum fields.

---

### Problem: Changes not showing in real-time across devices

**Cause**: Firestore listeners not working

**Solution**:
1. Refresh the page (F5)
2. Check internet connection
3. Check browser console for errors (F12)
4. Verify Firestore rules are deployed
5. Try logging out and back in

---

### Problem: Payment not appearing after recording

**Cause**: Real-time update delay or form error

**Solution**:
1. Wait 2-3 seconds
2. Refresh the page
3. Check browser console (F12) for errors
4. Verify payment was actually saved (check history)

---

### Problem: Payment history disappeared

**Cause**: Accidentally deleted, or wrong profile selected

**Solution**:
1. Check you're on the right profile (Mom vs Dad)
2. Check payment history is showing for that student
3. If actually deleted, it's gone (but Firestore has backups)

---

### Problem: Students appear under wrong profile

**Cause**: Profile filter not working, or students added to wrong profile

**Solution**:
1. Switch profile (top navbar)
2. Switch back
3. Refresh page (F5)
4. Check student detail - verify `profileId` field

---

### Problem: Monthly fee not calculating yearly fee

**Cause**: Yearly fee is calculated on frontend, not stored

**Solution**:
- This is normal! Yearly fee = Monthly × 12
- It's calculated fresh each time
- Change the monthly fee and yearly updates automatically

---

## Deployment

### Problem: "firebase: command not found"

**Cause**: Firebase CLI not installed globally

**Solution**:
```bash
npm install -g firebase-tools
firebase login
```

---

### Problem: "No project selected" during deploy

**Cause**: Not logged into Firebase

**Solution**:
```bash
firebase login
# Follow the browser login flow
```

---

### Problem: Build fails: "Error: 'module' is not defined"

**Cause**: JavaScript/TypeScript syntax error in code

**Solution**:
1. Check terminal for file and line number
2. Open that file and look for syntax errors
3. Common issues:
   - Missing semicolon
   - Unmatched braces
   - Typo in function name
4. Try `npm run build` to see full error

---

### Problem: Deployed app shows blank page or 404

**Cause**: Build output missing or routing issue

**Solution**:
1. Check that `dist/` folder exists: `ls dist/`
2. Check `firebase.json` has `"public": "dist"`
3. Try rebuilding: `npm run build`
4. Clear Firebase cache: `firebase hosting:disable` then re-enable
5. Re-deploy: `firebase deploy`

---

### Problem: Changes not appearing after redeployment

**Cause**: Browser caching

**Solution**:
1. Hard refresh: Ctrl+Shift+R
2. Clear all browser cache: Ctrl+Shift+Delete
3. Try in an Incognito/Private window
4. Check that build was successful: `npm run build`

---

## Performance

### Problem: App is slow / pages take forever to load

**Cause**: Network issue or Firestore query performance

**Solution**:
1. Check internet speed
2. Check Firestore usage in Firebase Console
3. Close other browser tabs
4. Try different browser (Chrome vs Firefox)
5. Check if you're on free tier limits (unlikely)

---

### Problem: "Maximum call stack exceeded" error

**Cause**: Infinite loop or circular dependency

**Solution**:
1. Check browser console for file name and line
2. Look for infinite loops in component rendering
3. Try a hard refresh (Ctrl+Shift+R)
4. Restart dev server: Ctrl+C and `npm run dev`

---

## Mobile Issues

### Problem: App won't load on mobile / "Localhost not accessible"

**Cause**: Mobile can't reach your development server

**Solution**:

Get your computer's IP:
```bash
# Mac/Linux
ifconfig | grep inet

# Windows
ipconfig
# Look for IPv4 Address like 192.168.1.100
```

On mobile browser, go to: `http://192.168.1.100:5173` (replace IP)

---

### Problem: Mobile buttons too small or hard to tap

**Cause**: Browser zoom issue

**Solution**:
1. Pinch to zoom out (or use browser zoom)
2. Try different browser
3. Note: App is designed for finger taps, so this is unusual

---

### Problem: App won't load on iOS Safari

**Cause**: IndexedDB offline persistence sometimes issues on iOS

**Solution**:
1. Clear Safari cache: Settings → Safari → Clear History
2. Try a different browser (Chrome)
3. Note: This is rare and usually temporary

---

## Getting Help

If you can't find the solution here:

1. **Check the main README.md** - might have the answer
2. **Check browser console** (F12) - error message usually tells you what's wrong
3. **Check terminal output** - running `npm run dev` shows build errors
4. **Firebase Console** - check Firestore Rules tab for errors
5. **Firebase Docs**: https://firebase.google.com/docs

---

## Common Error Messages

| Error | Cause | Fix |
|-------|-------|-----|
| "Cannot find module 'firebase'" | Dependency not installed | `npm install` |
| "Uncaught Error: Firebase" | Config not loaded | Check .env file |
| "Permission denied" | Firestore rules | Deploy rules via Firebase Console |
| "Auth domain is invalid" | Wrong config | Copy from Firebase Console |
| "CORS error" | Firebase config mismatch | Verify authDomain in .env |
| "Quota exceeded" | Over free tier limits | Upgrade plan or wait until next day |
| "Cannot read property 'uid'" | Not logged in | Implement login check |

---

## Still Stuck?

Try this systematic approach:

1. **Take a screenshot** of the error
2. **Check browser console** (F12) - copy full error message
3. **Check terminal** running `npm run dev` - copy any red text
4. **Check Firebase Console** - verify everything is set up
5. **Restart everything**:
   ```bash
   npm run dev      # Stop with Ctrl+C
   npm install      # Reinstall deps
   npm run dev      # Start fresh
   ```
6. **Check the docs** - usually the answer is there

---

**Most issues are resolved by:**
1. ✅ Checking .env file
2. ✅ Restarting dev server
3. ✅ Reloading browser
4. ✅ Checking Firebase setup

Try those first!
