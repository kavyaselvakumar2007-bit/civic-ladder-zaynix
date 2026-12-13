[README.md](https://github.com/user-attachments/files/36279906/README.md)
# CivicLadder

**Speak. Track. Escalate.**

A voice-first civic complaint web app for Indian cities. Residents report a pothole, uncollected garbage or a dead streetlight by speaking (or typing) in their own language, get a complaint ID with a deadline, and watch it climb an escalation ladder if the authority does not act.

Built by Team **Zaynix**.

- **Live demo:** `[TODO: add deployed URL]`
- **Demo video:** `[TODO: add video URL]`
- **Guided walkthrough:** open `/demo` in the running app (works without a microphone)

---

## Why it exists

Municipal complaint portals usually assume English spelling, nested dropdowns and a laptop-sized screen. Even when a complaint is filed, it often stalls with no visible deadline and no check that the problem was actually fixed.

CivicLadder is built for people who would rather speak than fill in forms: daily-wage workers, drivers, shopkeepers, senior citizens. It works on a 360px phone screen and understands mixed speech such as a Hindi sentence with an English street name.

## Features

- **Five languages:** English, Hindi, Tamil, Kannada, Telugu (UI, prompts and complaint parsing).
- **Voice or typing:** uses the browser's built-in speech recognition and text-to-speech. If speech is unavailable, it falls back to typing with the same confirm card. If a language has no spoken voice on the device, prompts appear on screen with a chime instead of pretending to speak.
- **Smart parsing:** detects the script, extracts category, location and severity, offers "Did you mean X or Y?" for close place matches, and suggests switching language when you write in another script.
- **Escalation ladder:** four levels with deadlines (24h / 48h / 72h by severity). Overdue complaints escalate automatically. Complaints near schools, hospitals and junctions get shorter deadlines, with the reason shown.
- **Resident verification:** before a complaint closes, the resident is asked "Was it fixed?" and can reopen it.
- **Works offline:** filings made without a connection are queued on the device and sent once online, without duplicates.
- **Officer console:** login, level-scoped queue, audit log, notification outbox and CSV export.
- **Public insights:** trends, resolution times and a privacy-safe map (coordinates rounded, no free text).
- **Privacy:** no accounts for residents; a device ID can be anonymised on request at `/privacy`.
- **Light and dark theme** (Indigo Ink and Marigold), WCAG AA contrast checked by an automated test.
- **Installable PWA** with offline-friendly service worker.

## Pages

| Route | What it is |
| --- | --- |
| `/` | Resident app: speak or type, confirm, track |
| `/demo` | 7-step guided scenario using labelled sample data and a simulated clock |
| `/insights` | Analytics, scatter map, CSV/JSON export |
| `/evidence` | Measured typed-input accuracy and usage split (real vs sample) |
| `/officer` | Officer console (demo accounts below) |
| `/privacy` | Privacy disclosures and device data removal |
| `/pitch`, `/architecture`, `/risks` | Pitch deck, architecture diagram, risk table |

## Getting started

Requires **Node.js 20 or newer**. No API keys, accounts or paid services are needed.

```bash
npm install
npm run dev
```

Open <http://localhost:3000> in Chrome or Edge (best speech support).

If port 3000 is busy:

```bash
# macOS / Linux
PORT=3001 npm run dev

# Windows PowerShell
$env:PORT=3001; npm run dev
```

### Production build

```bash
npm run build
npm start
```

On Windows PowerShell use `$env:NODE_ENV="production"; node server/index.js` instead of `npm start`.

### Docker

```bash
docker compose up --build
```

### Demo officer logins

Usernames `officer1` to `officer4` (levels 1 to 4) and `admin`. The password comes from `DEMO_PASSWORD` and defaults to `civicdemo2026`. **Set your own value and a `SESSION_SECRET` for any real deployment.**

## Configuration

All settings are optional environment variables.

| Variable | Purpose | Default |
| --- | --- | --- |
| `PORT` | Server port | `3000` |
| `DB_PATH` | SQLite database file | `./data/civicladder.db` |
| `SESSION_SECRET` | Signs officer login tokens | generated per run |
| `DEMO_PASSWORD` | Password for demo officer accounts | `civicdemo2026` |
| `SEED` | Seed labelled sample complaints on an empty DB (`0` to disable) | `1` |
| `FILE_LIMIT_PER_HOUR` | Filings allowed per device per hour | `20` |
| `NOTIFY_WEBHOOK_URL` | Optional webhook for the notification outbox | off |

## Tech stack

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, lucide-react
- **Backend:** Node.js and Express
- **Database:** SQLite through `sql.js` (no native build step)
- **Language handling:** rule-based script detection and keyword/command packs per language (no AI service)
- **Voice:** Web Speech API in the browser

### Project layout

```
server/      Express API, escalation engine, NLP packs, geo data, auth, privacy
src/         React app (components, i18n, voice, offline queue, theme)
public/      PWA manifest, service worker, icons
scripts/     Test suites and the test runner
docs/        Deploy guide, verification notes, accuracy data, translation review
```

## Testing

```bash
npm run typecheck   # TypeScript
npm run lint        # ESLint
npm run build       # production bundle
npm run test:all    # every suite, each against a fresh temp server and database
```

`test:all` runs about 20 suites covering the language parser, API routes, escalation, officer auth, offline queue, translations parity and accessibility contrast.

## What is real and what is simulated

| Real | Simulated |
| --- | --- |
| Express API, SQLite persistence, migrations | The four-level officer hierarchy and deadlines |
| Script detection and five-language parser | Demo officer accounts and the `/demo` clock |
| Escalation on overdue deadlines, resident reopen loop | Notifications (outbox only, no real SMS or WhatsApp) |
| Offline queue, rate limits, security headers | Sample complaints marked `is_demo=1` |

No real municipality is connected.

## Honest limits

- Accuracy figures come from **typed** test phrases (`docs/accuracy*.json`). Live microphone accuracy across accents and street noise has **not** been measured.
- The English held-out set scores 29 of 30; the known miss is "pothole on Mount Road near Thousand Lights", which picks the wrong place.
- Hindi, Tamil, Kannada and Telugu text are **unreviewed first drafts**; see `docs/TRANSLATION_REVIEW.md`.
- City area coordinates are approximate and need field verification. Unknown places stay as free text and are flagged.
- No full browser click-through with a physical microphone was run; see `docs/MANUAL_CHECKLIST.md`.

## Deployment

A `render.yaml` blueprint and a `Dockerfile` are included. See `docs/DEPLOY.md`. On Render's free tier the disk is wiped on restart, so the database resets.

## Further reading

`docs/VERIFICATION.md`, `docs/MANUAL_CHECKLIST.md`, `docs/MARKET_AND_COMPETITION.md`, `docs/FINALE_STATUS.md`
