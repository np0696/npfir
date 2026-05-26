# Neel Fit Macro Cloud V7 Setup

This version keeps the Neel Fit Macro style and adds:
- Firebase Email/Password login
- Firestore cloud saving
- automatic sync after every change
- local + cloud merge on sign-in
- weak / medium / strong password meter

## Steps
1. Firebase Console > Create project.
2. Project Overview > Web icon `</>` > Register app > copy config.
3. Open `firebase-config.js`.
4. Paste your config and change `FIREBASE_ENABLED` from `false` to `true`.
5. Authentication > Sign-in method > Email/Password > Enable.
6. Authentication > Settings > Authorized domains > add your Netlify domain.
7. Firestore Database > Create database > Production mode.
8. Firestore Rules > paste `firestore.rules` > Publish.
9. Redeploy the folder to Netlify.

If account creation fails, copy the exact Firebase error code from the alert.


## V8 live status
This version adds a live connection pill: green = signed in and synced, yellow = saving/reconnecting/config issue, red = offline/sync error, gray = signed out. Auto sync runs after every data change with a short debounce to avoid excessive Firebase writes and battery drain.
