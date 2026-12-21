# Video Walkthrough — Recording Script

**Presenter:** Samer  
**Machine:** Katana (Fedora, zsh)  
**Audience:** developers evaluating the OpenBelfry Next.js starter  
**Target length:** 5–6 minutes  
**Format:** 1920×1080, 30 fps, screen capture plus voice-over

This script covers the full path: clone → `.env.local` → `npm run dev` → landing page → demo session → **Sign in with Belfry** → dashboard → **Export CSV/JSON** → tests and build.

---

## Before recording (5-minute setup, not filmed)

1. **Close distractions.** Quit chat and mail apps, enable Do Not Disturb, and close personal browser tabs.
2. **Use a clean browser window** at 100% zoom with no extensions that inject toolbars. Use a separate browser profile if possible.
3. **Clear old downloads** so the terminal reveal shows only files from this take:
   ```bash
   mkdir -p ~/Downloads/_keep && mv ~/Downloads/belfry-* ~/Downloads/_keep/ 2>/dev/null || true
   ```
4. **Prepare the terminal.** Font size 16–18, window roughly 1440×900, no transparency. Use a split or a second terminal window so the browser and terminal can both be shown.
5. **Set the repository URL.** If the repository is not at the GitHub URL shown below, export the real clone URL before recording:
   ```bash
   export REPO_URL="https://github.com/openbelfry/openbelfry-nextjs-starter.git"
   ```
6. **Real sign-in cutaway (optional).** If you plan to show a live sign-in, confirm you have a test member account and know whether the app is already approved. Never show a real e-mail inbox, a real 6-digit code, or a real `bunker://` credential on camera. If no approved test account is available, use the fallback in Scene 7.
7. **Fresh clone check.** Make sure `~/projects/openbelfry-nextjs-starter` does not already exist:
   ```bash
   ls ~/projects/openbelfry-nextjs-starter 2>/dev/null && echo "remove or rename before recording"
   ```
8. **Dry run once** so `npm install` is warm in the npm cache, then delete the dry-run folder if you want the install to look brand new (the install will still be fast).

---

## Scene 1 — Cold open (0:00–0:15)

**Screen:** Browser on the finished landing page at `http://localhost:3000` (from the dry run), or a title card reading “OpenBelfry Next.js Starter — Sign in with Belfry + 1-click Data Export.”

**Narration cue:**

> “This is a production-ready Next.js 15 starter for Sign in with Belfry. In the next five minutes we’ll clone it, configure it, sign in with Belfry’s OAuth 2.0 plus PKCE flow, and export account data as CSV or JSON in one click.”

**Action:** Cut to terminal.

---

## Scene 2 — Clone and configure (0:15–1:10)

**Screen:** Terminal, prompt at `~`.

**Type these commands one block at a time:**

```bash
mkdir -p ~/projects && cd ~/projects
export REPO_URL="https://github.com/openbelfry/openbelfry-nextjs-starter.git"
git clone "$REPO_URL" openbelfry-nextjs-starter
cd openbelfry-nextjs-starter
ls
```

**Show:** The file listing (`README.md`, `package.json`, `src`, `tests`, `.env.example`, and so on).

```bash
cp .env.example .env.local
SECRET=$(openssl rand -hex 32)
sed -i "s/replace-with-32-byte-random-hex/$SECRET/" .env.local
grep -v '^#' .env.local | grep -v '^$' | grep -v '^SESSION_SECRET='
grep '^SESSION_SECRET=' .env.local | sed -E 's/=.*/=<redacted>/'
```

**Expected terminal output (last two commands):**

```text
NEXT_PUBLIC_BELFRY_DOMAIN=valleyofthecommons.com
NEXT_PUBLIC_APP_URL=http://localhost:3000
BELFRY_CLIENT_ID=openbelfry-nextjs-starter
BELFRY_API_URL=
NEXT_PUBLIC_BELFRY_DEMO_MODE=true
SESSION_SECRET=<redacted>
```

**Narration cues:**

> “`.env.example` has everything we need. `NEXT_PUBLIC_BELFRY_DOMAIN` points discovery at `https://valleyofthecommons.com/.well-known/belfry.json`. `NEXT_PUBLIC_APP_URL` is our public origin, so our callback is `http://localhost:3000/api/auth/callback`. The session secret is a random 32-byte value from OpenSSL — in production the app refuses to start a sign-in if it’s missing, still the placeholder, or too short.”

> “Notice we never print the secret itself on screen.”

---

## Scene 3 — Install and start the dev server (1:10–1:55)

**Type:**

```bash
npm install
npm run dev
```

**Expected output:**

- npm finishes with a line like `added 344 packages in 12s`.
- Next.js prints:
  ```text
  ▲ Next.js 15.5.x
  - Local:        http://localhost:3000
  ✓ Ready in ...
  ```

**Narration cues:**

> “There are only three runtime dependencies: Next.js 15, React 19, and React DOM. TypeScript, ESLint, and Vitest are dev dependencies. No auth SDK and no UI framework — the styling is plain modern CSS.”

> “Next.js is ready on localhost:3000. Keep this terminal visible; we’ll come back to it for the downloads and the test run.”

**Action:** Switch to the browser and open `http://localhost:3000`.

---

## Scene 4 — Tour the landing page (1:55–2:30)

**Screen:** Landing page at `http://localhost:3000`.

**Actions and narration cues:**

1. **Hero (5 seconds).** Move the cursor near the headline.
   > “The landing page offers two paths: Sign in with Belfry for the real OAuth flow, and Try Demo Session for exploring everything before the app is approved.”

2. **Connection card (20 seconds).** Point at each row in the dark card on the right.
   > “This card shows the configured domain, client id, authorize and token endpoints, our callback, the API base, and PKCE S256. These are the protocol defaults derived from the domain; at sign-in the app reads them from `/.well-known/belfry.json` and falls back to these if discovery is unreachable.”

3. **How it works (10 seconds).** Scroll to the three step cards.
   > “The flow is three hops: redirect with a PKCE verifier and S256 challenge, exchange the code for a bunker connection and seal it into a signed HttpOnly cookie, then export from the session.”

4. **Approval + export cards (15 seconds).** Scroll to the two-column section.
   > “Localhost callbacks are valid because Belfry allows HTTP for localhost and 127.0.0.1 when it derives the app identity. The first sign-in from an unapproved app still creates a kind 8550 request; an admin approves it with a kind 8551 at `belfry.<domain>/apps`. The right-hand card shows the datasets and export endpoint we’re about to use.”

---

## Scene 5 — Demo session and identity (2:30–3:15)

**Action:** Scroll back to the top. Click **Try Demo Session**. Wait for `/dashboard` to load.

> “The demo button calls `POST /api/auth/demo`, which creates the same signed HttpOnly cookie a real sign-in gets. Demo mode can be switched off with one environment variable, and when it’s off both the button and the endpoint return forbidden.”

**On the dashboard, point at:**

1. **Header badge** — `Demo session` (amber) and the session expiry.
   > “This badge distinguishes a local demo session from a real Belfry sign-in.”
2. **Identity card** — display name, NIP-05, npub, hex pubkey.
   > “We get the member’s npub and hex public key, plus profile metadata and membership badges. Let’s copy the npub.” Click **Copy** next to npub; the button changes to **Copied**.
3. **Bunker connection card** — masked value, then click **Reveal**, then **Hide**, then **Copy URL** (do not paste it anywhere on screen).
   > “Belfry’s token exchange returns a NIP-46 bunker URL. It’s masked by default, can be revealed or copied here, and is stored inside the signed HttpOnly cookie. In the demo it’s an illustrative value, not a live credential — and it is never included in exports or in the JSON API.”

---

## Scene 6 — Passes table (3:15–3:45)

**Action:** Scroll to **Passes & tiers**.

**Point at:** the active row (pass 2041, Steward Circle, active, 240 tokens), the expired row (pass 1187, Community), and the summary “1 active · 2 total.”

**Narration cues:**

> “Pass rows use the same shape as Belfry’s `/api/v1/me`: id, state, tier, start and end dates, payment state, and tokens.”

> “One honest detail: the token exchange itself returns identity and the bunker URL only. Fetching `/api/v1/me` requires a NIP-98 signed request through a NIP-46 client. The starter stops at the bunker URL, so a real sign-in shows an empty state here until you plug in NIP-46 signing. The demo session is populated so we can exercise the table and exports end to end.”

---

## Scene 7 — One-click CSV and JSON export (3:45–4:45)

**Action:** Scroll to **Take your data with you**.

1. **Datasets (15 seconds).** Click **Passes**, then **Profile**, then back to **All data**.
   > “There are three datasets: passes, profile, and all — where all is a flat table with profile columns repeated per pass.”
2. **Field selection and live preview (15 seconds).** With **Passes** selected, uncheck `payment` and `date_start`. Point at the preview updating. Toggle the **JSON** preview tab, then back to **CSV**. Click **Select all** to restore every field.
   > “Every checkbox updates the preview immediately. The browser preview and the download route call the exact same formatter, so what you see is what you download. CSV follows RFC 4180 with CRLF line endings and proper quoting for commas, quotes, and newlines.”
3. **Switch to All data and download (15 seconds).** Click **All data** so every field is selected. Click **Download CSV**, then click **Download JSON**. Let the browser show both downloads finishing.
4. **Verify the files in the terminal (20 seconds).** Switch to the terminal and type:

```bash
ls -lh ~/Downloads/belfry-*
CSV=$(ls -t ~/Downloads/belfry-all-*.csv | head -n 1)
head -n 3 "$CSV" | cat -v
JSON=$(ls -t ~/Downloads/belfry-all-*.json | head -n 1)
python3 -m json.tool "$JSON" | head -n 24
```

**Expected output:**

- Two files with UTC-stamped names, for example `belfry-all-20261221T173531Z.csv` and `belfry-all-20261221T173531Z.json`.
- CSV: a header row plus two data rows, with `^M$` visible at line ends from `cat -v` (CRLF).
- JSON: pretty-printed array of two objects starting with `pubkey`, `npub`, `nip05`, and pass fields.

**Narration cues:**

> “The route sets `Content-Type`, `Content-Disposition: attachment` with a UTC timestamp, and `Cache-Control: no-store`. The bunker URL is deliberately absent from every export.”

---

## Scene 8 — Real Sign in with Belfry (4:45–5:35)

Choose **one** of the two paths.

### Path A — Live sign-in (preferred if an approved test account is ready)

1. Click **Sign out** in the dashboard header. Show the landing page banner “Signed out.”
   > “Sign out clears both local cookies. From the dashboard footer you can also choose to end the central Belfry session, which redirects through `/connect/logout` with a `return_to`.”
2. Click **Sign in with Belfry**. The browser goes to `https://belfry.valleyofthecommons.com/connect/authorize?...`.
3. **Pause for 5 seconds on the Belfry sign-in page.** If the URL bar is readable, point out `client_id`, `redirect_uri`, `state`, `code_challenge`, and `code_challenge_method=S256`.
   > “Our server generated the verifier, challenge, and state, stored them in a signed ten-minute cookie, and redirected here. There’s no client secret.”
4. **Do not show the e-mail inbox or 6-digit code.** If the app is approved, complete sign-in and let Belfry redirect back to `http://localhost:3000/api/auth/callback?code=...&state=...`.
   > “The callback checks state, posts the code and verifier server-side to `/connect/token`, receives the bunker URL, public key, and npub, seals the session, and sends us to the dashboard.”
5. **Show the dashboard badge** now reading `Belfry sign-in`, and point at the passes empty state.
   > “This is a real session. Pass rows stay empty until `/api/v1/me` enrichment is wired through NIP-46, as the empty state explains. The signer URL and discovery metadata are live.”
6. **If the app is not approved yet:** stop on Belfry’s pending screen.
   > “This first attempt just created a kind 8550 approval request. An admin approves it at `belfry.<domain>/apps`, which publishes a kind 8551 event. Then I simply start the sign-in again.”

   Cutaway (optional, 10 seconds): show the admin apps page approving the app, blurring other app names if needed. Return to the landing page and click **Sign in with Belfry** again.

### Path B — Fallback if no live account is available

Stay in the terminal and show the redirect the login route produces:

```bash
curl -sS -o /dev/null -w '%{redirect_url}\n' http://localhost:3000/api/auth/login
```

**Expected output:** a `https://belfry.valleyofthecommons.com/connect/authorize?...` URL containing `client_id`, `redirect_uri`, `state`, a 43-character `code_challenge`, and `code_challenge_method=S256`.

**Narration cue:**

> “Even without completing a live member sign-in on camera, this is the exact authorization URL the starter builds. The state and verifier live in the signed transaction cookie, and the callback validates them before exchanging the code. Once an admin approves the localhost app at `belfry.valleyofthecommons.com/apps`, the full round trip lands on this same dashboard.”

> Do not print the `Set-Cookie` header from this request on camera.

---

## Scene 9 — Tests, build, and close (5:35–6:15)

**Action:** In the terminal, stop the dev server with `Ctrl+C`. Then run:

```bash
npm run typecheck && npm test && npm run lint && npm run build
```

**Expected output:**

- `tsc --noEmit` finishes with no output.
- Vitest reports `Test Files  4 passed (4)` and `Tests  84 passed (84)`.
- ESLint finishes with no output.
- Next.js prints a successful production build and a route table containing `/`, `/dashboard`, `/api/auth/*`, and `/api/belfry/*`.

**Narration cues:**

> “Type checking, 84 tests, linting, and the production build all pass. The tests cover the RFC 7636 PKCE vector, discovery fallback, token exchange with mocked fetch, cookie tampering and expiry, RFC 4180 escaping, every export dataset, and the route handlers end to end.”

> “The README covers environment variables, the protocol in detail, admin approval, export customization, and Vercel and Docker deployment. Thanks for watching.”

**Final shot:** Cut back to the dashboard with the export preview visible, or the landing page.

---

## Quick reference — all commands in order

```bash
# Scene 2
mkdir -p ~/projects && cd ~/projects
export REPO_URL="https://github.com/openbelfry/openbelfry-nextjs-starter.git"
git clone "$REPO_URL" openbelfry-nextjs-starter
cd openbelfry-nextjs-starter
ls
cp .env.example .env.local
SECRET=$(openssl rand -hex 32)
sed -i "s/replace-with-32-byte-random-hex/$SECRET/" .env.local
grep -v '^#' .env.local | grep -v '^$' | grep -v '^SESSION_SECRET='
grep '^SESSION_SECRET=' .env.local | sed -E 's/=.*/=<redacted>/'

# Scene 3
npm install
npm run dev

# Scene 7 (second terminal)
ls -lh ~/Downloads/belfry-*
CSV=$(ls -t ~/Downloads/belfry-all-*.csv | head -n 1)
head -n 3 "$CSV" | cat -v
JSON=$(ls -t ~/Downloads/belfry-all-*.json | head -n 1)
python3 -m json.tool "$JSON" | head -n 24

# Scene 8 fallback
curl -sS -o /dev/null -w '%{redirect_url}\n' http://localhost:3000/api/auth/login

# Scene 9 (stop dev server first with Ctrl+C)
npm run typecheck && npm test && npm run lint && npm run build
```

---

## If something goes wrong on camera

| Problem | Recovery |
| --- | --- |
| **Try Demo Session** is missing | `.env.local` does not have `NEXT_PUBLIC_BELFRY_DEMO_MODE=true`, or the dev server was not restarted after editing it. Fix and restart. |
| Port 3000 already in use | Stop the other process (`lsof -i :3000` or `fuser -k 3000/tcp`), or accept Next’s alternate port and update `NEXT_PUBLIC_APP_URL`, then restart. Keep the origin consistent. |
| Landing shows `config_error` | The secret replacement failed or `NEXT_PUBLIC_APP_URL` is malformed. Re-run the two `.env.local` commands and restart. |
| Live sign-in shows a pending request | That is the expected first-run approval flow. Use it as the narration moment, approve from `/apps`, then start sign-in again. |
| Downloads are not in `~/Downloads` | Check the browser download directory and substitute it in the Scene 7 commands. |
| `head -n 3 "$CSV"` shows only selected columns | Return to **All data** and click **Select all** before clicking **Download CSV** again, then delete the earlier file. |
| Need to retake | Remove generated files with `rm -f ~/Downloads/belfry-*`, reset the repo with `rm -rf ~/projects/openbelfry-nextjs-starter`, and start from Scene 2. |
