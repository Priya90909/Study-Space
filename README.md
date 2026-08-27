# Studyspace 📚

### Academic Progress Tracker for Dual-Degree Students

> A personal academic tracker built to organize and monitor progress across two demanding programs — Scaler School of Technology and IIT Madras — with daily study logging, streaks, and a contribution heatmap.

🔗 **Live Demo:** https://studyspace-eight.vercel.app *(update with your actual live link)*
📁 **GitHub:** https://github.com/Priya90909/Study-Space

---

## Problem Statement

Tracking academic performance and study consistency across two separate degree programs is hard to manage with scattered notes or spreadsheets. There's no single place to log daily study sessions, see consistency over time, or track scores across both institutions side by side.

**Studyspace solves this** by giving a single dashboard to log study sessions, track streaks, and record scores across both Scaler and IITM terms — all synced securely to your account.

---

## Features

### 🔐 Authentication
Google Authentication via Firebase Auth for secure, persistent sign-in.

### 📅 Daily Study Logging
Log what you studied each day, which subjects you covered, and how many questions you solved — building a running history of your consistency.

### 🔥 Streaks & Stats
Tracks current streak, best streak, 30-day study rate, and total active days to keep you accountable.

### 🗓️ Contribution Heatmap
A GitHub-style heatmap visualizing study activity across the last 12 months.

### 📊 Score Tracking (Scaler + IITM)
Log and edit term-by-term scores across all 4 years for both Scaler School of Technology and IIT Madras, side by side.

### 🏆 Milestones & Wins
26+ unlockable milestones (streak length, total questions solved, scores entered, etc.) plus a personal wins log for achievements outside the app.

### ☁️ Real-time Sync
Data syncs live via Firestore with offline persistence, so progress is available across devices.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18 (via CDN, no build step) |
| Auth | Firebase Authentication (Google Sign-In) |
| Database | Firebase Firestore |
| Styling | Custom CSS-in-JS |
| PWA | Web App Manifest + Service Worker |
| Deployment | Vercel |

---

## Security

Firestore access is restricted with security rules requiring authentication and matching user ID, so each user can only read/write their own data:

```
match /users/{userId}/{document=**} {
  allow read, write: if request.auth != null && request.auth.uid == userId;
}
```

---

## About

Built as a personal tool to stay consistent while managing two academic programs at once — Scaler School of Technology and IIT Madras.
