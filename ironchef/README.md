# Troop 13 Iron Chef
Static website for GitHub Pages. No Netlify or build step needed.

## Preview
Serve this directory with `python3 -m http.server 8000` and visit `http://localhost:8000/?view=admin&demo`. Demo mode stores data in this browser only; it is not connected to Firebase. Open judging in the dashboard, then navigate to Judging. Use any access code in demo mode. Do not use demo mode at the event.

## Firebase setup
1. Create a separate Firebase project. Register a web app and paste its config into config.js. Enable Firestore and Authentication (Anonymous and Google). Add www.troop13pa.com to Authentication > Settings > Authorized domains.
2. Publish the included firestore.rules in Firestore > Rules. Do not use test mode rules.
3. In Firestore Data create collection `event`, document `settings`, fields `round` (number, -1), `teams` (array of two strings, Team 1 and Team 2). Create document `private` in the same collection with field `code` (string, choose a long random event code). Create document `board` with `visible` (boolean, false).
4. Upload the contents of this folder to `ironchef/` in your GitHub Pages repository. Visit `/ironchef/?view=admin`, sign in with Google. The app displays your UID until authorized. In Firebase console create collection `admins`, document ID equal to your UID, with field `enabled` (boolean true). Repeat for Chad after he signs in. Reload. Only create documents for verified administrators; existence grants access.
5. Open a round. Test on a separate phone at `/ironchef/` using the event code. Submit a full test scorecard, check the dashboard, then delete the test record. Test closing judging, editing, bonuses, publishing and hiding, and CSV export before the event. Print or share the judge URL and code at the hall. A browser can submit once per round; admins can enter extra paper cards. The event code is a shared access gate, not strong individual identity verification. Clearing browser data can bypass the per-browser limit, so monitor submissions.

## URLs
- `/ironchef/` judges
- `/ironchef/?view=admin` administrators
- `/ironchef/?view=board` public display (only published snapshots)

Scores average complete paired cards; dinner doubles; bonus points add to totals. Tiebreakers and standalone results are recorded separately and do not automatically decide a tied winner. Hosts decide the tie. CSV exports individual scores and challenges. Internet is required for live submissions; use paper backups if unavailable. The Firebase configuration is public by design; never include service-account keys. Rules and integration need testing in your actual Firebase project before live use. Do not reuse the same project for unrelated private data.
