# 📚 Documentation Index

**Start here:** [QUICKSTART.md](QUICKSTART.md) (5 min read)

## Quick Navigation

### Getting Started
- 🚀 [QUICKSTART.md](QUICKSTART.md) - **Start here!** (5 min)
- 📖 [README.md](README.md) - Full overview and features (15 min)
- 🔧 [FIREBASE_SETUP.md](FIREBASE_SETUP.md) - Configure Firebase (15 min, step-by-step)

### Deployment & Operations
- 🌐 [DEPLOYMENT.md](DEPLOYMENT.md) - Deploy to Firebase Hosting (10 min)
- 💾 [DATA_MANAGEMENT.md](DATA_MANAGEMENT.md) - Data tracking and analytics (20 min)

### Reference
- 📋 [PROJECT_SUMMARY.md](PROJECT_SUMMARY.md) - What's been built (5 min)
- 🎨 [firestore.rules](firestore.rules) - Security rules (technical)

---

## Reading Guide by Goal

### "I just want to get it running"
Read in this order:
1. QUICKSTART.md (5 min)
2. FIREBASE_SETUP.md (15 min)
3. Run: `npm run dev`

### "I want to understand the app"
Read in this order:
1. QUICKSTART.md (5 min)
2. README.md (15 min)
3. PROJECT_SUMMARY.md (5 min)

### "I want to deploy to the web"
Read in this order:
1. QUICKSTART.md (5 min)
2. FIREBASE_SETUP.md (15 min)
3. DEPLOYMENT.md (10 min)
4. Run: `npm run build && firebase deploy`

### "I want to manage data efficiently"
Read in this order:
1. README.md (15 min)
2. DATA_MANAGEMENT.md (20 min)
3. Use the app with best practices

---

## Setup Checklist

- [ ] Node.js installed (v16+)
- [ ] Firebase account created
- [ ] Run: `npm install`
- [ ] Followed FIREBASE_SETUP.md
- [ ] Created .env file with Firebase config
- [ ] Run: `npm run dev`
- [ ] App running at http://localhost:5173
- [ ] Can create account and login
- [ ] Can add student and record payment

---

## Key Commands

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Deploy to Firebase Hosting
firebase deploy --only hosting

# View deployment status
firebase hosting:channel:list
```

---

## File Descriptions

| File | Purpose |
|------|---------|
| QUICKSTART.md | 5-minute start guide |
| README.md | Complete documentation |
| FIREBASE_SETUP.md | Step-by-step Firebase config |
| DEPLOYMENT.md | How to deploy to web |
| DATA_MANAGEMENT.md | Data tracking guide |
| PROJECT_SUMMARY.md | What's been built |
| firestore.rules | Firestore security rules |
| firebase.json | Firebase hosting config |
| .env.example | Environment variable template |
| setup.sh / setup.bat | Automated setup scripts |

---

## Need Help?

**Problem**: App won't start after `npm run dev`
**Solution**: Check FIREBASE_SETUP.md - ensure .env file is correct

**Problem**: Can't login
**Solution**: Check FIREBASE_SETUP.md Step 2 - ensure Email/Password auth is enabled

**Problem**: Real-time updates not working
**Solution**: Check FIREBASE_SETUP.md Step 6 - ensure Firestore rules are deployed

**Problem**: Want to deploy to the web
**Solution**: Follow DEPLOYMENT.md step by step

**Problem**: Not sure how to manage data
**Solution**: Read DATA_MANAGEMENT.md for all data tracking tips

---

## Files You Need to Edit

1. **.env** - Add your Firebase credentials (most important!)
   - Copy from .env.example
   - Fill in values from Firebase Console

That's it! Everything else is pre-configured.

---

## Technology Stack Used

| Layer | Tech |
|-------|------|
| Frontend | React 18 + Vite |
| Styling | Tailwind CSS |
| Routing | React Router v6 |
| Database | Firebase Firestore |
| Authentication | Firebase Auth |
| Hosting | Firebase Hosting |
| Icons | Lucide React |
| Notifications | React Toastify |

---

## What the App Does

✅ Manages student records
✅ Tracks fee payments  
✅ Separate profiles for Mom & Dad
✅ Real-time sync across devices
✅ Works on mobile & desktop
✅ Offline-first capability

---

## What's Next

1. Read QUICKSTART.md
2. Follow FIREBASE_SETUP.md
3. Run `npm run dev`
4. Test the app
5. Share the link with Mom & Dad when deployed!

---

**Let's get started!** 🚀
