# 🚀 Deployment Guide - Van Service App

This guide walks you through deploying your Van Service app to Firebase Hosting so it's accessible from anywhere via a public URL.

## Prerequisites

- ✅ Firebase project created (see README.md Step 2-3)
- ✅ Local development working (`npm run dev` works)
- ✅ Firebase CLI installed: `npm install -g firebase-tools`
- ✅ Logged into Firebase: `firebase login`

## Step 1: Build for Production

Before deploying, create an optimized production build:

```bash
npm run build
```

This command:
- Minifies JavaScript and CSS
- Optimizes React code
- Creates a `dist/` folder with deployment-ready files
- Takes about 30 seconds

## Step 2: Initialize Firebase Hosting

If you haven't already initialized Firebase Hosting in this project:

```bash
firebase init hosting
```

**Answer the prompts:**

| Prompt | Answer |
|--------|--------|
| Select a default Firebase project | Choose your van service project |
| What do you want to use as your public directory? | `dist` |
| Configure as a single-page app? | `yes` |
| Set up automatic builds and deploys with GitHub? | `no` (unless using GitHub) |
| File `dist/index.html` already exists. Overwrite? | `no` |

This creates `firebase.json` (which you already have) and `.firebaserc` files.

## Step 3: Deploy to Firebase Hosting

```bash
firebase deploy --only hosting
```

**Expected output:**
```
=== Deploying to 'van-service-app-xyz123'...

i  deploying hosting
i  hosting[van-service-app-xyz123]: beginning deploy...
i  hosting[van-service-app-xyz123]: found 15 files, uploading 12
✔  hosting[van-service-app-xyz123]: file upload complete

✔  Deploy complete!

Project Console: https://console.firebase.google.com/project/van-service-app-xyz123/overview
Hosting URL: https://van-service-app-xyz123.web.app
```

## Step 4: Access Your App

Your app is now live! 

🎉 **Hosting URL**: `https://van-service-app-xyz123.web.app`

Share this URL with Mom and Dad. They can:
- Access from any device
- Use on phones without installation
- See real-time updates across devices

## Updating the App (Redeploy)

Whenever you make changes and want to deploy:

```bash
# 1. Build the production version
npm run build

# 2. Deploy to Firebase
firebase deploy --only hosting
```

This takes ~1-2 minutes. The live app will be updated automatically.

## Custom Domain (Optional)

To use your own domain (e.g., `vanservice.com`):

1. In Firebase Console → **Hosting** → **Custom domains**
2. Click **"Add custom domain"**
3. Enter your domain
4. Follow the DNS setup instructions
5. Wait 24 hours for DNS propagation

## Monitoring Your Deployment

### View Deployment History

```bash
firebase hosting:channel:list
```

### View Real-time Analytics

1. Firebase Console → **Hosting** tab
2. See traffic, bandwidth, request counts

### View Error Logs

```bash
firebase functions:log
```

## Troubleshooting Deployment

### Deploy fails: "Permission denied"

```bash
firebase login
firebase init hosting
```

Then try deploying again.

### App shows blank page after deployment

1. Check browser console for errors (F12)
2. Verify `.env` file has correct Firebase config
3. Ensure Firestore security rules are deployed
4. Try hard refresh: `Ctrl+Shift+R` (or `Cmd+Shift+R` on Mac)

### Styles not loading after deployment

Make sure Tailwind CSS build completed. Check that `dist/` folder has CSS files:

```bash
ls dist/assets/  # On Mac/Linux
dir dist\assets\  # On Windows
```

### Real-time updates not working

1. Check Firestore security rules in Firebase Console
2. Verify user is logged in
3. Check browser Network tab (F12) for Firestore requests

## Production Best Practices

### 1. Use Environment Variables

Never commit Firebase credentials to version control:

```bash
# Only .env.example should be in git (without real values)
git add .env.example
# .gitignore automatically excludes .env
```

### 2. Enable Production Security Rules

Your `firestore.rules` file should NOT allow test mode indefinitely:

```
// ❌ Test mode (allow all) - temporary only
allow read, write: if true;

// ✅ Production (secure) - use this
allow read, write: if request.auth != null;
```

Deploy secure rules to Firestore:

```bash
firebase deploy --only firestore:rules
```

### 3. Set Up Backups

Firebase automatically backs up your Firestore data. To enable advanced backups:

1. Firebase Console → **Firestore** → **Backups**
2. Click **"Create Schedule"**
3. Set frequency (daily, weekly, etc.)
4. Click **"Create"**

### 4. Monitor Costs

Firestore free tier includes:
- 1 GB storage
- 50K reads/day
- 20K writes/day
- 20K deletes/day

For a small family van service, this should be more than enough. Monitor usage:

1. Firebase Console → **Firestore** → **Usage** tab
2. Set up billing alerts in Firebase

### 5. Enable Firestore Indexes (if needed)

Firestore auto-creates single-field indexes. For complex queries, create composite indexes:

1. Firebase Console → **Firestore** → **Indexes** tab
2. Click **"Create index"** for custom queries

## Sharing the App

Once deployed, share the public URL:

```
Hey Mom & Dad!

Your Van Service App is ready:
https://van-service-app-xyz123.web.app

Login with:
Email: [your-shared-email]
Password: [your-password]

Then select your profile (Mom or Dad).
```

Both can access simultaneously from different devices. All data syncs in real-time!

## Rollback to Previous Version

If something breaks after deployment:

```bash
# See deployment history
firebase hosting:channel:list

# Promote a previous version
firebase hosting:versions:list
firebase hosting:versions:promote [VERSION_ID]
```

## Advanced: Deploy from GitHub (CI/CD)

To auto-deploy when pushing to GitHub:

```bash
firebase init hosting
# When prompted, choose "Set up automatic builds and deploys with GitHub"
```

This creates a GitHub Actions workflow that:
- Builds on every push
- Runs tests
- Auto-deploys to Firebase

## Support

- **Firebase Docs**: https://firebase.google.com/docs/hosting
- **Firebase CLI Docs**: https://firebase.google.com/docs/cli
- **React Build Optimization**: https://vitejs.dev/guide/build.html

---

**Need help?** Check the troubleshooting section in `README.md` or Firebase documentation.
