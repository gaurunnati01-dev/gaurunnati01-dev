# Unnati Gaur

**Fullstack Developer · AI Engineer · Forward Deployed Engineer** — Building and operating fullstack web applications, browser computer-vision tools, and CI-automated portfolios under free-tier constraints with honest failure boundaries.

---

## Featured Engineering Projects

### 1. Aura Sync — Face Expression Detector & AI Music Player · `LIVE`
* **Live App:** [`aura-sync-music-player.onrender.com`](https://aura-sync-music-player.onrender.com/) *(first load ~40s on Render free tier)* · **Repo:** [`gaurunnati01-dev/face-expression-detector-music-player`](https://github.com/gaurunnati01-dev/face-expression-detector-music-player)
* **Built:** Full-stack MVC application (`Node.js`, `Express 5`, `EJS`, `Socket.IO`, `MongoDB` with automatic in-memory fallback, `JWT` + `bcryptjs` auth). Runs browser-side facial expression & gesture detection (`face-api.js` weights served locally from `/public/models`, `gesture.detector.js`), Web Audio API visualizer, `@google/genai` AI DJ companion, and 6-endpoint smoke verification (`test-endpoints.js`).

![Aura Sync — Face Expression Detector & AI Music Player](./assets/aura-sync-music-player.png)

---

### 2. Interactive 3D Developer Portfolio (`it-s-me`) · `CODE ONLY`
* **Repo:** [`gaurunnati01-dev/it-s-me`](https://github.com/gaurunnati01-dev/it-s-me)
* **Built:** Interactive 3D & motion portfolio built with `React 19`, `Three.js` (`@react-three/fiber`, `@react-three/drei`), `Motion`, `GSAP`, `cobe`, and `Tailwind CSS v4`, featuring a cursor-tracked 3D astronaut parallax hero and searchable project modal explorer (`12.19 kB` gzipped CSS, `437.32 kB` gzipped JS).

![Interactive Developer Portfolio (it-s-me)](./assets/it-s-me.png)

---

### 3. Self-Updating FDE Portfolio Engine (`gaurunnati01-dev.github.io`) · `LIVE`
* **Live App:** [`gaurunnati01-dev.github.io`](https://gaurunnati01-dev.github.io/) · **Repo:** [`gaurunnati01-dev/gaurunnati01-dev.github.io`](https://github.com/gaurunnati01-dev/gaurunnati01-dev.github.io)
* **Built:** Next.js static export (`output: 'export'`), GitHub Actions (`deploy-portfolio.yml`), authenticated GitHub REST API ingestion with commit-SHA caching (`data/cache.json`), deterministic metadata fallbacks, and CI secret-leak gates (`5/5` unit tests passing, `103 kB` First Load JS, `0` TypeScript errors).

![Self-Updating FDE Portfolio Engine](./assets/gaurunnati01-dev-github-io.png)

---

### 4. Pravāha (प्रवाह) — Team & Task Management System · `CODE ONLY`
* **Repo:** [`gaurunnati01-dev/management-system-in-small-group`](https://github.com/gaurunnati01-dev/management-system-in-small-group) *(Render Blueprint `render.yaml` committed)*
* **Built:** Full-stack role-based operations portal (`React 19`, `Vite`, `Tailwind CSS`, `Node.js`, `Express`) unifying finite-state Task delegation, Leaves & Permits, Issues & Blockers, and Shared Documents under JWT + refresh rotation and RBAC/BOLA guards (`19/19` Jest integration tests passing in `4.66s`, `87.90 kB` gzipped JS).

![Pravāha — Team & Task Management System](./assets/task-management.png)

---

### 5. Chaudhary Mobile Centre — E-Commerce & Repair App · `LIVE`
* **Live App:** [`chaudhary-mobile-centre.vercel.app`](https://chaudhary-mobile-centre.vercel.app/) · **Repo:** [`gaurunnati01-dev/MobileApp`](https://github.com/gaurunnati01-dev/MobileApp)
* **Built:** Multi-route mobile device store and repair booking web app built with `React 18`, `Material UI v5`, `Framer Motion`, `React Router v6`, `React Slick`, and `Axios`, featuring dark/light theming, animated offer slider, category filters, and cart/checkout state (`257.88 kB` gzipped `main.js`).

![Chaudhary Mobile Centre — E-Commerce & Repair App](./assets/mobile-app.png)

---

## UI Studies, 3D & Creative Clones

<details>
<summary>Expand UI Studies &amp; Archived Prototypes (6 Projects)</summary>

<br/>

| Project | Stack | Status | Link | Preview |
| :--- | :--- | :--- | :--- | :--- |
| **Rejouice Motion & Scroll Study** | React 19, TS, GSAP, Lenis, SplitType | `LIVE` | [`rejouice-six.vercel.app`](https://rejouice-six.vercel.app) · [`Repo`](https://github.com/gaurunnati01-dev/UI-clone-of-rejouice-) | ![Rejouice Motion Study](./assets/rejouice-clone.png) |
| **3D Developer Showcase (`my-3d-portfolio`)** | React 19, Three.js / R3F, GSAP | `LIVE` | [`my-3d-portfolio-blond.vercel.app`](https://my-3d-portfolio-blond.vercel.app) · [`Repo`](https://github.com/gaurunnati01-dev/my-3d-portfolio) | ![3D Showcase](./assets/my-3d-portfolio.png) |
| **Editorial Swiss-Grid Study (`demo-portfolio`)** | HTML5, CSS3, Tailwind CSS | `CODE ONLY` | [`Repo`](https://github.com/gaurunnati01-dev/demo-portfolio) | ![Demo Portfolio](./assets/demo-portfolio.png) |
| **Locomotive Scroll & Parallax Study** | HTML5, CSS3, Vanilla JS | `CODE ONLY` | [`Repo`](https://github.com/gaurunnati01-dev/locomotive-scroll-website) | ![Locomotive Study](./assets/locomotive-effect.png) |
| **K72 Agency Grid UI Study** | React, Tailwind CSS, HTML5 | `PRIVATE / ARCHIVE` | *Archived local UI study* | ![K72 Study](./assets/k72-clone.png) |
| **UPI Sentinel Core — Fraud Prototype** | Python, Flask, TensorFlow, SHAP | `PRIVATE / ARCHIVE` | *Source & dataset pending publication* | ![UPI Prototype](./assets/upi-fraud-detection.png) |

</details>

---

## How I Operate (The FDE Loop)

`Discover → Define → Design → Build → Deploy → Observe → Adopt → Learn`

1. **Discover:** Audit existing systems, git history, and live deployments before writing new code.
2. **Define:** Lock explicit scope cuts, free-tier limits, and failure boundaries upfront.
3. **Design:** Choose static-first architectures without vendor lock-in or client-side secrets.
4. **Build:** Implement modular components backed by schema validation, RBAC guards, and automated tests.
5. **Deploy:** Automate via GitHub Actions, Vercel, and Render with pre-deploy smoke checks.
6. **Observe:** Track ingestion cache telemetry, HTTP health, and cold-start behavior candidly.
7. **Adopt:** Keep interfaces progressive and scannable so reviewers verify real work quickly.
8. **Learn:** Document honest system limitations and retire/prune weak or risky clones.

---

## Contact

* **Portfolio:** [gaurunnati01-dev.github.io](https://gaurunnati01-dev.github.io/)
* **Email:** [gaurunnati01@gmail.com](mailto:gaurunnati01@gmail.com)
* **LinkedIn:** [linkedin.com/in/unnatigaur01-developer](https://www.linkedin.com/in/unnatigaur01-developer)
* **GitHub:** [github.com/gaurunnati01-dev](https://github.com/gaurunnati01-dev)
