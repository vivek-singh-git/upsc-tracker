# UPSC Daily Tracker

Mobile-first daily tracker for UPSC preparation with:

- Live exam countdown & milestone tracker
- Subject-wise class progress (GS1–GS4, Prelims, CSAT, Essay, Optional)
- Daily checklist & timetable (Full-Time / Working modes)
- 1-3-7 spaced revision cycle with MCQ accuracy tracking
- **Offline-first `localStorage` persistence + optional Firebase Cloud Sync** (Google Sign-In or Guest Anonymous sync via Cloud Firestore)
- Automated **GitHub Pages** deployment via GitHub Actions

## Live Site

`https://vivek-singh-git.github.io/upsc-tracker/`

## Deployment (GitHub Actions)

Every push to `main` triggers [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which builds `_site/` and deploys it to GitHub Pages.

Repository **Settings → Pages → Build and deployment → Source** must be set to **GitHub Actions**.

## Firebase Setup & Secrets

The workflow automatically injects `firebase-config.js` from these GitHub Actions repository secrets (if configured):

- `FIREBASE_API_KEY`
- `FIREBASE_AUTH_DOMAIN`
- `FIREBASE_PROJECT_ID`
- `FIREBASE_STORAGE_BUCKET`
- `FIREBASE_MESSAGING_SENDER_ID`
- `FIREBASE_APP_ID`

### Firebase Console Checklist

1. Enable **Cloud Firestore** and deploy [`firestore.rules`](firestore.rules).
2. Enable **Authentication** sign-in providers (**Google** and/or **Anonymous**).
3. Add `vivek-singh-git.github.io` under **Authentication → Settings → Authorized domains**.
