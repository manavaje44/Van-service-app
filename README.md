# 🚐 School Van Service Management App

A real-time, Firebase-connected web application for managing a family-run school van service business. Two drivers (Mom and Dad) operate separate vans with independent student lists, schedules, and fee tracking through a shared web interface.

## Features

✅ **Real-time Database Sync** - Firestore listeners ensure all devices see updates instantly
✅ **Profile-based Access** - Separate workspaces for Mom and Dad (one shared login)
✅ **Student Management** - Add, edit, view students with pickup details and parent info
✅ **Fee Tracking** - Flexible payment recording with multiple payment methods
✅ **Batch Management** - Organize students into pickup batches by school and timing
✅ **Payment History** - Complete audit trail of all student payments
✅ **Mobile-First Design** - Works perfectly on phones, tablets, and desktops
✅ **Offline Support** - Firestore's local caching keeps the app functional with poor connectivity

## Tech Stack

| Layer      | Technology                          |
|------------|-------------------------------------|
| Frontend   | React 18 + Vite + Tailwind CSS     |
| Routing    | React Router v6                     |
| Backend    | Firebase Firestore (NoSQL)         |
| Auth       | Firebase Authentication            |
| Hosting    | Firebase Hosting                   |
| UI Library | Lucide React (icons)               |
| Dates      | date-fns (IST timezone)           |
| Toasts     | React Toastify                     |

## Project Structure

```
financial-analysis-app/
├── src/
│   ├── config/
│   │   └── firebase.js                 # Firebase initialization
│   ├── contexts/
│   │   ├── AuthContext.jsx             # Authentication & user state
│   │   └── ProfileContext.jsx          # Profile selection (Mom/Dad)
│   ├── pages/
│   │   ├── LoginPage.jsx               # Auth entry point
│   │   ├── ProfileSelectionPage.jsx    # Profile switcher
│   │   ├── Dashboard.jsx               # Main overview
│   │   ├── StudentsPage.jsx            # Student list & grid
│   │   ├── StudentDetailPage.jsx       # Individual student + fees
│   │   ├── BatchesPage.jsx             # Batch management
│   │   └── FeesPage.jsx                # Fee tracking overview
│   ├── components/
│   │   ├── Navigation.jsx              # Top navbar with profile switch
│   │   ├── StudentForm.jsx             # Add/edit student form
│   │   ├── StudentCard.jsx             # Student card in grid
│   │   ├── PaymentForm.jsx             # Record payment form
│   │   └── PaymentHistory.jsx          # Payment table
│   ├── utils/
│   │   └── firestoreUtils.js           # Firestore operations & helpers
│   ├── index.css                       # Tailwind & global styles
│   └── main.jsx                        # App entry
├── App.jsx                             # Main routing
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── package.json
├── firestore.rules                     # Firestore security rules
└── README.md                           # This file
```

## Firestore Data Structure

```
/users/{userId}
  ├── /students/{studentId}
  │   ├── name
  │   ├── age
  │   ├── school
  │   ├── batchId
  │   ├── profileId (mom/dad)
  │   ├── pickupLocation
  │   ├── pickupTime
  │   ├── dropTime
  │   ├── monthlyFeeAmount
  │   ├── yearlyFeeAmount (computed on frontend)
  │   ├── parentInfo: { name, phone1, phone2, relation }
  │   └── notes
  │
  ├── /feePayments/{paymentId}
  │   ├── studentId
  │   ├── profileId
  │   ├── amountPaid
  │   ├── paymentMethod (cash|upi|cheque|bank_transfer)
  │   ├── paymentDate
  │   ├── note
  │   └── recordedBy (mom/dad)
  │
  ├── /batches/{batchId}
  │   ├── profileId
  │   ├── school
  │   ├── pickupTime
  │   ├── dropTime
  │   └── label
  │
  └── /schools/{schoolId}
      ├── name
      └── address (optional)
```

## Setup Instructions

### Prerequisites

- **Node.js** (v16+) and npm installed
- **Firebase Account** (free tier is sufficient)
- A **modern browser** for testing

### 1. Install Dependencies

```bash
cd financial-analysis-app
npm install
```

### 2. Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click **"Create a project"**
3. Name it (e.g., "van-service-app")
4. Disable Google Analytics (optional)
5. Click **"Create project"**

### 3. Set Up Firebase Services

#### A. Enable Authentication

1. In Firebase Console → **Authentication**
2. Click **"Get started"**
3. Enable **Email/Password** provider
4. Click **"Enable"** and **"Save"**

#### B. Create Firestore Database

1. In Firebase Console → **Firestore Database**
2. Click **"Create database"**
3. Start in **Test mode** (for development)
4. Choose a region close to your users
5. Click **"Create"**

⚠️ **Important**: After testing, update security rules (see step 4)

#### C. Get Firebase Config

1. In Firebase Console → **Project Settings** (gear icon)
2. Under **Your apps**, find your web app (or create one)
3. Copy the config object:

```javascript
{
  apiKey: "...",
  authDomain: "...",
  projectId: "...",
  storageBucket: "...",
  messagingSenderId: "...",
  appId: "..."
}
```

### 4. Configure Environment Variables

Create a `.env` file in the project root:

```env
VITE_FIREBASE_API_KEY=YOUR_API_KEY
VITE_FIREBASE_AUTH_DOMAIN=YOUR_AUTH_DOMAIN
VITE_FIREBASE_PROJECT_ID=YOUR_PROJECT_ID
VITE_FIREBASE_STORAGE_BUCKET=YOUR_STORAGE_BUCKET
VITE_FIREBASE_MESSAGING_SENDER_ID=YOUR_MESSAGING_SENDER_ID
VITE_FIREBASE_APP_ID=YOUR_APP_ID
```

Then update `src/config/firebase.js` to use environment variables:

```javascript
const firebaseConfig = {
  apiKey: import.meta.env.VITE_FIREBASE_API_KEY,
  authDomain: import.meta.env.VITE_FIREBASE_AUTH_DOMAIN,
  projectId: import.meta.env.VITE_FIREBASE_PROJECT_ID,
  storageBucket: import.meta.env.VITE_FIREBASE_STORAGE_BUCKET,
  messagingSenderId: import.meta.env.VITE_FIREBASE_MESSAGING_SENDER_ID,
  appId: import.meta.env.VITE_FIREBASE_APP_ID,
};
```

### 5. Deploy Security Rules

1. In Firebase Console → **Firestore Database** → **Rules** tab
2. Copy the content from `firestore.rules` file
3. Paste into the rules editor
4. Click **"Publish"**

### 6. Run Development Server

```bash
npm run dev
```

The app will start at `http://localhost:5173/` (or another port if 5173 is busy).

### 7. Test the App

1. Open http://localhost:5173/
2. Create an account with any email and password
3. Select **Dad** or **Mom** profile
4. Add a school first (via Batches or directly in Student form)
5. Add students with their details
6. Record payments and view fee tracking

## Deployment to Firebase Hosting

### Prerequisites

- Firebase CLI installed: `npm install -g firebase-tools`
- Logged into Firebase: `firebase login`

### Steps

1. **Build the app:**
   ```bash
   npm run build
   ```
   This creates a `dist/` folder with production-ready files.

2. **Initialize Firebase Hosting:**
   ```bash
   firebase init hosting
   ```
   - Choose your Firebase project
   - For "Public directory" → enter `dist`
   - For "Single-page app" → choose `yes`
   - Don't overwrite `dist/index.html`

3. **Deploy:**
   ```bash
   firebase deploy --only hosting
   ```

4. **Get your public URL:**
   The CLI will show your hosting URL. Share this link with Mom and Dad!
   Example: `https://van-service-app-xyz123.web.app`

## Usage Guide

### For First-Time Setup

1. **Create Schools** (if not auto-created):
   - Go to Students page
   - While adding a first student, schools can be added on-the-fly

2. **Add Students**:
   - Dashboard → "Add Student" or Students → "Add Student"
   - Fill all details including parent contact info
   - Set monthly fee (yearly is auto-calculated)

3. **Create Batches** (Optional):
   - Organize students by pickup time and school
   - Helps with logistical planning

### Recording Payments

1. **On Student Detail Page**:
   - Click **"Record Payment"**
   - Enter amount (can be any value, not just monthly)
   - Choose payment method (Cash, UPI, Cheque, Bank Transfer)
   - Add optional note (e.g., "Advance for 3 months", "Cheque #4521")
   - Click **"Record Payment"**

2. **View Payment History**:
   - Scroll down to see all payments for this student
   - Delete mistaken entries with the trash icon

### Switching Profiles

- **Navbar** → Click **"Switch to Mom"** or **"Switch to Dad"**
- All data immediately filters to the selected profile
- Selection is saved in browser (reload and it remembers)

### Viewing Fee Overview

- **Dashboard** → "Fee Overview" or **Fees** in sidebar
- See all students with:
  - Total yearly fee expected
  - Amount collected so far
  - Pending amount
  - Progress bar with percentage
  - Filter by: All | Has Pending | Fully Paid | Advance

## Security & Privacy

✅ **Data Isolation**: Each user's data is only visible to them
✅ **Profile Filtering**: Mom and Dad's students are completely separate
✅ **Firestore Rules**: Enforced at the database level (see `firestore.rules`)
✅ **Authentication Required**: All data access requires login
✅ **No Personal Data Export**: No bulk export of student/parent data to external services

## Tips & Best Practices

1. **Backup**: Firestore automatically backs up your data. No manual backups needed.

2. **Phone Numbers**: Always store in `+91 XXXXXXXXXX` format for Indian numbers.

3. **Payment Notes**: Use meaningful notes:
   - "Advance for Jun-Aug"
   - "Cheque #1234 bounced"
   - "Partial payment (₹500 of ₹1200)"

4. **Monthly Reviews**: Each month, review the Fee Overview to identify pending dues.

5. **Sharing the Link**: The Firebase Hosting URL is shareable. Both can access from different devices simultaneously.

## Troubleshooting

### App Shows Blank/Won't Load

- Check browser console (F12) for errors
- Ensure Firebase config is correct
- Clear browser cache: Ctrl+Shift+Delete → Clear all

### Can't Login

- Check that Email/Password auth is enabled in Firebase
- Try creating a new account first (first account auto-creates)

### Changes Not Syncing Across Devices

- Refresh the page
- Check internet connection
- Ensure both profiles are logged into the same account
- Check Firestore rules are deployed correctly

### "Permission Denied" Errors

- Log out and log back in
- Check Firestore rules in Firebase Console
- Ensure the rule deployment was successful

## Performance Optimization

- **Firestore Indexes**: Auto-created on first query. No manual setup needed.
- **Offline Mode**: Enabled by default via `enableIndexedDbPersistence`
- **Lazy Loading**: Pages only load data as needed
- **Real-time Listeners**: Automatically unsubscribe when components unmount

## Future Enhancement Ideas

- 📱 Mobile app (React Native)
- 📧 Email notifications for pending dues
- 📊 Advanced reports and analytics
- 🗓️ Calendar view for batches
- 🔔 Push notifications
- 📥 Bulk student import (CSV)
- 💳 Online payment integration (Razorpay/Stripe)
- 👤 Role-based access (e.g., admin, student, parent)

## Support & Feedback

For issues or feature requests:
1. Check the troubleshooting section above
2. Review Firebase documentation: https://firebase.google.com/docs/firestore
3. Check React Router docs: https://reactrouter.com/

## License

This project is provided as-is for use by the school van service business.

---

**Happy transporting! 🚐💨**
