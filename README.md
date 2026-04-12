# SENTIENT_LENS

### Serverless Object Intelligence — Free on GitHub Pages

Real-time browser-based object detection with AI voice, persistent storage, and a cyberpunk UI.  
**Single HTML file. No backend. No API keys. Hosted free on GitHub Pages.**

![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)
![Cost: Free](https://img.shields.io/badge/Cost-%240-brightgreen)
![Hosting: GitHub Pages](https://img.shields.io/badge/Hosting-GitHub_Pages-blue)


WEB LINK-https://kushagra486.github.io/sentient-lens/
---

## Deploy in 3 Steps

### Step 1 — Create a GitHub repo

Go to [github.com/new](https://github.com/new) and create a new repository (public or private). Name it anything, e.g. `sentient-lens`.

### Step 2 — Push the code

```bash
cd sentient-lens
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/sentient-lens.git
git push -u origin main
```

### Step 3 — Enable GitHub Pages

1. Go to your repo → **Settings** → **Pages**
2. Under **Source**, select **GitHub Actions**
3. The included workflow (`.github/workflows/deploy.yml`) deploys automatically on every push
4. Wait ~60 seconds, then visit: **`https://YOUR_USERNAME.github.io/sentient-lens/`**

That's it. Camera and microphone work because GitHub Pages provides HTTPS automatically.

---

## How It Works — Zero Server

| Component | Technology | Runs Where | Cost |
|-----------|-----------|-----------|------|
| Object Detection | TensorFlow.js + COCO-SSD | Browser | Free |
| AI Personality | Built-in engine (50+ responses) | Browser | Free |
| Database | IndexedDB | Browser | Free |
| Voice Input | Web Speech Recognition API | Browser | Free |
| Voice Output | Web Speech Synthesis API | Browser | Free |
| Hosting | GitHub Pages | GitHub CDN | Free |
| **Total** | | | **$0** |

Everything runs in the visitor's browser. GitHub Pages just serves the static HTML file. No serverless functions, no database service, no API keys, no build step.

---

## Features

- **Real-time detection** — humans, animals, vehicles via TensorFlow.js COCO-SSD
- **AI personality** — witty, sardonic voice reactions to each detection category
- **Voice I/O** — speak to it, it speaks back (Web Speech API)
- **Persistent storage** — IndexedDB survives page reloads and browser restarts
- **Pet capture** — animals get a snapshot + owner name prompt saved to the vault
- **Vehicle analysis** — visual feature extraction (size, position, type)
- **Search & filter** — keyword search and type filtering across the archive
- **Data export** — download all records as JSON
- **Cyberpunk UI** — glass panels, mesh gradients, bento grid layout
- **Mobile responsive** — works on phones with rear camera

---

## Project Structure

```
sentient-lens/
├── .github/
│   └── workflows/
│       └── deploy.yml    ← auto-deploys to Pages on push
├── index.html            ← entire application
├── LICENSE               (MIT)
└── README.md
```

One HTML file. That's the whole app.

---

## Browser Support

| Browser | Detection | Voice In | Voice Out |
|---------|-----------|----------|-----------|
| Chrome 90+ | ✅ | ✅ | ✅ |
| Edge 90+ | ✅ | ✅ | ✅ |
| Firefox 100+ | ✅ | ❌ | ✅ |
| Safari 16+ | ✅ | ✅ | ✅ |
| Mobile Chrome | ✅ | ✅ | ✅ |

---

## Privacy

Nothing leaves the browser. No analytics, no tracking, no external API calls. Camera frames are processed locally by TensorFlow.js and never uploaded. All data stays in IndexedDB on the user's device.

---

## License

MIT
