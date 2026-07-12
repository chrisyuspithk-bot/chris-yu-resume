# Chris Yu — Resume Showcase

Futuristic 3D personal resume site with an interactive Three.js wormhole tunnel.

**Live:** [chrisyuspithk-bot.github.io/chris-yu-resume](https://chrisyuspithk-bot.github.io/chris-yu-resume/)

## Features

- **3D wormhole tunnel** — 200-ring particle spiral with scroll-driven depth
- **Floating geometric shapes** — icosahedrons, torus knots, octahedrons orbiting in teal/blue
- **Mouse tracking** — camera follows cursor, tunnel tilts interactively
- **Scroll integration** — traveling through the wormhole as you scroll through the resume
- **All resume content** — experience, skills, education, certifications, contact
- **Clean white theme** — modern minimal aesthetic with cyan/blue accents

## Tech

- **Three.js** (CDN via importmap) — 3D rendering
- **Zero build steps** — single self-contained HTML file
- **Zero dependencies** — no npm, no bundler, just open in a browser

## Run Locally

```bash
git clone https://github.com/chrisyuspithk-bot/chris-yu-resume.git
open chris-yu-resume/index.html
```

Or serve with any static server:

```bash
python3 -m http.server 8080
# → http://localhost:8080
```
