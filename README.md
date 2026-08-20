# Mochi Partnership PWA v2

Offline-first PWA for a two-person 50/50 mochi business.

## Features
- PWA installability
- Offline storage with IndexedDB
- Optional Firebase Authentication + Firestore sync
- Two partners can share the same business
- Expenses, sales, production, inventory and settlements
- Sync queue for offline changes
- Import/export JSON backup
- GitHub Pages friendly

## Firebase setup
1. Create a Firebase project.
2. Enable Authentication > Email/Password.
3. Create a Firestore database.
4. Copy `firebase-config.example.js` to `firebase-config.js`.
5. Fill in your Firebase web app config.
6. Deploy the repository through GitHub Pages.

For a production app, add Firestore Security Rules so users can only read/write businesses where they are members.

## Important
The Firebase config used by browser apps is not a password. Security must come from Authentication and Firestore Security Rules. Never put service-account private keys in this project.
