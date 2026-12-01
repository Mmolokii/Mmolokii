# Hi, I'm Mmoloki 👋

**Software engineer from Johannesburg, building reliable systems: real-time sync, security tooling and payments.**

I'm a Computer Science student at IIE Emeris (graduating 2027). I care about the unglamorous parts of software that decide whether it actually works: edits that survive a dropped connection, retries that don't double-charge, and performance numbers that come from a measured run, not a guess.

---

### 🔨 Building now

**[Lockstep](https://github.com/Mmolokii/lockstep)**: a real-time collaborative code editor in the browser. *TypeScript · Next.js · CodeMirror 6 · Yjs · Node · Postgres · Redis*
Yjs handles the CRDT merging; everything around it is built by hand: the WebSocket sync server and wire protocol, reconnection, persistence, permissions and scaling.
- **Done:** a from-scratch RGA text CRDT with convergence tests (20,000 randomised runs against both it and Yjs), and a local-first editor with 14 languages, live on [Vercel](https://lockstep-ebon.vercel.app)
- **In progress:** the sync server: rate and size limits, backpressure, heartbeats, graceful drain, health checks, Prometheus metrics, and a client with capped full-jitter reconnection
- E2E tests on Chromium, Firefox and WebKit, enforced bundle budgets, and every decision recorded as an ADR

**[Trapline](https://github.com/Mmolokii/trapline)**: decoy credentials that catch macOS infostealers in the act. *Go · macOS Endpoint Security*
It plants realistic decoy wallets, browser profiles and keys where stealers look. When a process touches one, it's identified, frozen and reported.
- **Done:** the event pipeline from Apple's Endpoint Security, with delivery latency measured on a real Mac
- **In progress:** the bait engine: decoy generators with anti-fingerprinting tests and a symlink-safe placement planner
- A written threat model that's honest about what it can't do

**[surefetch](https://github.com/Mmolokii/surefetch)**: a typed HTTP client for TypeScript, with Zod-typed responses, typed errors, timeouts, and retries with idempotency keys so a lost response never charges anyone twice. *Just started.*

---

### 🚀 Built

**[Crunch](https://github.com/Mmolokii/Crunch)**: a workload-awareness app for university students, built with Tshiamo Aphane and sponsored by the HIVE Student Innovation Programme.
It reads a student's Brightspace calendar, scores how heavy each upcoming week will be, flags same-day clashes between high-stakes assessments, and gives lecturers an anonymised view of their cohort's load.
*TanStack Start · Supabase Postgres with row-level security · a Next.js calendar-sync service*

**[Lexicon](https://github.com/Mmolokii/Lexicon)**: a browser-based JSON explorer and diff tool in vanilla JavaScript, with zero dependencies.

**Taggs storefront**: a rebuild of a live menswear store's Shopify theme with a custom design system. *(Client work, so the code is private.)*

---

### 💼 Experience

**Developer · Taggs** (menswear boutique, Sandton City), part-time
Shopify theme development and data pipelines for a live retail store.

**University projects**
Cloud and backend work in C#/.NET: Azure Functions with Table Storage, queues and an API gateway, containerised with Docker (group project), and a REST API with a SQL Server schema for an events platform.

---

### 🧰 Tech

**Main stack:** TypeScript · Node.js · React · Next.js · PostgreSQL · Redis · Docker · GitHub Actions · Vitest · Playwright

**Also worked with:** Go · Java · C# / .NET · Azure · SQL Server · Supabase · Kotlin · Shopify

**How I work:** small PRs behind required CI checks, tests that prove the hard properties (convergence, no lost data), measured performance budgets, threat models for security work, and an ADR for every decision someone could ask "why?" about.

---

### ✍️ Writing

I write up the hard problems I hit while building. First post coming January 2027.

---

### 📫 Get in touch

I'm looking for **graduate software engineering roles starting in 2028**, and vacation work before then. Payments, fintech, developer tools and security especially.

[LinkedIn](https://www.linkedin.com/in/mmoloki-kgololosego-00b182256) · [Email](mailto:mmoloki.kgolo@gmail.com) · Johannesburg, South Africa
