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

## Engineering Snapshot & Verified KPIs

<div align="center">
  <img src="assets/kpi-matrix.png" alt="Verified Engineering KPIs — 385+ Automated Tests, 5 Versioned Releases, 3 Hosted Deployments, 3 Core Runtimes" width="100%" />
</div>

<br />

Software engineer combining full-stack and desktop engineering (`TypeScript`, `React`, `C# / .NET 9`, `Python / FastAPI`) with current enterprise inventory operations (`Inventory Analyst` at Tiendas Ekono, working daily in SAP S/4HANA and Embedded EWM). I build deterministic operational systems, clean-room binary and OpenXML document processors, and guardrail-enforced AI applications backed by automated verification.

> **Scope Note:** All supply-chain and ERP projects in this account are independent open-source systems built on synthetic or anonymized demonstration datasets to model general workflows. None are employer-deployed systems or contain proprietary company data.

---

## Architecture & Domain Topology

```mermaid
flowchart LR
    subgraph OPS["Operations & ERP Automation"]
        CD["ClearDock (v1.0.0)\n.NET 9 WPF · React 19 · CLI\n203 xUnit + 55 pytest"]
        OF["OpsFlow 360 (v1.0.0)\n6-Stage SAP/EWM Control Tower\nReact 19 · ExcelJS · PWA"]
        RD["RADAR Audit & Ledger (v1.0.0)\nMulti-Year PO Chain & NC Engine\n22 Unit Tests · Portable HTML"]
        FL["Fulcrum\nDiscrete-Event Sim Monorepo\nNext.js 14 · .NET 9 · Supabase RLS"]
    end

    subgraph SYS["Desktop & Full-Stack Systems"]
        MLW["Mod Localization Workbench (v0.4.0)\n.NET 9 Binary/Audio · SQLite WAL\nReact 18 Dockview · 14-Tool MCP · 40 xUnit"]
        LMG["La Mente del Guerrero (v1.0.0)\nAcademy · LMS · ONVO Commerce\nReact 19 · Express · 52 Tests"]
        NV["NebulaView\nBilingual Media Discovery\nNext.js 14 · Redis · Supabase"]
    end

    subgraph AI["Applied AI & Guardrails"]
        LUM["Lumina Compliance Engine\nL1/L2/L3 Isolation · PII Redaction\nVercel · Deno Edge · FastAPI"]
        CRM["Enterprise AI CRM\nSecurity Sentinel · WebSocket HITL\nFastAPI · SQLAlchemy · Prometheus"]
        VLT["The Vault\nTree-sitter AST · Qdrant · Ollama\nFastAPI · Tauri v2 · 98% pytest Cov."]
    end

    SAP["Operational Exposure\nSAP S/4HANA & EWM\nPO 43 · Inv 41 · Mov 101/641"] -.->|"Informs deterministic domain rules\n(synthetic demo datasets)"| OPS

    classDef domain fill:#111722,stroke:#30363d,color:#f0f6fc;
    classDef erp fill:#0d1117,stroke:#58a6ff,color:#c9d1d9;
    class CD,OF,RD,FL,MLW,LMG,NV,LUM,CRM,VLT domain;
    class SAP erp;
```

---

## Visual Showcase — Flagship Systems

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/D4RKL0RD-J0571N/cleardock-3way-reconciliation">
        <img src="assets/screenshots/cleardock-semaforo.png" alt="ClearDock — 3-Way Inventory Reconciliation Status Matrix" width="100%" />
      </a>
      <p>
        <strong><a href="https://github.com/D4RKL0RD-J0571N/cleardock-3way-reconciliation">ClearDock — 3-Way Inventory Reconciliation</a></strong> &nbsp;|&nbsp; <a href="https://github.com/D4RKL0RD-J0571N/cleardock-3way-reconciliation/releases/tag/v1.0.0"><code>v1.0.0</code></a><br />
        <sub>.NET 9 WPF + React 19 + Python CLI parity reconciling PO 43, invoice 41, and dock QC. Cardinal Discrepancy accounting, Largest-Remainder BOM splitting, blind-receiving NCR protection, and SHA-256 macro-safe <code>.xlsm</code> export (<strong>203 xUnit + 55 pytest + Web tests</strong>).</sub>
      </p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/D4RKL0RD-J0571N/opsflow-360">
        <img src="assets/screenshots/opsflow-dashboard.png" alt="OpsFlow 360 — Logistics and SAP EWM Control Tower" width="100%" />
      </a>
      <p>
        <strong><a href="https://github.com/D4RKL0RD-J0571N/opsflow-360">OpsFlow 360 — Logistics &amp; SAP EWM Control Tower</a></strong> &nbsp;|&nbsp; <a href="https://github.com/D4RKL0RD-J0571N/opsflow-360/releases/tag/v1.0.0"><code>v1.0.0</code></a><br />
        <sub>Offline React 19 / TypeScript PWA and single-file HTML bundle tracking containers across 6 stages (Customs/DUA, SAP EWM <code>VL31N</code>/<code>HU</code>, Blind Putaway, QC, <code>Mov 101</code>, <code>Mov 641</code>) with Radar split-shipment matching, hygiene diagnostics, and 3-tab ExcelJS reports.</sub>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/D4RKL0RD-J0571N/radar-audit-ledger">
        <img src="assets/screenshots/radar-dashboard.png" alt="RADAR Audit and Ledger — Import Financial Reconciliation" width="100%" />
      </a>
      <p>
        <strong><a href="https://github.com/D4RKL0RD-J0571N/radar-audit-ledger">RADAR Audit &amp; Ledger — PO Chain &amp; NC Audit</a></strong> &nbsp;|&nbsp; <a href="https://github.com/D4RKL0RD-J0571N/radar-audit-ledger/releases/tag/v1.0.0"><code>v1.0.0</code></a><br />
        <sub>Framework-independent TypeScript financial audit engine (<strong>22 unit tests</strong>) parsing multi-year RADAR formats (A, B, C), repairing 1900 Excel date serial corruption in CBM columns, tracing cross-container PO rollovers, and auditing Ordered vs. Invoiced vs. Physical vs. Credit Notes.</sub>
      </p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/D4RKL0RD-J0571N/mod-localization-workbench">
        <img src="assets/screenshots/mod-workbench-ide.png" alt="Mod Localization Workbench — Desktop Binary and HITL IDE" width="100%" />
      </a>
      <p>
        <strong><a href="https://github.com/D4RKL0RD-J0571N/mod-localization-workbench">Mod Localization Workbench — Binary &amp; HITL IDE</a></strong> &nbsp;|&nbsp; <a href="https://github.com/D4RKL0RD-J0571N/mod-localization-workbench/releases/tag/v0.4.0"><code>v0.4.0</code></a><br />
        <sub>Clean-room <code>.NET 9</code> binary/audio engine (<code>ESP</code>/<code>ESM</code>/<code>ESL</code> TLV passthrough, <code>.BSA</code>/LZ4, 3-tier <code>.PEX</code> allowlist, <code>.FUZ</code>/<code>.XWM</code> audio) paired with SQLite WAL + FTS5 + <code>HITL_GUARD</code> triggers, React 18 Dockview UI, and a 14-tool <code>stdio</code> MCP server (<strong>40 xUnit tests</strong>).</sub>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/D4RKL0RD-J0571N/Lumina-Automated-Context-Aware-Engagement---Compliance-Engine">
        <img src="assets/screenshots/lumina-architecture.png" alt="Lumina — Context-Aware AI Orchestration and Compliance Architecture" width="100%" />
      </a>
      <p>
        <strong><a href="https://github.com/D4RKL0RD-J0571N/Lumina-Automated-Context-Aware-Engagement---Compliance-Engine">Lumina — AI Compliance &amp; Orchestration Engine</a></strong> &nbsp;|&nbsp; <a href="https://lumina-engine-two.vercel.app">Live Demo</a><br />
        <sub>Tripartite L1/L2/L3 prompt isolation preventing cross-domain bleed-through, deterministic policy guardrails, regex PII redaction, per-chunk SSE streaming validation, Supabase Deno Edge Functions, FastAPI parity backend, and Prometheus telemetry.</sub>
      </p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/D4RKL0RD-J0571N/la-mente-del-guerrero">
        <img src="assets/screenshots/lmg-home.png" alt="La Mente del Guerrero — Digital Academy, LMS and Commerce Platform" width="100%" />
      </a>
      <p>
        <strong><a href="https://github.com/D4RKL0RD-J0571N/la-mente-del-guerrero">La Mente del Guerrero — Academy, LMS &amp; Commerce</a></strong> &nbsp;|&nbsp; <a href="https://github.com/D4RKL0RD-J0571N/la-mente-del-guerrero/releases/tag/v1.0.0"><code>v1.0.0</code></a><br />
        <sub>Modular full-stack platform in React 19, TypeScript, Express, and Supabase PostgreSQL RLS unifying a 21-day diary, Basic/PRO LMS tracks, Zoom mentorship scheduling, Student CRM, and ONVO commerce with 4-tier RBAC and HMAC-SHA256 webhooks (<strong>52 passing tests</strong>).</sub>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/D4RKL0RD-J0571N/Fulcrum">
        <img src="assets/screenshots/fulcrum-architecture.png" alt="Fulcrum — Discrete-Event Warehouse Simulation Architecture" width="100%" />
      </a>
      <p>
        <strong><a href="https://github.com/D4RKL0RD-J0571N/Fulcrum">Fulcrum — Discrete-Event Warehouse Optimization</a></strong><br />
        <sub>Multi-tier distribution center monorepo pairing Next.js 14 and TypeScript (<code>@fulcrum/sim-engine</code>) with a <code>.NET 9</code> simulation worker (<code>Fulcrum.SimWorker</code>) verified by golden-file parity tests, PCG-32 seeded clocks, and Supabase RLS ledgers.</sub>
      </p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/D4RKL0RD-J0571N/Enterprise-AI-CRM-Human-in-the-Loop-Orchestrator">
        <img src="assets/screenshots/crm-hitl-architecture.png" alt="Enterprise AI CRM — Human-in-the-Loop WhatsApp Orchestrator Architecture" width="100%" />
      </a>
      <p>
        <strong><a href="https://github.com/D4RKL0RD-J0571N/Enterprise-AI-CRM-Human-in-the-Loop-Orchestrator">Enterprise AI CRM</a></strong> &amp; <strong><a href="https://github.com/D4RKL0RD-J0571N/the-vault">The Vault</a></strong><br />
        <sub>FastAPI + WebSocket WhatsApp HITL orchestrator with Security Sentinel pre-scan and Prometheus metrics, alongside an offline Tree-sitter + Qdrant + Ollama code archaeology backend achieving <strong>98% pytest coverage</strong>.</sub>
      </p>
    </td>
  </tr>
</table>

---

## Verification, CI & Engineering Standards

| Repository | Primary Runtime | Automated Verification | Release / Deployment |
|---|---|---|---|
| [cleardock-3way-reconciliation](https://github.com/D4RKL0RD-J0571N/cleardock-3way-reconciliation) | `C# .NET 9` · `React 19` · `Python` | `203` xUnit + `55` pytest + Web core tests | GitHub Actions CI + `v1.0.0` (`SHA256SUMS.txt`) |
| [la-mente-del-guerrero](https://github.com/D4RKL0RD-J0571N/la-mente-del-guerrero) | `React 19` · `Express` · `Supabase` | `52` unit & E2E integration tests | GitHub Actions CI + `v1.0.0` |
| [mod-localization-workbench](https://github.com/D4RKL0RD-J0571N/mod-localization-workbench) | `C# .NET 9` · `React 18` · `SQLite` | `40` deterministic xUnit tests | Release `v0.4.0` (Windows x64 portable + `.sha256`) |
| [radar-audit-ledger](https://github.com/D4RKL0RD-J0571N/radar-audit-ledger) | `TypeScript` · `React 19` | `22` engine unit tests | GitHub Actions CI + `v1.0.0` (`SHA256SUMS.txt`) |
| [opsflow-360](https://github.com/D4RKL0RD-J0571N/opsflow-360) | `TypeScript` · `React 19` · `PWA` | `tsc --noEmit` + Vite build verification | GitHub Actions CI + `v1.0.0` (`SHA256SUMS.txt`) |
| [the-vault](https://github.com/D4RKL0RD-J0571N/the-vault) | `Python` · `FastAPI` · `Qdrant` | `98%` backend `pytest` coverage (Phase 1) | Local-first Docker / Tauri architecture |
| [Lumina](https://github.com/D4RKL0RD-J0571N/Lumina-Automated-Context-Aware-Engagement---Compliance-Engine) | `TypeScript` · `Deno` · `FastAPI` | `6` backend `pytest` + `3` frontend suites | Live on [Vercel](https://lumina-engine-two.vercel.app) + Supabase Edge |
| [Fulcrum](https://github.com/D4RKL0RD-J0571N/Fulcrum) | `Next.js 14` · `C# .NET 9` | Golden-file parity (`xUnit` + `Vitest` + `Playwright`) | Monorepo architecture |
| [jostinlopez.github.io](https://github.com/D4RKL0RD-J0571N/jostinlopez.github.io) | `React 19` · `Vite` · `Tailwind` | `13` Vitest + ESLint + Ajv schema validation | Live on [Vercel](https://jostinlopez-github-io.vercel.app) |

---

## Core Technical Stack

| Layer | Technologies |
|---|---|
| **Languages** | TypeScript, C#, Python, JavaScript, SQL, HTML5, CSS3 |
| **Frontend & Desktop** | React 19, Next.js 14, Vite, Tailwind CSS 4, WPF / MVVM (`.NET 9`), Dockview, CodeMirror 6, Tauri v2, Workbox PWA |
| **Backend & Persistence** | `.NET 9` (Clean Architecture), FastAPI, Express, Node.js, SQLite (`WAL` / `FTS5`), PostgreSQL, Supabase RLS, SQLAlchemy, Docker |
| **Data Pipelines & ERP** | `DocumentFormat.OpenXml`, SheetJS (`xlsx`), ExcelJS, JSZip, SHA-256 integrity checks, SAP S/4HANA & EWM workflows (`SAP GUI 7.00`, `ME80FN`, `SE16N`, `MB51`, movements `101` / `641`) |
| **Applied AI & Tooling** | Ollama, LM Studio, MCP (`stdio`), deterministic compliance guardrails, regex PII redaction, HITL queues, Qdrant, Tree-sitter AST |
| **Testing & Delivery** | xUnit, pytest, Vitest, Node.js native test runner, Playwright, GitHub Actions CI |

---

## Experience & Credentials

<details>
<summary><strong>Work History, Education & Languages</strong></summary>

<br />

- **Inventory Analyst — Tiendas Ekono** (San José, Costa Rica · Sep 2026 – Present; promoted Oct 2026 after starting as E-commerce Order Picker Sep – Oct 2026): Manage import container receiving controls, `PO 43` and nationalization invoice `41` tracking, Handling Unit verification, DUA workflows, daily SAP S/4HANA & Embedded EWM operations (`SAP GUI 7.00`, `ME80FN`, `SE16N`, `MB51`, `101`/`641`), operational reconciliations, and supplier credit notes (`NCR`).
- **Customer Support & Technical Advisor — ExtremeTech** (Heredia, Costa Rica · Nov 2023 – Jun 2025): Diagnosed Windows hardware, software, networking, and VoIP (`MicroSIP`) connectivity incidents via structured root-cause analysis; authored troubleshooting guides for the company's first dedicated support division and mentored incoming agents.
- **AI / Computer Vision Data Annotation Contractor — Confidential Client** (Remote · 2023): Produced and audited pixel segmentation masks, object classifications, bounding labels, and multi-frame tracking annotations across autonomous and robotic perception video datasets.
- **Prior Operations Roles — Caccio's Rock Bar-Restaurant (Jan 2022 – Nov 2023) & Almacenes SIMAN (Jan 2018 – Dec 2020):** Progressed to bar operations lead documenting inventory/cash procedures; previously supported high-volume retail logistics and inventory handling.
- **Education & Coursework:** Computer Systems Engineering coursework, paused (Universidad Fidélitas — no completed degree); Animation & Visual Design coursework, incomplete (Universidad LCI Veritas); CCNAv7: Introduction to Networks coursework (Cisco Networking Academy).
- **Languages:** Spanish (Native) · English (C1 Reading, Writing, and Listening; Basic/Developing Spoken — proficient in technical documentation and written/async collaboration).

</details>
