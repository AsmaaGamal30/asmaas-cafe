# كافيه أسماء · Asmaa's Café

A cozy winter café you walk into in the browser: make a character, order a hot chocolate or an Egyptian winter drink (sahlab, halabessa, helba), watch it being made step by step with real amounts, then sit at a table for 2–5 people and chat live with whoever else is there.

Arabic and English, right-to-left by default.

## How it works

- **Static site** on GitHub Pages: a single `index.html`, no build step.
- **Firebase Realtime Database** (free Spark plan) for the live parts:
  - `presence/<uid>/<tab>`: each open tab's character, name, drink and seat. Removed automatically when the tab closes (`onDisconnect`).
  - `online/<uid>/<tab>`: one entry per open tab, used to keep the café under 95 connections.
  - `chats/<table>/<message>`: table chat. Messages older than 6 hours are cleaned up by the clients.
- **Anonymous sign-in**: visitors don't need an account.
- Tables are derived from who is sitting where. There is always a free table of each size; when one fills up a new copy opens, up to 100 tables.
- When someone leaves a table, their messages show as "this message is from someone who left the table".
- Without Firebase settings the page runs as a demo with pretend guests.

## Setting up Firebase (one time)

1. Open [console.firebase.google.com](https://console.firebase.google.com) → **Add project** (Google Analytics not needed).
2. **Build → Authentication → Get started → Sign-in method → Anonymous → Enable**.
3. **Build → Realtime Database → Create database** → pick a location → **Start in locked mode**.
4. In the database's **Rules** tab, paste the contents of `database.rules.json` and **Publish**.
5. **Project settings → General → Your apps → Web (`</>`)** → register an app (no Firebase Hosting) and copy the `firebaseConfig` values into `firebase-config.js`.
6. **Authentication → Settings → Authorized domains** → add `asmaagamal30.github.io`.

The values in `firebase-config.js` are meant to be public; the database rules are what protect the data.

## Free plan limits (Spark)

About 100 connections at the same time, 1 GB stored, 10 GB downloaded per month; nothing is billed.

The café keeps itself under that: every open tab registers in `online/`, and when 95 are connected a new visitor sees "the café is full" and is let in automatically when a spot opens (checked every minute). A tab left in the background for 5 minutes gives up its spot until it is opened again.

## Built by

**Asmaa Gamal** · Backend Engineer
[LinkedIn](https://www.linkedin.com/in/asmaagamal30/) · [GitHub](https://github.com/AsmaaGamal30) · [X](https://x.com/AsmaaGamal30)
