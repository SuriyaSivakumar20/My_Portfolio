<div align="center">

# SURIYA.OS

**An interactive, operating-system-themed developer portfolio**

Built with a systems-design mindset — not a template, an *OS*.

[![Live](https://img.shields.io/badge/LIVE-suriyasivakumar20.vercel.app-00FFFF?style=for-the-badge&logo=vercel&logoColor=white)](https://suriyasivakumar20.vercel.app/)
[![License](https://img.shields.io/badge/LICENSE-MIT-blue?style=for-the-badge)](./LICENSE)
[![Deploy](https://img.shields.io/badge/DEPLOY-Vercel-black?style=for-the-badge&logo=vercel)](https://vercel.com)

</div>

---

## Overview

`SURIYA.OS` reimagines the traditional portfolio as a simulated operating system — projects are "applications," the resume is a "file," and navigation happens through an OS-style shell rather than a scrolling landing page. It's the portfolio of **Suriya Sivakumar**, a CS engineer and full-stack / AI developer currently interning at **CaratLane (A Tata Product)**.

This README documents the system for anyone cloning, extending, or auditing the codebase.

```
┌──────────────────────────────────────────┐
│  SURIYA.OS   v1.0                         │
│  ────────────────────────────────         │
│  user:   Suriya Sivakumar                 │
│  role:   Software Engineer / AI Developer │
│  status: intern @ CaratLane (Tata)        │
│  uptime: building systems, always         │
└──────────────────────────────────────────┘
```

---

## Live Demo

**[→ Launch SURIYA.OS](https://suriyasivakumar20.vercel.app/)**

---

## Tech Stack

| Layer | Technology |
|---|---|
| Rendering | Three.js / WebGL for 3D scenes and shaders |
| Frontend | JavaScript (ES6+), HTML5, CSS3 |
| Interaction | Custom OS-shell UI (window manager, app launcher, taskbar) |
| Animation | GSAP / CSS keyframes for transitions |
| Hosting | Vercel (CI/CD on push) |

<div align="center">

![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=three.js&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

</div>

---

## Features

- **OS-style shell** — boot sequence, desktop metaphor, and window-based navigation instead of a static scroll page
- **3D interactive scene** rendered with Three.js (WebGL), including custom camera and lighting setup
- **App-based project showcase** — each project opens as its own "window" with live demo links and previews
- **Resume as a system file** — downloadable CV integrated into the OS metaphor
- **Skills & certifications module** exposed as a system panel
- **Fully responsive** across desktop, tablet, and mobile viewports
- **Performance-conscious rendering** — 3D assets and animations tuned to avoid jank on lower-end devices

---

## Architecture

```
┌────────────────────────────────────────────────────────────┐
│                        SURIYA.OS                             │
│                                                                │
│  ┌───────────────┐   ┌───────────────┐   ┌────────────────┐ │
│  │  Boot Sequence │ → │  Window Mgr   │ → │  App Registry   │ │
│  └───────────────┘   └───────────────┘   └────────────────┘ │
│         │                     │                     │        │
│         ▼                     ▼                     ▼        │
│   Three.js Scene        UI Components         Project Apps    │
│   (WebGL canvas)        (taskbar, dock)     (About, Work, CV) │
└────────────────────────────────────────────────────────────┘
```

- **Boot Sequence** — initial load animation that sets the OS tone before the shell mounts
- **Window Manager** — handles opening, closing, focusing, and positioning of app windows
- **App Registry** — declarative list of "apps" (About, Projects, Skills, Contact, Resume) rendered into the shell

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) ≥ 18
- npm / yarn / pnpm

### Installation

```bash
# Clone the repository
git clone https://github.com/SuriyaSivakumar20/Futuristic-3D-Portfolio.git

# Move into the project
cd Futuristic-3D-Portfolio

# Install dependencies
npm install

# Run the dev server
npm run dev
```

If the project is a static site rather than a bundled app, simply open `index.html` directly in a browser — no build step required.

### Build for production

```bash
npm run build
npm run preview
```

---

## Project Structure

```
Futuristic-3D-Portfolio/
├── public/              # Static assets (models, textures, favicon)
├── src/
│   ├── scenes/          # Three.js scene setup, camera, lighting
│   ├── components/      # OS shell UI (windows, taskbar, dock)
│   ├── apps/            # Individual "apps" — About, Projects, Resume, Contact
│   ├── styles/          # Global and component-level CSS
│   └── main.js          # Entry point
├── index.html
├── package.json
└── README.md
```

> Adjust this tree to match your actual repo layout before publishing.

---

## Deployment

The live site is deployed on **Vercel** with automatic builds on every push to `main`.

```bash
# Deploy manually via Vercel CLI
npm i -g vercel
vercel --prod
```

---

## Roadmap

- [ ] Add a terminal-style "app" for command-line-driven navigation
- [ ] Integrate a real-time chat widget
- [ ] Add dark/light theme toggle within the OS shell
- [ ] Optimize 3D asset loading with lazy chunking
- [ ] Add unit tests for window manager logic

---

## Contact

**Suriya Sivakumar**
Software Engineer · AI Developer · Intern @ CaratLane (A Tata Product)

[![Portfolio](https://img.shields.io/badge/Portfolio-SURIYA.OS-00FFFF?style=flat-square)](https://suriyasivakumar20.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-SuriyaSivakumar20-181717?style=flat-square&logo=github)](https://github.com/SuriyaSivakumar20)

---

## License

Licensed under the [MIT License](./LICENSE). Feel free to fork and adapt the OS-shell concept — a star on the repo is always appreciated.
