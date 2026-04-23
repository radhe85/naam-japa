# 🕉️ Naam Japa — Sacred Chant App

A beautiful mobile-first web app for spiritual chanting (Naam Japa) with Firebase backend.

## ✨ Features
- Sacred chant counter with haptic feedback
- Dark & Light mode (cosmic purple / warm cream theme)
- Firebase Authentication (Email + Google)
- Firestore sync — saves your chant history across devices
- Weekly Competition leaderboard (Pro users)
- Motivational quotes & streak tracking
- Fully offline-capable (PWA-ready)

## 🚀 Live Demo
> Deploy via GitHub Pages — see setup below

## 🔧 Setup & Firebase Configuration

1. Go to [Firebase Console](https://console.firebase.google.com)
2. Create a new project
3. Enable **Authentication** (Email/Password + Google)
4. Enable **Firestore Database**
5. Copy your Firebase config and replace in `index.html`:

```js
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

## 📦 Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)` folder
4. Your app will be live at `https://YOUR_USERNAME.github.io/REPO_NAME`

## 🔒 Firestore Security Rules (recommended)

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    match /weekly_competitions/{weekId}/scores/{userId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

## 🛠️ Tech Stack
- Vanilla HTML / CSS / JavaScript
- Firebase Auth & Firestore
- Google Fonts (Cinzel Decorative, Plus Jakarta Sans, Noto Sans Devanagari)

## 🙏 License
Free to use for spiritual & personal projects.
