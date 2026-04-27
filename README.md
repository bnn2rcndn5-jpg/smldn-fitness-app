# SMLDN Fitness App 🔥
**StayMaintainingLDN — v1.0**

---

## 📁 File Structure (what each file does)

```
smldn-fitness-app/
│
├── index.html          ← The app's structure (pages, buttons, text on screen)
│
├── css/
│   ├── styles.css      ← COLOURS & FONTS — edit brand here
│   └── pages.css       ← Layout for each page
│
├── js/
│   ├── data.js         ← ✏️ EDIT THIS to change workouts, meals, challenges
│   ├── state.js        ← App memory (don't edit unless you know JS)
│   ├── onboarding.js   ← Signup flow logic
│   └── pages.js        ← What each page does
│
└── vercel.json         ← Deployment config (don't edit)
```

---

## ✏️ How to Edit (No Coding Needed)

### Change brand colours
Open `css/styles.css` — the very top section has all colours:
```css
--orange: #FF4500;   ← Change this hex code to your new colour
--black:  #0A0A0A;   ← App background
```
Google "hex colour picker" to find your colour code.

### Add a new exercise to a workout
Open `js/data.js` and find `WEEKLY_PLAN`. Add a new line inside `exercises: [...]`:
```js
{ icon:'🏋️', name:'Your Exercise Name', spec:'3 sets × 10 reps · 60kg · 2 min rest' },
```
Pick any emoji for the icon.

### Change calorie/macro targets
Open `js/data.js` and find `NUTRITION`:
```js
calTarget: 2450,      ← Change to your target calories
protein:   { target: 200 ... }  ← Change protein target
```

### Add a new challenge
Open `js/data.js` and find `CHALLENGES`. Copy an existing object and fill in your details.

### Change leaderboard names
Open `js/data.js` and find `LEADERBOARD_DATA`. Edit names, scores, initials.

### Add a badge
Open `js/data.js` and find `BADGES`. Add:
```js
{ emoji:'⭐', name:'Your Badge', desc:'How to earn it', locked: true },
```
Set `locked: false` if it should show as already earned.

---

## 🚀 Deploy to Vercel (3 Steps)

**Option A — Drag and Drop (easiest, no account needed for preview):**
1. Go to [vercel.com](https://vercel.com)
2. Drag the entire `smldn-fitness-app` folder into the browser window
3. Get a shareable link instantly ✅

**Option B — Vercel CLI:**
```bash
npm install -g vercel
cd smldn-fitness-app
vercel --prod
```

**Option C — GitHub + Vercel (auto-deploys on every change):**
1. Push this repo to GitHub
2. Go to vercel.com → New Project → Import from GitHub
3. Select the repo → Deploy
4. Every time you push a change, it auto-deploys 🚀

---

## 📱 Make It Downloadable as an App (PWA)

To let users "Add to Home Screen" on their phone:
1. Open `index.html`
2. Find the `<head>` section
3. Add: `<link rel="manifest" href="manifest.json">`
4. Create a `manifest.json` file — ask Claude to generate this for you!

---

## 🛠️ Pages in the App

| Page | Nav Label | What it does |
|------|-----------|--------------|
| Onboarding | — | First-time signup flow |
| Home | Home | Dashboard with today's workout + nutrition |
| Workouts | Train | Weekly plan + quick AI generator |
| Nutrition | Fuel | Macro tracking + meal log + water |
| Social | Social | Leaderboard + challenges + badges + feed |
| Profile | Me | User stats + settings |

---

*SMLDN © 2026 StayMaintainingLDN — Built in London 🧡*
