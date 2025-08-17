# PEAKPLAYR Scoreboard

Single‑page scoreboard for matchday: clock, goals (incl. own goals), substitutions, yellow/red cards, and exportable match reports.  
**Works fully offline**. Optional **live viewer** via Firebase Realtime Database.

## Files

- `index.html` — Landing page with links.
- `coach_offline_or_live_cards_export_two_buttons.html` — Coach controller (offline by default; live optional).
- `viewer_live_requires_setup.html` — Read‑only viewer (needs Firebase keys to receive live updates).
- `firebase.rules.json` — Starter database rules for quick trials.

## Quick start (GitHub Pages)

1. Create a repo (e.g., `peakplayr-scoreboard`), upload these files, commit.
2. Repo **Settings → Pages** → set Source to `main` branch, root (`/`).
3. Your site will be published at:  
   `https://YOUR-USERNAME.github.io/REPO-NAME/`

### URLs to share
- Coach: `/coach_offline_or_live_cards_export_two_buttons.html`
- Viewer: `/viewer_live_requires_setup.html`

## Offline mode (no setup)

Open the **coach** page. You’ll see “Offline mode”. Everything works immediately and persists locally:  
- Start/Pause/Resume/Reset clock (green dot when playing).  
- Add **Goals** (team or **Own Goal – Number X**; minute auto in brackets).  
- Add **Substitutions** (OFF → ON).  
- Add **Yellow/Red** cards (per team buttons).  
- **Undo** last event (Ctrl+Z supported).  
- **Export** text report + CSV.

## Enable live viewer (Firebase)

> Only needed if you want parents to see live updates in the viewer.

1. Create a Firebase project → **Build → Realtime Database** (test mode for trial).  
2. **Authentication → Sign-in method → enable Anonymous**.  
3. Add a **Web app** and copy your config.  
4. Paste the config into **both HTML files** where it says `PASTE_...`:
   ```js
   const firebaseConfig = {{ apiKey: "...", authDomain: "...", databaseURL: "...", projectId: "...", storageBucket: "...", messagingSenderId: "...", appId: "..." }};
   ```
5. Database **Rules**: paste the contents of `firebase.rules.json` (or copy below) into Realtime Database Rules and **Publish**.
6. Coach opens coach page → enter a simple **room code** (e.g., `LIONSU12`) → **Connect**.  
7. Parents open the viewer → enter the **same room code** → they’ll see live updates.

### Suggested rules (starter)
See `firebase.rules.json` in this repo, which contains:
```json
{{
  "rules": {{
    ".read": true,
    "rooms": {{
      "$roomId": {{
        ".write": "(!data.exists() && newData.child('hostUid').val() === auth.uid) || data.child('hostUid').val() === auth.uid"
      }}
    }}
  }}
}}
```
This makes the **first writer** the room owner; only that device can modify that room. Viewers can read.

## Troubleshooting

- **Viewer shows nothing:** coach didn’t connect live / wrong room code / Firebase keys missing.  
- **Can’t write to DB:** Anonymous sign‑in not enabled or rules not published.  
- **Corporate Wi‑Fi blocks**: Some networks block `gstatic` (Firebase CDN). Try mobile hotspot.  
- **Live not required?** Use offline mode — it’s fully functional.

## Updating

- Replace the coach/viewer HTML files with new versions and commit.  
- GitHub Pages updates automatically within a minute.

— Generated 2025-08-17T19:52:42.453974Z
