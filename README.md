<p align="center">
  <img
    src="assets/github-profile-banner.png"
    alt="Sargunan C — Software Engineer & Product Builder"
    width="100%"
  />
</p>

<h1 align="center">Sargunan C</h1>

<p align="center">
  <strong>Software Engineer &amp; Product Builder</strong><br/>
  Building ideas into working products across software, AI, data and technology.
</p>

<p align="center">
  B.Tech ECE (2022–2026), SASTRA Deemed University &nbsp;·&nbsp; Bengaluru, India
</p>

<p align="center">
  <a href="https://sargunan-engineering-portfolio.vercel.app/">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://github.com/Sargunan-c">GitHub</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/sargunan-chandran16/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:csargunan04@gmail.com">Email</a>
</p>

---

## About Me

I am a 2026 Electronics and Communication Engineering graduate who independently designs, architects, and ships working products across **full-stack software**, **applied AI & automation**, **data analytics**, and **embedded firmware**.

My engineering focus is ownership across the full lifecycle—from translating problem constraints into modular architectures to writing automated verification suites, documenting scope boundaries transparently, and shipping usable applications.

---

## Engineering Domains

- **Software Engineering** — Type-safe React, Next.js, and TypeScript applications, accessible UI component systems, real-time WebSocket feeds, and offline-first web architectures.
- **AI & Automation** — LLM integrations, retrieval-augmented generation (RAG) pipelines, semantic vector search with Qdrant, voice-interactive interfaces, and n8n structured extraction workflows.
- **Data & Analytics** — End-to-end SQL analytical pipelines, DuckDB and SQLite data modeling, Power BI/DAX reporting, Streamlit operations dashboards, and leakage-free predictive baselines.
- **Embedded Engineering** — Freestanding ISO C11 firmware, deterministic finite-state machines, fault injection and recovery logic, Python `ctypes`/Pytest Software-in-the-Loop (SIL) verification, and WebAssembly simulation.

---

## Featured Projects

### Software Engineering

#### 1. Accessible UI & 100K Virtualized Data Grid
An accessible React 18 and TypeScript component library (`Button`, `Input`, `Select`, `Modal`, `Toast`, `Tooltip`, `Skeleton`, `Pagination`, generic `Table<T>`) paired with a 100,000-row virtualized `DataGrid` supporting sorting, column resizing, left/right pinning, shift-range selection, roving-tabindex keyboard navigation, and light/dark themes.

- **Technologies:** React 18, TypeScript (strict), `@tanstack/react-table`, `@tanstack/react-virtual`, CSS Modules, Storybook 8, Vitest, Playwright, `@axe-core/playwright`
- **Verified Results:** 52/52 Vitest unit and integration tests passing across 11 test files; 15-scenario Playwright E2E suite, 7 `axe-core` audits (0 serious/critical violations reported), and 4 visual regression snapshots; documented Chromium benchmarks mounting 17 initial / 21 scrolling DOM rows for 100K records (3.85 ms Node multi-field filter, 42.1–60.0 FPS smooth scroll).
- **Links:** [Repository](https://github.com/sargunan-c/accessible-ui-datagrid)

#### 2. FirstHire — Real-Time, Offline-First Job Discovery Platform
A full-stack job discovery PWA featuring a virtualized role feed (120+ listings), live WebSocket role streaming queued in a non-intrusive `LiveUpdatePill`, optimistic save/unsave with server error rollback, and offline mutation queuing persisted in IndexedDB.

- **Technologies:** React 18, TypeScript, Zustand, IndexedDB (`idb`), `@tanstack/react-virtual`, Workbox PWA, Node.js, Express, `ws` WebSockets, Vitest, Playwright
- **Verified Results:** 12/12 Vitest tests passing across 5 suites; 3 Playwright E2E and offline-sync scenarios (`firsthire.spec.ts`); 0 critical or serious `axe-core` violations recorded on `/` (43 passes) and `/saved` (37 passes); live Vercel frontend and Render WebSocket backend.
- **Links:** [Repository](https://github.com/sargunan-c/firsthire) · [Live Demo](https://firsthire-rho.vercel.app/)

---

### AI & Automation

#### 3. VocabMate — AI Voice Vocabulary Coach
A voice-first English vocabulary coach implementing a 3-step speaking workflow—audio pronunciation with syllable stress, browser speech recognition, and sentence evaluation—powered by server-side Gemini 2.5 Flash routes with a deterministic curated fallback mode so sessions run cleanly even without an external API key.

- **Technologies:** Next.js 15, React 19, TypeScript, Tailwind CSS, Google Gemini 2.5 Flash API, Web Speech API (`SpeechRecognition` & `SpeechSynthesis`), LocalStorage
- **Verified Results:** Ships 32 curated workplace vocabulary profiles across 3 difficulty tiers, daily 5-question comprehension challenges, streak tracking, and zero-downtime fallback evaluation; deployed live on Vercel.
- **Links:** [Repository](https://github.com/sargunan-c/vocabmate) · [Live Demo](https://vocabmate-inky.vercel.app/)

#### 4. RAG-Powered Component Specification Assistant
An end-to-end Retrieval-Augmented Generation workflow that ingests technical PDF datasheets via recursive text splitting and vector embeddings into Qdrant, then routes natural-language engineering questions through an agent that grounds answers in retrieved datasheet chunks.

- **Technologies:** n8n, Groq LLM, Hugging Face Embeddings, Qdrant Vector Database, PDF Extraction, Recursive Text Splitting
- **Verified Results:** Dual-pipeline architecture (document ingestion + Qdrant-backed chat agent) exported as reproducible workflow JSON with verified execution and grounded answer screenshots in the repository.
- **Links:** [Repository](https://github.com/sargunan-c/rag-component-specification-assistant)

---

### Data & Analytics

#### 5. DeliveryLens — E-Commerce Logistics & Operations Intelligence
An interactive SQL-backed operations intelligence platform analyzing 99,441 Brazilian Olist orders (96,478 delivered) across 8 analytical views to isolate merchant packaging lag from carrier transit delays, quantify the customer review cliff, and estimate checkout delay risk.

- **Technologies:** Python, DuckDB 2.0, SQL, Streamlit, Pandas, NumPy, Plotly
- **Verified Results:** 9/9 automated Python validation tests passing against DuckDB, reconciling an 8.11% late delivery rate (9.55-day avg delay, 12.56-day avg transit, 4.09/5 avg review score, R$ 15.84M GMV) and a leakage-free pure-NumPy logistic regression model (89.8% test accuracy across 19,296 test samples).
- **Links:** [Repository](https://github.com/sargunan-c/deliverylens) · [Live Demo](https://deliverylens-analytics.streamlit.app/)

---

### Embedded Engineering

#### 6. Virtual ECU Firmware V&V Automation Lab
A Software-in-the-Loop (SIL) automotive Electronic Control Unit environment pairing modular Embedded C11 firmware (7 operating states, dual-channel throttle plausibility, fault injection, and UDS/ISO 14229 & ISO 26262-inspired degradation logic) with Python `ctypes` + Pytest verification and multi-format reporting.

- **Technologies:** Embedded C11, Python, `ctypes`, Pytest, JSON / CSV / HTML Reporting
- **Verified Results:** 26/26 Pytest cases passing in 1.36s across boundary, fault-recovery, functional, sensor, and negative test suites, generating structured JSON, CSV, and an interactive HTML verification dashboard *(software-only SIL simulation; no physical ECU hardware)*.
- **Links:** [Repository](https://github.com/sargunan-c/virtual-ecu-firmware-vnv-lab) · [Live Dashboard](https://virtual-ecu-firmware-vnv-lab.vercel.app/dashboard.html)

---

<details>
<summary><strong>More Completed Projects by Domain</strong></summary>

- **Software Engineering — [CareerFlow](https://github.com/sargunan-c/careerflow)** ([Live Demo](https://careerflow-pi-three.vercel.app/)) · Next.js 15, TypeScript, Supabase (PostgreSQL + RLS), Zod, Recharts · Graduate job pipeline tracker with local deterministic JD parsing and 20/20 Vitest tests passing.
- **AI & Automation — [AI Supply Chain RFQ Email Parser](https://github.com/sargunan-c/ai-supply-chain-rfq-email-parser)** · n8n, Groq LLM, IMAP, JSON validation, Google Sheets · Automated supplier email ingestion, schema validation, and structured spreadsheet logging.
- **Data & Analytics — [Customer Churn Analysis](https://github.com/sargunan-c/customer-churn-analysis)** · Python, SQLite, SQL, Pandas, Scikit-learn · Analyzed 7,043 Telco accounts (26.54% churn, \$139.1K MRR exposure) with SQL segmentation and a logistic regression baseline (80.62% accuracy, 0.8422 ROC-AUC).
- **Data & Analytics — [Olist E-Commerce BI Analysis](https://github.com/sargunan-c/ecommerce-business-performance-analysis)** & **[Sales Performance Dashboard](https://github.com/sargunan-c/sales-performance-dashboard)** · SQL, Python, Excel, Power BI (`.pbip` / TMDL / DAX) · Multi-tool KPI reconciliation across 99,441 Olist orders and 51,290 Superstore records.
- **Embedded Engineering — [Sensor Fault Controller](https://github.com/sargunan-c/sensor-fault-controller)** ([Live Wasm Demo](https://sensor-fault-controller.vercel.app/)) & **[Firmware Validation Framework](https://github.com/sargunan-c/firmware-validation-framework)** ([Live Console](https://firmware-validation-framework.onrender.com/)) · Freestanding ISO C11 FSM (7.4 KB `.wasm`, 0 B heap, 31/31 C & Wasm scenarios) paired with a zero-dependency Python subprocess regression runner (37/37 test cases, 16 unit tests).

</details>

---

## Technical Skills

| Category | Technologies & Practices |
| --- | --- |
| **Languages** | Python, TypeScript, JavaScript, C (ISO C11), SQL, HTML5, CSS3 |
| **Software & Frontend** | React 18/19, Next.js 15, Node.js, Express, Tailwind CSS, CSS Modules, Zustand, IndexedDB, WebSockets, Workbox PWA, Storybook |
| **AI & Automation** | Google Gemini API, Groq LLM, RAG Pipelines, Qdrant Vector Search, Hugging Face Embeddings, Web Speech API, JSON Validation, n8n |
| **Data & Analytics** | DuckDB, SQLite, Pandas, NumPy, Scikit-learn, Plotly, Power BI (TMDL / DAX), Excel, Recharts |
| **Embedded & Verification** | Embedded C11, Finite-State Machines (FSM), Software-in-the-Loop (SIL) Simulation, Fault Injection, Hysteresis Logic, Python `ctypes`, WebAssembly |
| **Testing & Tooling** | Vitest, React Testing Library, Playwright, `axe-core`, Pytest, Git, GitHub, Docker, Vercel, Render |

---

## Engineering Approach

- **Modular Separation of Concerns:** Keep core domain logic independent of UI frameworks, transport layers, and simulated hardware interfaces so behavior stays testable and portable.
- **Verification Over Assumptions:** Pair implementations with automated unit, boundary, fault-injection, E2E, and accessibility suites (`Vitest`, `Pytest`, `Playwright`, `axe-core`) to verify real behavior.
- **Resilient Failure Handling:** Design explicit fallbacks and safe defaults—including offline mutation queues with rollback, deterministic no-API fallback modes, and leakage-free analytical splits.
- **Transparent Scope:** Document benchmarks, assumptions, and hardware-simulation boundaries clearly alongside working demos.

---

## Education

**B.Tech in Electronics and Communication Engineering**  
SASTRA Deemed University · 2022–2026

---

## Current Technical Interests

- High-craft full-stack web products, accessible UI systems, and resilient client-side architectures
- Grounded AI applications, retrieval pipelines, and dependable automation workflows
- Analytical data products, SQL performance modeling, and decision-support dashboards
- Systems reliability, automated testing frameworks, and software-in-the-loop verification

---

## Connect

<p align="center">
  <a href="https://sargunan-engineering-portfolio.vercel.app/">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://github.com/Sargunan-c">GitHub</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/sargunan-chandran16/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:csargunan04@gmail.com">csargunan04@gmail.com</a>
</p>
