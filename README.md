# Ludo 2v2 Online (starter MVP)

## Included
- One HTML file; no build step.
- Firebase Anonymous Authentication + Realtime Database.
- Create/join 6-character rooms from separate phones.
- Team A controls Red + Yellow; Team B controls Green + Blue.
- Shared live state, dice, token movement, capture, safe squares, exact finish, six/capture/home bonus turns.

## Important gameplay note
This is a playable starter implementation, not a fully certified reproduction of every regional Ludo rule. The board uses a circular 52-space track rather than the conventional cross-shaped Ludo board. Before public release, add stricter server-side validation (Cloud Functions or trusted backend), reconnect/room-expiry handling, and test on multiple devices. The database rules below are intentionally simple for a private prototype and allow any signed-in user to write room data; do not use them for a public competitive game.

## Firebase setup
1. Create a Firebase project at https://console.firebase.google.com/.
2. Add a Web app and copy its Firebase config into `index.html` (`firebaseConfig`).
3. Authentication > Sign-in method > enable **Anonymous**.
4. Realtime Database > Create database.
5. In Realtime Database Rules, paste `database.rules.json` and publish. These rules are prototype-only; they are not cheat-resistant.
6. Host `index.html` on Firebase Hosting or another HTTPS static host. ES modules and clipboard access need a secure context.

## Firebase Hosting quick deploy
Install Node.js, then:
```bash
npm install -g firebase-tools
firebase login
cd ludo-2v2
firebase init hosting
# Select the existing Firebase project; set public directory to .; configure as single-page app: No
firebase deploy --only hosting
```
If the CLI asks whether to overwrite `index.html`, choose **No**.

## Play
Open the deployed HTTPS URL on Phone 1 and tap **Create room**. Share the code. Phone 2 opens the same URL, enters the code, and taps **Join room**. The room creator is Team A (Red + Yellow); the joiner is Team B (Green + Blue).
