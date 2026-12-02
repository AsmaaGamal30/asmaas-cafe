# كافيه أسماء · Asmaa's Café

A cozy winter café you walk into in the browser: make a character, order a hot chocolate or an Egyptian winter drink (sahlab, halabessa, helba), watch it being made step by step with real amounts, then sit at a table for 2–5 people and chat live with whoever else is there.

Arabic and English, right-to-left by default.

**Live:** https://asmaagamal30.github.io/asmaas-cafe/

## Screenshots

| | |
|---|---|
| ![Storefront at night](docs/screenshots/1-storefront.jpg) | ![Character creator](docs/screenshots/2-character.jpg) |
| **The storefront.** Live count of people and open tables. | **Make your character.** Name, look, clothes and an accessory. |
| ![Ordering with add-ons](docs/screenshots/3-order.jpg) | ![Drink being made](docs/screenshots/4-making.jpg) |
| **Order.** The clear cup updates as you pick add-ons. | **Watch it being made**, step by step with real amounts. |
| ![The hall](docs/screenshots/5-hall.jpg) | ![At a table](docs/screenshots/6-table.jpg) |
| **The hall.** Only tables with free seats are shown. | **At a table.** Everyone's real drink, live chat, a timer. |

## How it works

- **Static site** on GitHub Pages: a single `index.html`, no build tools.
- **Firebase Realtime Database** (free Spark plan) for the live parts:
  - `presence/<uid>/<tab>`: each open tab's character, name, drink and seat. Removed automatically when the tab closes (`onDisconnect`).
  - `online/<uid>/<tab>`: one entry per open tab, used to keep the café under 95 connections.
  - `chats/<table>/<message>`: table chat. Messages older than 6 hours are cleaned up.
- **Anonymous sign-in**: visitors don't need an account.
- Tables are built from who is sitting where. There is always a free table of each size; when one fills up a new copy opens, up to 100 tables.
- When someone leaves a table, their messages show as "this message is from someone who left the table".
- Without Firebase settings the page runs as a demo with pretend guests.

## Security

- **No keys in the repository.** `firebase-config.js` is git-ignored. The deploy workflow (`.github/workflows/pages.yml`) writes it at deploy time from the `FIREBASE_CONFIG` repository secret.
- A Firebase web config always reaches the visitor's browser; that is how Firebase web apps work. What protects the data is:
  - **Database rules** (`database.rules.json`): people can only write their own seat and their own messages; names are capped at 16 characters and messages at 400; table names must match the real pattern; nobody can read the whole database.
  - **API key restricted** in Google Cloud to this site's address only.
- **Content Security Policy** on the page: scripts only from the page itself, Firebase and Google Fonts; no plugins, no framing of other sites. The inline script is pinned by its SHA-256 hash, so if you edit it, update the hash in the CSP meta tag.
- **Quiet console**: no app logging, Firebase logging is silenced.
- Names and messages from other people are always inserted as plain text.

## Setting up (one time)

### 1. Firebase

1. [console.firebase.google.com](https://console.firebase.google.com) → **Add project** (Google Analytics not needed).
2. **Security → Authentication → Get started → Sign-in method → Anonymous → Enable**.
3. **Databases and storage → Realtime Database → Create database** → **Start in locked mode**.
4. **Rules** tab → paste `database.rules.json` → **Publish**.
5. **Project Overview → Add app → Web (`</>`)** → register (no Firebase Hosting) → keep the `firebaseConfig` values for step 2.
6. **Authentication → Settings → Authorized domains** → add `asmaagamal30.github.io`.

### 2. GitHub secret

Run this and paste the config as one JSON object when asked
(`{"apiKey":"…","authDomain":"…","databaseURL":"…","projectId":"…","appId":"…"}`):

```bash
gh secret set FIREBASE_CONFIG --repo AsmaaGamal30/asmaas-cafe
```

Then re-run the **Deploy to GitHub Pages** workflow from the Actions tab (or push any commit).

### 3. Lock the API key to the site

[Google Cloud console](https://console.cloud.google.com/apis/credentials) (project `asmaas-cafe`) → **APIs & Services → Credentials** → the browser API key → **Application restrictions: Websites** → add `https://asmaagamal30.github.io/*` (and `http://localhost:8765/*` for local testing) → **Save**.

### Local development

Copy `firebase-config.example.js` to `firebase-config.js` (git-ignored), fill it in, and serve the folder, for example `python3 -m http.server 8765`.

## Free plan limits (Spark)

About 100 connections at the same time, 1 GB stored, 10 GB downloaded per month; nothing is billed.

The café keeps itself under that: every open tab registers in `online/`, and when 95 are connected a new visitor sees "the café is full" and is let in automatically when a spot opens (checked every minute). A tab left in the background for 5 minutes gives up its spot until it is opened again.

## Built by

**Asmaa Gamal** · Backend Engineer
[LinkedIn](https://www.linkedin.com/in/asmaagamal30/) · [GitHub](https://github.com/AsmaaGamal30) · [X](https://x.com/AsmaaGamal30)
