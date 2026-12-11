# Unnati Gaur

**SDE · Fullstack Developer · AI Engineer · Forward Deployed Engineer (FDE)** — B.Tech CSE '26 & former Full-Stack Intern at **Moutups** (completed). Building and operating production fullstack web applications, browser computer-vision & LLM workflows, and CI-automated portfolios under free-tier constraints with honest failure boundaries.

> **Status:** Completed Full-Stack Internship @ Moutups (Aug 2025 – Oct 2026) · **Open to full-time SDE, Fullstack Developer, AI Engineer & FDE roles** *(Immediate Joiner)*

---

## Featured Engineering Projects

### 1. Aura Sync — Face Expression Detector & AI Music Player · `LIVE`
* **Live App:** [`aura-sync-music-player.onrender.com`](https://aura-sync-music-player.onrender.com/) *(first load ~40s on Render free tier)* · **Repo:** [`gaurunnati01-dev/face-expression-detector-music-player`](https://github.com/gaurunnati01-dev/face-expression-detector-music-player)
* **Built:** Full-stack MVC application (`Node.js`, `Express 5`, `EJS`, `Socket.IO`, `MongoDB` with automatic in-memory fallback, `JWT` + `bcryptjs` auth). Runs browser-side facial expression & gesture detection (`face-api.js` weights served locally from `/public/models`, `gesture.detector.js`), Web Audio API visualizer, `@google/genai` AI DJ companion, and 6-endpoint smoke verification (`test-endpoints.js`).

![Aura Sync — Face Expression Detector & AI Music Player](./assets/aura-sync-music-player.png)

---

### 2. Interactive 3D Developer Portfolio (`it-s-me`) · `LIVE`
* **Live App:** [`it-s-me-eight.vercel.app`](https://it-s-me-eight.vercel.app/) · **Repo:** [`gaurunnati01-dev/it-s-me`](https://github.com/gaurunnati01-dev/it-s-me)
* **Built:** Interactive 3D & motion portfolio built with `React 19`, `Three.js` (`@react-three/fiber`, `@react-three/drei`), `Motion`, `GSAP`, `cobe`, and `Tailwind CSS v4`, featuring a cursor-tracked 3D astronaut parallax hero and searchable project modal explorer (`12.19 kB` gzipped CSS, `436.22 kB` gzipped JS).

![Interactive Developer Portfolio (it-s-me)](./assets/it-s-me.png)

---

### 3. Self-Updating FDE Portfolio Engine (`gaurunnati01-dev.github.io`) · `LIVE`
* **Live App:** [`gaurunnati01-dev.github.io`](https://gaurunnati01-dev.github.io/) · **Repo:** [`gaurunnati01-dev/gaurunnati01-dev.github.io`](https://github.com/gaurunnati01-dev/gaurunnati01-dev.github.io)
* **Built:** Next.js static export (`output: 'export'`), GitHub Actions (`deploy-portfolio.yml`), authenticated GitHub REST API ingestion with commit-SHA caching (`data/cache.json`), deterministic metadata fallbacks, and CI secret-leak gates (`5/5` unit tests passing, `103 kB` First Load JS, `0` TypeScript errors).

![Self-Updating FDE Portfolio Engine](./assets/gaurunnati01-dev-github-io.png)

---

### 4. Pravāha (प्रवाह) — Team & Task Management System · `LIVE`
* **Live App:** [`pravaha-management-system.onrender.com`](https://pravaha-management-system.onrender.com/) *(first load ~40s on Render free tier)* · **Repo:** [`gaurunnati01-dev/management-system-in-small-group`](https://github.com/gaurunnati01-dev/management-system-in-small-group)
* **Built:** Full-stack role-based operations portal (`React 19`, `Vite`, `Tailwind CSS`, `Node.js`, `Express`) unifying finite-state Task delegation, Leaves & Permits, Issues & Blockers, Shared Documents, 1-click Demo Sign-In, KPI summary strip, and CSV exports under JWT + refresh rotation and RBAC/BOLA guards (`19/19` Jest integration tests passing in `8.72s`, `88.57 kB` gzipped JS).

![Pravāha — Team & Task Management System](./assets/task-management.png)

---

### 5. U-GAUR — Everyday E-Commerce & Instant Delivery App · `LIVE`
* **Live App:** [`ugaur.vercel.app`](https://ugaur.vercel.app/) · **Repo:** [`gaurunnati01-dev/MobileApp`](https://github.com/gaurunnati01-dev/MobileApp)
* **Built:** Amazon/Flipkart-inspired marketplace (`React 18`, `DummyJSON 194-Product API`, `India Postal Pincode API`, `Material UI v5`, `Framer Motion`, `React Router v6`, `Context API`) with SF Pro Display typography, Pond Ripple + Photo Trail + 3D Book Flip hero scenes, Lightning Deals, variant selectors (`Storage / Size / Color`), live pincode SLA/COD verification, 2-product spec comparison tray, and an interactive Payment Gateway (UPI QR Intent, Luhn-validated Card/RuPay, Netbanking, 3DS OTP & Failure/Retry idempotency, GST Invoice, and Live Order Tracking).

![U-GAUR — Everyday E-Commerce & Instant Delivery App](./assets/mobile-app.png)

---

## UI Studies, 3D & Creative Clones

<details>
<summary>Expand UI Studies &amp; Archived Prototypes (5 Projects)</summary>

<br/>

| Project | Stack | Status | Link | Preview |
| :--- | :--- | :--- | :--- | :--- |
| **Rejouice Motion & Scroll Study** | React 19, TS, GSAP, Lenis, SplitType | `LIVE` | [`rejouice-six.vercel.app`](https://rejouice-six.vercel.app) · [`Repo`](https://github.com/gaurunnati01-dev/UI-clone-of-rejouice-) | ![Rejouice Motion Study](./assets/rejouice-clone.png) |
| **3D Developer Showcase (`my-3d-portfolio`)** | React 19, Three.js / R3F, GSAP | `LIVE` | [`my-3d-portfolio-blond.vercel.app`](https://my-3d-portfolio-blond.vercel.app) · [`Repo`](https://github.com/gaurunnati01-dev/my-3d-portfolio) | ![3D Showcase](./assets/my-3d-portfolio.png) |
| **Editorial Swiss-Grid Study (`demo-portfolio`)** | HTML5, CSS3, Tailwind CSS | `CODE ONLY` | [`Repo`](https://github.com/gaurunnati01-dev/demo-portfolio) | ![Demo Portfolio](./assets/demo-portfolio.png) |
| **Locomotive Scroll & Parallax Study** | HTML5, CSS3, Vanilla JS | `CODE ONLY` | [`Repo`](https://github.com/gaurunnati01-dev/locomotive-scroll-website) | ![Locomotive Study](./assets/locomotive-effect.png) |
| **K72 Agency Grid UI Study** | React, Tailwind CSS, HTML5 | `PRIVATE / ARCHIVE` | *Archived local UI study* | ![K72 Study](./assets/k72-clone.png) |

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

## Experience & Target Roles

* **Full-Stack Intern — Moutups (Bangalore)** *(Completed · Aug 2025 – Oct 2026)*: Built responsive React / React Native UI flows, 7+ Node.js/Express & Python backend integrations, and production fixes across live PWA and recruiter apps.
* **B.Tech CSE — AKTU** *(2022 – 2026, CGPA 7.45/10)*: Coursework in DSA, DBMS, OS, Computer Networks, Software Engineering, and ML.
* **Seeking Full-Time Roles:** **SDE · Fullstack Developer · AI Engineer · Forward Deployed Engineer (FDE)** — Immediate joiner · Bangalore / pan-India.

---

## Contact

* **Portfolio:** [gaurunnati01-dev.github.io](https://gaurunnati01-dev.github.io/)
* **Email:** [gaurunnati01@gmail.com](mailto:gaurunnati01@gmail.com)
* **LinkedIn:** [linkedin.com/in/unnatigaur01-developer](https://www.linkedin.com/in/unnatigaur01-developer)
* **GitHub:** [github.com/gaurunnati01-dev](https://github.com/gaurunnati01-dev)
