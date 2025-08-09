# Personal Development of Dopamine — Full App (Demo)

## Features included
- Firebase Auth (Email + Google)
- Firestore for user profiles, moods, leaderboard, public dashboard points
- Storage for avatars
- Public Dashboard, Personal Dashboard, Profile, Leaderboard
- Theme toggle (light/dark)
- Tailwind CSS

## Setup (local)
1. Unzip the project.
2. Run:
   npm install
   npm run dev
3. Create a Firebase project and enable:
   - Authentication: Email/Password, Google
   - Firestore (in native mode)
   - Storage
4. Replace `src/firebase.js` config with your Firebase project's config.
5. Optional: seed Firestore collection `publicDashboard/stats/points` with documents:
   { date: '2025-08-01', activeUsers: 120, avgScore: 56 }

## Vercel deploy
1. Create a Vercel account.
2. Push this repo to GitHub.
3. Import project in Vercel and set environment variables (if any).
4. Vercel will run `npm install` and `npm run build` automatically.

## Notes
- This is a focused starter app. For production you should add validation, security rules in Firestore, and restrict storage reads/writes appropriately.
- If you want, I can push this to a GitHub repo for you and create a Vercel project with one-click deploy instructions.
