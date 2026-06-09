# Worcester Pub Quizzer

A mobile-first web app for running pub quizzes live, deployable to Netlify and installable on iOS as a PWA.

## Features

- 📊 Import quiz rounds from `.xlsx` files
- ⏱ Per-question countdown timer
- 🃏 Question-by-question navigation with answer reveal
- 📋 Marking sheet view per round
- 📱 iOS PWA — add to Home Screen for a native app feel
- ✅ Works offline once installed (service worker cached)

## Excel format

| Column A | Column B | Column C |
|----------|----------|----------|
| `#`      | `Question` | `Answer` |
| 1        | What is the capital of France? | Paris |

- Each **sheet** = one round
- Sheet name format: `Round 1 - Music` (the part after ` - ` becomes the round title)
- Row 1 is the header row (skipped automatically)

## Local development

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173)

## Deploy to Netlify

### Option A — Netlify CLI

```bash
npm install -g netlify-cli
netlify login
netlify init
npm run build
netlify deploy --prod
```

### Option B — Git + Netlify UI

1. Push this repo to GitHub/GitLab
2. Go to [app.netlify.com](https://app.netlify.com) → **Add new site → Import from Git**
3. Select your repo
4. Build settings are auto-detected from `netlify.toml`:
   - **Build command:** `npm run build`
   - **Publish directory:** `dist`
5. Click **Deploy site**

Netlify will give you a URL like `https://your-site.netlify.app`.

## Install on iPhone (iOS PWA)

1. Open the deployed URL in **Safari**
2. Tap the **Share** button (box with arrow)
3. Scroll down and tap **"Add to Home Screen"**
4. Tap **Add**

The app will appear on your home screen with the quiz icon and runs full-screen without browser chrome.

## Tech stack

- [Vite](https://vitejs.dev/) + [React 18](https://react.dev/)
- [vite-plugin-pwa](https://vite-pwa-org.netlify.app/) — service worker + Web App Manifest
- [SheetJS (xlsx)](https://sheetjs.com/) — Excel parsing
