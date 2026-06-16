# Firebase Setup Quick Reference

Follow these exact steps to set up your Firebase project. Copy-paste commands where shown.

## Step 1: Create Firebase Project

1. Go to https://console.firebase.google.com/
2. Click **"Add project"**
3. Enter project name: `van-service-app` (or your choice)
4. Uncheck "Enable Google Analytics" (optional)
5. Click **"Create project"** (wait 30 seconds)
6. When ready, click **"Continue"**

## Step 2: Enable Authentication

1. In Firebase Console left sidebar, click **"Authentication"**
2. In main area, click **"Get started"**
3. Look for **"Email/Password"** in the list
4. Click the "Email/Password" row
5. Toggle **"Enable"** to ON (blue)
6. Click **"Save"**
7. Go back (you should see Email/Password is now enabled)

## Step 3: Create Firestore Database

1. In Firebase Console left sidebar, click **"Firestore Database"**
2. Click **"Create database"**
3. Select **"Start in test mode"** (for development)
4. Click **"Next"**
5. Choose region (pick one closest to you):
   - India: `asia-south1` (Mumbai)
   - US: `us-central1` (Iowa)
   - UK: `europe-west1` (Belgium)
6. Click **"Create"** (wait 1-2 minutes)

## Step 4: Get Firebase Configuration

1. In Firebase Console top-left, click the **gear icon** ⚙️
2. Click **"Project settings"**
3. Scroll down to **"Your apps"** section
4. If no web app exists, click **"Add app"** → select **"Web"** (</> icon)
5. Give it a name (e.g., "Van Service Web")
6. Uncheck "Set up Firebase Hosting"
7. Click **"Register app"**
8. Copy the entire `firebaseConfig` object (looks like this):

```javascript
const firebaseConfig = {
  apiKey: "AIzaSyD...",
  authDomain: "van-service-xyz.firebaseapp.com",
  projectId: "van-service-xyz",
  storageBucket: "van-service-xyz.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123def456"
};
```

## Step 5: Create .env File

1. In your project folder, create a file named `.env` (note the dot at the start)
2. Paste this and fill in the values from Step 4:

```env
VITE_FIREBASE_API_KEY=YOUR_API_KEY_HERE
VITE_FIREBASE_AUTH_DOMAIN=YOUR_AUTH_DOMAIN_HERE
VITE_FIREBASE_PROJECT_ID=YOUR_PROJECT_ID_HERE
VITE_FIREBASE_STORAGE_BUCKET=YOUR_STORAGE_BUCKET_HERE
VITE_FIREBASE_MESSAGING_SENDER_ID=YOUR_MESSAGING_SENDER_ID_HERE
VITE_FIREBASE_APP_ID=YOUR_APP_ID_HERE
```

3. Save the file

**Example (don't use these values!):**
```env
VITE_FIREBASE_API_KEY=AIzaSyD1a2b3c4d5e6f7g8h9i0j1k2l3m4n5
VITE_FIREBASE_AUTH_DOMAIN=van-service-abc123.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=van-service-abc123
VITE_FIREBASE_STORAGE_BUCKET=van-service-abc123.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=123456789012
VITE_FIREBASE_APP_ID=1:123456789012:web:abc123def456ghi789
```

## Step 6: Deploy Firestore Security Rules

1. In Firebase Console, go to **"Firestore Database"**
2. Click the **"Rules"** tab (top)
3. Clear all the default rules
4. Paste these rules:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function isAuthenticated() {
      return request.auth != null;
    }

    function isOwner(userId) {
      return request.auth.uid == userId;
    }

    match /users/{userId} {
      allow read: if isAuthenticated() && isOwner(userId);
      allow write: if isAuthenticated() && isOwner(userId);

      match /students/{studentId} {
        allow read: if isAuthenticated() && isOwner(userId);
        allow create: if isAuthenticated() && isOwner(userId) && 
          request.resource.data.name != null &&
          request.resource.data.school != null;
        allow update: if isAuthenticated() && isOwner(userId);
        allow delete: if isAuthenticated() && isOwner(userId);
      }

      match /feePayments/{paymentId} {
        allow read: if isAuthenticated() && isOwner(userId);
        allow create: if isAuthenticated() && isOwner(userId);
        allow update: if isAuthenticated() && isOwner(userId);
        allow delete: if isAuthenticated() && isOwner(userId);
      }

      match /batches/{batchId} {
        allow read: if isAuthenticated() && isOwner(userId);
        allow create: if isAuthenticated() && isOwner(userId);
        allow update: if isAuthenticated() && isOwner(userId);
        allow delete: if isAuthenticated() && isOwner(userId);
      }

      match /schools/{schoolId} {
        allow read: if isAuthenticated() && isOwner(userId);
        allow create: if isAuthenticated() && isOwner(userId);
        allow update: if isAuthenticated() && isOwner(userId);
        allow delete: if isAuthenticated() && isOwner(userId);
      }
    }

    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

4. Click **"Publish"** (blue button, bottom-right)
5. Wait for confirmation

## Step 7: Test the Setup

1. Open terminal in your project folder
2. Run:
```bash
npm run dev
```

3. Open http://localhost:5173/
4. You should see the login page
5. Create a new account with any email/password
6. Select a profile
7. Try adding a student

**If it works → You're all set! 🎉**

## Troubleshooting Firebase Setup

### Error: "Cannot find module 'firebase'"

```bash
npm install
```

Then run `npm run dev` again.

### Error: "Invalid Firebase config"

- Double-check your `.env` file has the right values
- Make sure there are no extra spaces
- Reload the page (Ctrl+R)

### Error: "Quota exceeded"

Your Firestore is in test mode (read/write open). This is fine for development. For production, update rules (see Step 6).

### Firestore shows "No data"

This is normal! Add students first. No data is created until you add records.

### Login doesn't work

1. Make sure Email/Password auth is enabled (Step 2)
2. Create a new account first (first account auto-registers)
3. Check browser console for errors (F12)

## Next Steps

1. ✅ Firebase setup complete
2. Run `npm run dev`
3. Follow README.md usage guide
4. When ready to deploy, see DEPLOYMENT.md

---

**Firebase is now ready!** 🚀
