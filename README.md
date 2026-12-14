<div align="center">
  <a href="https://jostinlopez-github-io.vercel.app">
    <img src="assets/hero-banner.png" alt="Jostin Mauricio Lopez Sobalbarro — Software & Operations Automation Engineer" width="100%" />
  </a>
</div>

<p align="center">
  <a href="https://jostinlopez-github-io.vercel.app"><strong>Portfolio</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://www.linkedin.com/in/jostin-lopez-b761261bb"><strong>LinkedIn</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="mailto:jostinlopezsobalbarro@gmail.com"><strong>jostinlopezsobalbarro@gmail.com</strong></a>
</p>

---

## About

**Software developer (full-stack, .NET & TypeScript)** in San José, Costa Rica, open to junior/associate full-stack, backend, desktop and applied-AI roles (remote or hybrid). I build business and desktop software that turns complex workflows—inventory reconciliation, workbook validation, localization pipelines, and LLM policy enforcement—into deterministic, testable tools.

### Flagship projects at a glance

| Project | What it is | Stack | Status | Evidence |
|---|---|---|---|---|
| [Mod Localization Workbench](https://github.com/D4RKL0RD-J0571N/mod-localization-workbench) | Local-first desktop IDE for Skyrim mod localization; binary codecs, SQLite HITL guard, MCP server | C# .NET 9, React, SQLite | Released `v0.4.0` (Windows x64, unsigned) | 40 xUnit tests, CI, 4 releases |
| [ClearDock](https://github.com/D4RKL0RD-J0571N/cleardock-3way-reconciliation) | Offline 3-way reconciliation (PO / invoice / dock QC) across Web, WPF and CLI | C#, React 19, Python | Released `v1.0.0` (synthetic data) | xUnit + pytest + web tests, CI |
| [Lumina](https://github.com/D4RKL0RD-J0571N/Lumina-Automated-Context-Aware-Engagement---Compliance-Engine) · [demo](https://lumina-engine-two.vercel.app) | LLM broker with layered prompts, rule-based guardrails and PII redaction | TypeScript, FastAPI, Supabase Edge | Working prototype; rule-based (not semantic) scanning | pytest + frontend tests, CI |
| [La Mente del Guerrero](https://github.com/D4RKL0RD-J0571N/la-mente-del-guerrero) | Full-stack academy/commerce platform with RBAC, webhooks, scheduling | React 19, Express, Supabase | Released `v1.0.0` | 52 tests claimed in README, CI |
| [Signal Breacher](https://github.com/D4RKL0RD-J0571N/signal-breacher) | WebGL2 arcade roguelite with Android build | TypeScript, React 19, WebGL2 | Released `v2.6.0` | 38 `node:test` specs, CI |

All supply-chain/ERP projects are independent, built on synthetic or anonymized data, and are not employer systems.

My software work is grounded in day-to-day enterprise inventory operations as an **Inventory Analyst** at Tiendas Ekono (working with SAP S/4HANA and Embedded EWM), paired with independent full-stack and desktop engineering in **TypeScript/React**, **C#/.NET 9**, and **Python/FastAPI**.

> **Disclosure:** All supply-chain and ERP projects in this account are independent open-source applications built on synthetic or anonymized demonstration datasets to model general workflows. None are employer-deployed systems or contain proprietary company data.

---

## Flagship Projects

### 1. [ClearDock — Three-Way Inventory Reconciliation Suite](https://github.com/D4RKL0RD-J0571N/cleardock-3way-reconciliation) · [`v1.0.0`](https://github.com/D4RKL0RD-J0571N/cleardock-3way-reconciliation/releases/tag/v1.0.0)

<table>
  <tr>
    <td width="46%" valign="top">
      <a href="https://github.com/D4RKL0RD-J0571N/cleardock-3way-reconciliation">
        <img src="assets/screenshots/cleardock-semaforo.png" alt="ClearDock 3-Way Reconciliation Matrix" width="100%" />
      </a>
    </td>
    <td width="54%" valign="top">
      <p><strong>Problem Solved:</strong> Eliminates manual row-by-row spreadsheet cross-checking across Purchase Orders (<code>PO 43</code>), customs invoices (<code>41</code>), and dock Quality Control—replaces legacy <code>500</code>-row limits with streaming OpenXML reads tested past <code>600+</code> rows and catches <code>Cardinal Discrepancy</code> offsets, <code>Revuelto</code> SKU swaps, <code>Layout #4</code> complement errors, <code>IMP-207</code> ID corruption, premature blind-receiving claims, SAP clipboard coercion (<code>1E2</code> / <code>$-50.00</code>), and <code>.xlsm</code> VBA corruption.</p>
      <p><strong>Architecture:</strong> Shared deterministic domain logic across three offline runtimes: <code>.NET 9</code> WPF desktop (<code>net9.0</code> on SDK <code>9.0.312</code>; <code>.NET 10 LTS</code> retargeting planned), React 19 / TypeScript web app (<code>SheetJS</code> + <code>JSZip</code>), and Python CLI.</p>
      <p><strong>What Was Tested:</strong> <code>203</code> xUnit tests (<code>.NET 9</code> core, OpenXML pipelines, edge-case hardening), <code>55</code> Python <code>pytest</code> unit tests (<code>3</code> local-corpus tests skip cleanly in CI), and deterministic Node tests for the Web engine via GitHub Actions CI.</p>
      <p><strong>Measured Results:</strong> Cross-edition numerical parity verified on synthetic container fixtures (<code>IMP-901</code>, <code>IMP-909</code>, <code>IMP-184</code>) past <code>600+</code> rows; exports consolidated <code>AS:AT</code>/<code>AW:AY</code> strips and macro-safe <code>.xlsm</code> with <code>xl/vbaProject.bin</code> SHA-256 parity; reproducible <code>v1.0.0</code> Web and Windows x64 archives published with <code>SHA256SUMS.txt</code>.</p>
      <p><strong>Remaining Limitations:</strong> Supports <code>.xlsx</code>/<code>.xlsm</code> workbooks only (no legacy <code>.xls</code> or PDF ingestion); uses offline Excel and clipboard imports rather than live SAP RFC/OData connections; Windows x64 binaries are unsigned; built on synthetic datasets with no external company adoption or live deployment yet, and <code>Mov 641</code> dispatch schemas remain unimplemented.</p>
    </td>
  </tr>
</table>

---

### 2. [Mod Localization Workbench — Desktop Binary Engine & HITL IDE](https://github.com/D4RKL0RD-J0571N/mod-localization-workbench) · [`v0.4.0`](https://github.com/D4RKL0RD-J0571N/mod-localization-workbench/releases/tag/v0.4.0)

<table>
  <tr>
    <td width="46%" valign="top">
      <a href="https://github.com/D4RKL0RD-J0571N/mod-localization-workbench">
        <img src="assets/screenshots/mod-workbench-ide.png" alt="Mod Localization Workbench Desktop IDE" width="100%" />
      </a>
    </td>
    <td width="54%" valign="top">
      <p><strong>Problem Solved:</strong> Traditional Skyrim mod translators overwrite monolithic <code>.ESP</code> plugins, breaking load orders whenever mod authors release updates. This workbench generates zero-overwrite Dynamic String Distributor (<code>DSD</code>) packs, call-site-guarded <code>.PEX</code> patches, and SQLite-backed Human-in-the-Loop review with inline dialogue audio and book previews.</p>
      <p><strong>Architecture:</strong> Single-file <code>.NET 9</code> host (<code>net9.0-windows</code> on SDK <code>9.0.312</code>; <code>.NET 10 LTS</code> retargeting planned) integrating clean-room binary/audio codecs (<code>ESP</code>/<code>ESM</code>/<code>ESL</code> TLV, <code>.BSA</code>/LZ4, <code>.PEX</code>, Media Foundation <code>.FUZ</code>/<code>.XWM</code>), SQLite WAL + FTS5 with database-level <code>HITL_GUARD</code> triggers, a React 18 + Dockview + CodeMirror 6 UI, and a 14-tool <code>stdio</code> MCP server.</p>
      <p><strong>What Was Tested:</strong> <code>40</code> deterministic xUnit tests covering binary TLV round-trips, 3-tier <code>.PEX</code> safety locks, <code>.locdict</code> <code>N1</code>–<code>N6</code> dictionary cascade matching, <code>.FUZ</code>/<code>.XWM</code> audio transcoding, MCP <code>stdio</code> tools, and live WAL queue behavior, plus automated Windows x64 release builds (<code>v0.1.0</code>–<code>v0.4.0</code>).</p>
      <p><strong>Measured Results:</strong> Bit-for-bit passthrough verified on untouched <code>.ESP</code> records (identical pre/post SHA-256 digests) and reproducible self-contained Windows x64 executables packaged with <code>.sha256</code> verification files.</p>
      <p><strong>Remaining Limitations:</strong> Windows 10/11 x64 + WebView2 only; ships Skyrim SE/AE subrecord rules first (other titles require declarative <code>configs/*.json</code> additions); in-app <code>.dds</code> texture localization is documented architecture (<code>planned-texture-translation.md</code>) and not yet implemented; executables are unsigned.</p>
    </td>
  </tr>
</table>

---

### 3. [Lumina — Context-Aware AI Orchestration & Guardrail Engine](https://github.com/D4RKL0RD-J0571N/Lumina-Automated-Context-Aware-Engagement---Compliance-Engine) · [Live Demo](https://lumina-engine-two.vercel.app)

<table>
  <tr>
    <td width="46%" valign="top">
      <a href="https://github.com/D4RKL0RD-J0571N/Lumina-Automated-Context-Aware-Engagement---Compliance-Engine">
        <img src="assets/screenshots/lumina-architecture.png" alt="Lumina Orchestration and Guardrail Architecture" width="100%" />
      </a>
    </td>
    <td width="54%" valign="top">
      <p><strong>Problem Solved:</strong> Brokers multi-tenant LLM requests while isolating configured business personas so context from one domain does not contaminate another, and intercepts policy violations and unredacted PII before responses stream to end users.</p>
      <p><strong>Architecture:</strong> React + Vite frontend deployed on Vercel, Supabase Edge Functions (<code>Deno/TypeScript</code>) API gateway with FastAPI local development parity, L1/L2/L3 tripartite prompt hierarchy, deterministic compliance scanners, regex PII redaction, SSE streaming, and Prometheus telemetry.</p>
      <p><strong>What Was Tested:</strong> <code>6</code> backend <code>pytest</code> suites and <code>3</code> frontend test suites covering L1/L2/L3 prompt isolation, deterministic policy matching (security, legal, medical, ad-policy), cross-domain bleed-through detection, and regex PII redaction.</p>
      <p><strong>Measured Results:</strong> Live frontend deployed on Vercel wired to Supabase Edge Functions with unit-tested deterministic policy rejection and PII scrubbing across input and streamed output payloads.</p>
      <p><strong>Remaining Limitations:</strong> Compliance scanning relies on deterministic keyword/pattern rules rather than semantic or adversarial classifiers; live LLM inference requires an active or tunneled LM Studio endpoint (falling back cleanly when unavailable); the public demo uses session/local metrics rather than full multi-tenant PostgreSQL persistence and OAuth authentication.</p>
    </td>
  </tr>
</table>

---

## Technical Documentation & Full Repository Index

Expand the sections below for system architecture diagrams, additional public repositories, technical stack details, and work history.

<details>
<summary><strong>1. Architecture Overview & Core Technical Stack</strong></summary>

<br />

```mermaid
flowchart LR
    ERP["Operational Exposure\nSAP S/4HANA & EWM\nPO 43 · Inv 41 · Mov 101/641"] -.->|"Informs independent tools\n(synthetic datasets)"| OPS["Operations & ERP Tooling\nClearDock · OpsFlow 360\nRADAR · Fulcrum"]
    SYS["Desktop & Full-Stack Systems\nMod Workbench · La Mente del Guerrero\nNebulaView · Portfolio"]
    AI["Applied AI & Guardrails\nLumina · Enterprise AI CRM\nThe Vault"]

    classDef node fill:#111722,stroke:#30363d,color:#f0f6fc;
    classDef ref fill:#0d1117,stroke:#58a6ff,color:#c9d1d9;
    class OPS,SYS,AI node;
    class ERP ref;
```

| Area | Technologies |
|---|---|
| **Languages** | TypeScript, C#, Python, JavaScript, SQL, HTML5, CSS3 |
| **Frontend & Desktop** | React 19, Next.js 14, Vite, Tailwind CSS 4, WPF / MVVM (`.NET 9`), Dockview, CodeMirror 6, Tauri v2, Workbox PWA |
| **Backend & Persistence** | `.NET 9` (Clean Architecture), FastAPI, Express, Node.js, SQLite (`WAL` / `FTS5`), PostgreSQL, Supabase RLS, SQLAlchemy, Docker |
| **Data Pipelines & ERP** | `DocumentFormat.OpenXml`, SheetJS (`xlsx`), ExcelJS, JSZip, SHA-256 integrity checks, SAP S/4HANA & EWM workflows (`SAP GUI 7.00`, `ME80FN`, `SE16N`, `MB51`, movements `101` / `641`) |
| **Applied AI & Tooling** | Ollama, LM Studio, MCP (`stdio`), deterministic compliance guardrails, regex PII redaction, HITL queues, Qdrant, Tree-sitter AST |
| **Testing & Delivery** | xUnit, pytest, Vitest, Node.js native test runner, Playwright, GitHub Actions CI |

> **Runtime Note:** Maintained `.NET` projects (`ClearDock`, `Mod Localization Workbench`, `Fulcrum`) currently target `net9.0` against the installed `.NET 9.0.312` SDK. Because `.NET 9` STS reached end-of-support in November 2026, migration to `.NET 10 LTS` is planned.

</details>

<details>
<summary><strong>2. Additional Public Repositories (Operations, AI & Full-Stack)</strong></summary>

<br />

| Repository | Problem & Architecture | Verification & Scope |
|---|---|---|
| **[OpsFlow 360](https://github.com/D4RKL0RD-J0571N/opsflow-360)** | 6-stage import container control tower (Customs/DUA, SAP EWM `VL31N`/`HU`, Blind Putaway, QC, `Mov 101`/`641`) with Radar split-shipment matching, data hygiene alerts, 3-tab ExcelJS exports, and optional Google Sheets sync (`React 19`, `TypeScript`, `PWA`). | Release `v1.0.0` (PWA + single-file HTML) · `tsc --noEmit` + Vite CI · Synthetic demo data |
| **[RADAR Audit & Ledger](https://github.com/D4RKL0RD-J0571N/radar-audit-ledger)** | Framework-independent TypeScript financial audit engine parsing multi-year RADAR formats (A, B, C), repairing 1900 Excel date serial corruption in CBM columns, tracing PO chains, and reconciling OC, invoiced, physical, and Credit Notes. | Release `v1.0.0` · `22` engine unit tests · GitHub Actions CI · Synthetic demo data |
| **[Fulcrum](https://github.com/D4RKL0RD-J0571N/Fulcrum)** | Discrete-event warehouse simulation monorepo pairing a Next.js 14 control tower and TypeScript engine (`@fulcrum/sim-engine`) with a `.NET 9` simulation worker (`Fulcrum.SimWorker`) and Supabase PostgreSQL RLS. | Golden-file parity tests (`xUnit` + `Vitest` + `Playwright` specs) |
| **[La Mente del Guerrero](https://github.com/D4RKL0RD-J0571N/la-mente-del-guerrero)** | Modular digital academy, 21-day diary, PNL Basic/PRO LMS, Zoom mentorship scheduler, Student CRM, and ONVO commerce engine with 4-tier RBAC, IDOR guards, and HMAC-SHA256 webhooks (`React 19`, `Express`, `Supabase RLS`). | Release `v1.0.0` · `52` unit & E2E integration tests · GitHub Actions CI |
| **[Enterprise AI CRM](https://github.com/D4RKL0RD-J0571N/Enterprise-AI-CRM-Human-in-the-Loop-Orchestrator)** | FastAPI webhook and WebSocket WhatsApp CRM with Security Sentinel pre-scan, confidence gating, real-time operator Approve/Edit/Reject queue, SQLAlchemy `SecurityAudit` logging, Docker, and Prometheus `/metrics`. | Dockerized stack · `pytest` & `Playwright` specs |
| **[The Vault](https://github.com/D4RKL0RD-J0571N/the-vault)** | Local-first code archaeology tool combining Tree-sitter AST symbol extraction, content-hash incremental indexing, SQLite + Qdrant vector search, local Ollama (`Qwen2.5-Coder`) documentation, FastAPI, and Tauri v2. | Phase 1 backend scanner/parser only (UI not built) · `95%` `pytest` coverage (measured) |
| **[NebulaView](https://github.com/D4RKL0RD-J0571N/nebula-view)** | Bilingual (`EN` / `ES-419`) media discovery app built on Next.js 14, TypeScript, TMDB metadata, TanStack Query, Upstash Redis, and Supabase persistence. | [Live Demo](https://nebula-view.vercel.app) |
| **[jostinlopez.github.io](https://github.com/D4RKL0RD-J0571N/jostinlopez.github.io)** | Personal portfolio (`React 19`, `Vite`, `Tailwind`, `i18next` EN/ES) featuring local screenshots, dual-track PDF CVs, and schema-validated JSON content. | [Live Site](https://jostinlopez-github-io.vercel.app) · `13` Vitest tests + ESLint + Ajv CI |

</details>

<details>
<summary><strong>3. Work History, Education & Languages</strong></summary>

<br />

- **Inventory Analyst — Tiendas Ekono** (San José, Costa Rica · Sep 2026 – Present; promoted Oct 2026 after starting as E-commerce Order Picker Sep – Oct 2026): Import container receiving controls, `PO 43` and nationalization invoice `41` tracking, Handling Unit verification, DUA workflows, daily SAP S/4HANA & Embedded EWM operations (`SAP GUI 7.00`, `ME80FN`, `SE16N`, `MB51`, `101`/`641`), operational reconciliations, and supplier credit notes (`NCR`).
- **Customer Support & Technical Advisor — ExtremeTech** (Heredia, Costa Rica · Nov 2023 – Jun 2025): Structured root-cause diagnostics for Windows hardware, software, networking, and VoIP (`MicroSIP`); authored internal troubleshooting guides for the company's first dedicated support division and mentored incoming agents.
- **AI / Computer Vision Data Annotation Contractor — Confidential Client** (Remote · 2023): Pixel segmentation masks, object classification, bounding labels, and multi-frame tracking audits on autonomous and robotic perception datasets.
- **Prior Operations Roles — Caccio's Rock Bar-Restaurant (Jan 2022 – Nov 2023) & Almacenes SIMAN (Jan 2018 – Dec 2020):** Progressed to bar operations lead documenting inventory and cash procedures; earlier supported retail logistics and inventory handling.
- **Education & Coursework:** Computer Systems Engineering coursework, paused (Universidad Fidélitas — no completed degree); Animation & Visual Design coursework, incomplete (Universidad LCI Veritas); CCNAv7: Introduction to Networks coursework (Cisco Networking Academy).
- **Languages:** Spanish (Native) · English (C1 Reading, Writing, and Listening; Basic/Developing Spoken — proficient in technical documentation and written/async collaboration).

</details>
