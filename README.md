# 🧊 CubeMind

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-3D-black?style=for-the-badge&logo=three.js&logoColor=white)
![Cube.js](https://img.shields.io/badge/Cube.js-Rubik's_Cube-FF6B6B?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![WebGL](https://img.shields.io/badge/WebGL-Rendered-990000?style=for-the-badge&logo=webgl&logoColor=white)
![Single File](https://img.shields.io/badge/Single_File-HTML-4CAF50?style=for-the-badge)
![Static Host](https://img.shields.io/badge/Host-Any_Static-22C55E?style=for-the-badge)
![CDN](https://img.shields.io/badge/Dependencies-CDN_Only-8B5CF6?style=for-the-badge)

**A 3D Rubik's Cube in your browser.**

*Twist · Solve · Explore — in one HTML file*

[🚀 Run It](#-run-it) • [🌐 Host It](#-host-it) • [🏗️ Architecture](#️-architecture)

</div>

---

## 📖 Overview

**CubeMind** is a **3D Rubik's Cube** that runs in the browser.

### Core Idea

> **One file. One cube. Zero installation.**
>
> **Three.js renders the cube, Cube.js handles the twist mechanics, and a font makes it look good.**

### The Experience

```mermaid
flowchart LR
    Open["🌐 Open<br/>index.html"] --> Load["📥 Load<br/>Three.js + Cube.js + font<br/><em>from CDNs</em>"]
    Load --> Cube["🧊 The cube<br/>3D rendered"]
    Cube --> Twist["🔄 Twist<br/>faces and layers"]
    Twist --> Solve["✅ Solve<br/>the cube"]
    Twist --> Explore["🔍 Explore<br/>the controls"]

    style Open fill:#61DAFB,color:#000
    style Load fill:#8B5CF6,color:#fff
    style Cube fill:#FF6B6B,color:#fff
    style Twist fill:#FFB454,color:#000
    style Solve fill:#22C55E,color:#fff
    style Explore fill:#0f3460,color:#fff
```

---

## 🚀 Run It

### 1. Open in a Browser

**Open `index.html`** in any modern browser.

### 2. Requirements

> ⚠️ **Needs internet** — **it loads Three.js, Cube.js, and a font from CDNs.**

---

## 🌐 Host It

> **Upload `index.html` to any static host.**

<div align="center">

| Host | Method |
|:----:|--------|
| **GitHub Pages** | Push and enable Pages |
| **Netlify** | Drag and drop |
| **Vercel** | `npx vercel` |
| **Cloudflare Pages** | Connect the repo |
| **Any static host** | Upload the file |

</div>

> ✅ **No build step. No server. No configuration.**

---

## 🏗️ Architecture

### System Overview

```mermaid
flowchart TB
    subgraph FILE["📄 index.html — The Entire App"]
        direction TB

        subgraph RENDER["🎨 Rendering"]
            ThreeJS["Three.js<br/><em>CDN load</em>"]
            Scene["3D Scene<br/>cube · lighting · camera"]
        end

        subgraph LOGIC["⚙️ Cube Logic"]
            CubeJS["Cube.js<br/><em>CDN load</em>"]
            Twist["Twist mechanics<br/>faces · layers"]
            State["Cube state<br/>solved · scrambled"]
        end

        subgraph UI["🖥️ UI"]
            Controls["Controls"]
            Typography["Font<br/><em>CDN load</em>"]
        end
    end

    RENDER --> LOGIC
    LOGIC --> UI

    style FILE fill:#1e293b,color:#fff
    style RENDER fill:#000,color:#fff
    style LOGIC fill:#8B5CF6,color:#fff
    style UI fill:#FFB454,color:#000
```

### Design Principles

<div align="center">

| Principle | Implementation |
|:---------:|---------------|
| **📄 One file, zero build** | **The whole app is `index.html`** — **no build step, no bundler, no server** |
| **🌐 CDN-first dependencies** | **Three.js, Cube.js, and the font load from CDNs** — **nothing to install** |
| **🧊 3D rendering** | **Three.js handles the 3D scene** |
| **🔄 Real cube logic** | **Cube.js handles the twist mechanics** — **not fake animations** |
| **🌐 Deploy anywhere static** | **Upload `index.html` to any static host** |

</div>

---

## 🗺️ Roadmap

### ✅ Current

- [x] Single-file 3D Rubik's Cube
- [x] Three.js for 3D rendering
- [x] Cube.js for cube mechanics
- [x] Font loaded from a CDN
- [x] Runs in modern browsers
- [x] Deployable to any static host
- [x] No build step, no server

### 🔜 Future Ideas

- [ ] **Timer** — track your solve time
- [ ] **Move counter** — track how many moves you took
- [ ] **Scramble generator** — randomized starting positions
- [ ] **Solve history** — past attempts and times
- [ ] **Step-by-step solver** — hints or full solve
- [ ] **Custom color schemes** — beyond the classic Rubik's colors
- [ ] **Multiple cube sizes** — 2×2, 4×4, 5×5
- [ ] **Keyboard shortcuts** — for faster twisting
- [ ] **Mobile touch controls** — gestures for twisting
- [ ] **LocalStorage save** — remember your current cube state
- [ ] **PWA support** — install and play offline

---

## 🤝 Contributing

Contributions are welcome. Please:

1. Fork the repository
2. **Keep it single-file** — no external build step, no bundler
3. **Keep it CDN-first** — dependencies load from reputable CDNs
4. **Preserve the cube mechanics** — Cube.js is the source of truth
5. **Keep it working from `file://`** — no server requirement
6. **Keep it deployable to any static host**
7. **Test in Chrome, Edge, Firefox, and Safari** before submitting
8. Submit a Pull Request

### Guidelines

- **Never require a backend** — the app must work from `index.html`
- **Never add a local dependency** — no `node_modules`, no bundler output
- **Never break the cube mechanics** — twisting must be accurate
- **Never remove the 3D rendering** — that's the point
- **Never present a stub as a feature**

---

## 📜 License

MIT — see [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgments

- **Three.js** — for making 3D rendering approachable in the browser
- **Cube.js** — for the Rubik's Cube mechanics
- **Every puzzle that ever made you stare and think** — this one's for you

---

<div align="center">

### 🧊 TWIST. SOLVE. EXPLORE.

**A 3D Rubik's Cube in your browser.**

**One file. One cube. Zero installation.**

<br>

> 🌐 **Three.js, Cube.js, and a font load from CDNs on first load.**

<br>

⭐ If CubeMind made you want to solve it, consider giving it a star.

<br>

[⬆ Back to Top](#-cubemind)

</div>
