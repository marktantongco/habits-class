# Habits Class - Daily Devotional Tracker

A **Progressive Web App (PWA)** for tracking daily Bible reading, S.O.A.P. journaling, prayers, and memory verse memorization. Built for faith-based small groups and classes.

## Features

| Category | Features |
|----------|----------|
| **Daily Tracking** | Bible reading checkbox (John 1-7), day-by-day navigation (Mon-Sun) |
| **S.O.A.P. Journaling** | Scripture, Observation, Application, Prayer fields with auto-save |
| **Prayer Prompts** | 3 daily prayers (See, Surrender, Send) with text export |
| **Memory Verse** | John 1:1-5 quiz with accuracy tracking and progress meter |
| **Gamification** | 4 auto-unlocking badges, streak counter, memorization meter |
| **Data Management** | Undo history (10 changes), clipboard copy, localStorage persistence |
| **Reflection** | Week-end summary view of all 7 days' entries |
| **PWA** | Installable, works offline, standalone mode, home screen support |
| **Design** | Mobile-first responsive, dark brutalist aesthetic (yellow + black) |

## Badges

| Badge | Requirement |
|-------|-------------|
| Perfect Week | Complete all 7 days with reading + SOAP |
| On Fire! | Complete 5+ days |
| Memory Master | Quiz accuracy 80%+ |
| Consistent | 2+ week streak |

## Tech Stack

- **React 19** (via Vite)
- **Tailwind CSS** (CDN)
- **Lucide React** (icons)
- **Service Worker** (offline caching)
- **Web Manifest** (PWA installability)
- **localStorage** (data persistence)

## Quick Start

```bash
# Clone the repository
git clone https://github.com/marktantongco/habits-class.git
cd habits-class

# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

## Project Structure

```
habits-class/
├── public/
│   ├── manifest.json          # PWA manifest
│   ├── service-worker.js      # Offline caching
│   └── .nojekyll              # GitHub Pages config
├── src/
│   ├── App.jsx                # Main tracker component
│   ├── main.jsx               # Entry point + SW registration
│   └── index.css              # Global styles
├── index.html                 # HTML template with Tailwind CDN
├── vite.config.js             # Vite configuration
├── package.json               # Dependencies and scripts
└── README.md                  # This file
```

## Deployment

### GitHub Pages

The app is deployed at: **https://marktantongco.github.io/habits-class/**

```bash
# Deploy to GitHub Pages
npm run deploy:ghpages
```

### Vercel

The app is also deployed on Vercel for faster global access.

1. Connect the GitHub repo to Vercel
2. Framework Preset: **Vite**
3. Output Directory: **dist**
4. Auto-deploys on every push to `main`

## Customization

### Change Memory Verse

Edit the constants in `src/App.jsx`:

```jsx
const MEMORY_VERSE = 'Your verse here...';
const MEMORY_REFERENCE = 'Reference Here';
```

### Change Bible Schedule

Update the `SCHEDULE` array:

```jsx
const SCHEDULE = [
  { day: 'Monday', chapter: 'John 1', soapRange: 'John 3:1-3', soapText: '...' },
  // ... more days
];
```

### Change Prayers

Update the `PRAYERS` array:

```jsx
const PRAYERS = [
  { title: 'Custom Prayer', prompt: 'Your prompt here?' },
  // ... more prayers
];
```

## Mobile Installation

### iOS (Safari)
1. Open in Safari
2. Tap Share > Add to Home Screen
3. App appears on home screen
4. Works offline after first visit

### Android (Chrome)
1. Open in Chrome
2. Menu > Install app
3. App appears in launcher
4. Works offline after first visit

## Data Storage

All data is stored locally in the browser's localStorage:

| Key | Description |
|-----|-------------|
| `habitsWeek1Daily` | Current week's daily entries |
| `habitsStreak` | Streak counter |
| `habitsQuizHistory` | Quiz attempts and accuracy |

> No data is sent to any server. All information stays on the user's device.

## Browser Support

| Feature | Chrome | Firefox | Safari | Edge |
|---------|--------|---------|--------|------|
| Tracker | Yes | Yes | Yes | Yes |
| PWA Install | Yes | Yes | 16.4+ | Yes |
| Offline | Yes | Yes | Yes | Yes |
| Responsive | Yes | Yes | Yes | Yes |

## License

This project is open source and available for use in faith-based communities.

## Author

**Mark Tantongco**
- GitHub: [@marktantongco](https://github.com/marktantongco)
