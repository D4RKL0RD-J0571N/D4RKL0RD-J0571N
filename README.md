# Jostin López

**Software & Operations Automation Engineer**  
San José, Costa Rica (GMT-6) · Remote / Hybrid

[Portfolio](https://jostinlopez-github-io.vercel.app) · [LinkedIn](https://www.linkedin.com/in/jostin-lopez-b761261bb) · [Email](mailto:jostinlopezsobalbarro@gmail.com)

---

## Overview

Software developer combining full-stack and desktop engineering (`TypeScript`, `React`, `C#/.NET 9`, `Python/FastAPI`) with current paid experience in enterprise inventory operations (`Inventory Analyst` at Tiendas Ekono, working daily in SAP S/4HANA and Embedded EWM).

I build deterministic business tools, clean-room binary and workbook processors, and guardrail-enforced AI applications backed by automated test suites and explicit domain separation. All supply-chain and ERP projects on this profile are independent open-source software built with synthetic demonstration datasets, not employer-deployed systems.

---

## Selected Open-Source Projects

| Project | Summary & Architecture | Verification / Status |
|---|---|---|
| **[ClearDock](https://github.com/D4RKL0RD-J0571N/cleardock-3way-reconciliation)** | Offline 3-way inventory reconciliation suite (`PO 43`, customs invoice `41`, dock QC) across `.NET 9` WPF desktop, React 19/TypeScript web, and Python CLI editions. Enforces Cardinal Discrepancy accounting, Largest-Remainder BOM splitting, blind-receiving NCR locks, and SHA-256 verified macro-safe `.xlsm` export. | Release `v1.0.0` · `203` xUnit + `55` pytest + Web tests · GitHub Actions CI |
| **[OpsFlow 360](https://github.com/D4RKL0RD-J0571N/opsflow-360)** | Offline-first 6-stage import container control tower (Customs/DUA, SAP EWM `VL31N`/`HU`, Blind Putaway, Quality Control, `Mov 101`, `Mov 641`) in React 19 and TypeScript with split-shipment matching, data hygiene diagnostics, 3-tab ExcelJS reports, and optional Google Sheets sync. | Release `v1.0.0` · PWA + single-file HTML bundle · GitHub Actions CI |
| **[RADAR Audit & Ledger](https://github.com/D4RKL0RD-J0571N/radar-audit-ledger)** | Framework-independent TypeScript financial audit engine parsing multi-year RADAR workbooks (Formats A, B, C), recovering 1900 Excel date serial corruption in CBM columns, tracing cross-container PO chains, and reconciling OC, invoiced, physical, and Credit Note (`NC`) units. | Release `v1.0.0` · `22` unit tests · GitHub Actions CI |
| **[Mod Localization Workbench](https://github.com/D4RKL0RD-J0571N/mod-localization-workbench)** | Local-first `.NET 9` + React 18 / Dockview / CodeMirror 6 desktop IDE featuring clean-room Bethesda binary/audio codecs (`ESP`/`ESM`/`ESL` TLV, `.BSA`/LZ4, `.PEX` 3-tier safety allowlist, Media Foundation `.FUZ`/`.XWM`), SQLite WAL + FTS5 + `HITL_GUARD` triggers, and a 14-tool `stdio` MCP server. | Release `v0.4.0` · `40` xUnit tests · Portable Windows x64 |
| **[Lumina](https://github.com/D4RKL0RD-J0571N/Lumina-Automated-Context-Aware-Engagement---Compliance-Engine)** | Multi-domain LLM orchestration platform enforcing L1/L2/L3 prompt isolation to prevent context bleed-through, paired with deterministic policy guardrails, regex PII redaction, SSE streaming validation, Supabase Edge Functions (`Deno`), FastAPI, and Prometheus metrics. | [Live Demo](https://lumina-engine-two.vercel.app) · `6` pytest + `3` frontend suites |
| **[Fulcrum](https://github.com/D4RKL0RD-J0571N/Fulcrum)** | Discrete-event distribution center optimization monorepo pairing a Next.js 14 control tower and TypeScript simulation engine (`@fulcrum/sim-engine`) with a `.NET 9` worker (`Fulcrum.SimWorker`) and Supabase PostgreSQL RLS persistence. | Golden-file parity tests (`xUnit` + `Vitest` + `Playwright`) |
| **[La Mente del Guerrero](https://github.com/D4RKL0RD-J0571N/la-mente-del-guerrero)** | Modular digital academy, 21-day interactive diary, PNL Basic/PRO LMS, Zoom mentorship booking engine, Student CRM, and ONVO commerce platform with 4-tier RBAC, IDOR guards, and HMAC-SHA256 webhooks (`React 19`, `Express`, `Supabase RLS`). | Release `v1.0.0` · `52` passing tests · GitHub Actions CI |
| **[Enterprise AI CRM](https://github.com/D4RKL0RD-J0571N/Enterprise-AI-CRM-Human-in-the-Loop-Orchestrator)** | FastAPI webhook and WebSocket WhatsApp CRM with pre-inference Security Sentinel classification, confidence gating, real-time operator Approve/Edit/Reject queue, SQLAlchemy `SecurityAudit` persistence, Docker, and Prometheus telemetry. | Dockerized stack · `pytest` & `Playwright` specs |
| **[The Vault](https://github.com/D4RKL0RD-J0571N/the-vault)** | Offline code archaeology tool combining deterministic Tree-sitter AST symbol extraction, content-hash incremental indexing, SQLite + Qdrant vector storage, local Ollama (`Qwen2.5-Coder`) documentation, FastAPI, and Tauri v2. | Phase 1 Backend · `98%` `pytest` coverage |
| **[NebulaView](https://github.com/D4RKL0RD-J0571N/nebula-view)** | Bilingual (`EN` / `ES-419`) media discovery web application built on Next.js 14, TypeScript, TMDB metadata, TanStack Query caching, Upstash Redis, and Supabase persistence. | [Live Demo](https://nebula-view.vercel.app) |

---

## Technical Stack

| Area | Technologies |
|---|---|
| **Languages** | TypeScript, C#, Python, JavaScript, SQL, HTML5, CSS3 |
| **Frontend & Desktop** | React 19, Next.js 14, Vite, Tailwind CSS 4, WPF / MVVM (`.NET 9`), Dockview, CodeMirror 6, Tauri v2, PWA |
| **Backend & Storage** | `.NET 9` (Clean Architecture), FastAPI, Express, Node.js, SQLite (`WAL` / `FTS5`), PostgreSQL, Supabase RLS, SQLAlchemy, Docker |
| **Data & ERP Workflows** | `DocumentFormat.OpenXml`, SheetJS, ExcelJS, JSZip, SHA-256 integrity checks, SAP S/4HANA & EWM operational workflows (`SAP GUI 7.00`, `ME80FN`, `SE16N`, `MB51`, movements `101` / `641`) |
| **Applied AI & Tooling** | Ollama, LM Studio, MCP (`stdio`), deterministic compliance guardrails, regex PII redaction, HITL queues, Qdrant, Tree-sitter |
| **Testing & Delivery** | xUnit, pytest, Vitest, Node.js native test runner, Playwright, GitHub Actions CI |

---

## Experience & Background

- **Inventory Analyst — Tiendas Ekono** (San José, CR · Sep 2026 – Present; promoted Oct 2026): Import container controls, `PO 43` / invoice `41` / DUA tracking, Handling Unit verification, SAP S/4HANA & EWM (`ME80FN`, `SE16N`, `MB51`, `101`/`641`), operational reconciliation, and NCR documentation.
- **Customer Support & Technical Advisor — ExtremeTech** (Heredia, CR · Nov 2023 – Jun 2025): Root-cause diagnostics for Windows hardware, software, networking, and VoIP (`MicroSIP`); authored troubleshooting guides and mentored incoming technicians.
- **AI / Computer Vision Data Annotation Contractor** (Remote · 2023): Pixel segmentation, object classification, bounding boxes, and multi-frame tracking audits for autonomous and robotic perception datasets.
- **Education & Training:** Computer Systems Engineering coursework, paused (Universidad Fidélitas); Animation & Visual Design coursework, incomplete (Universidad LCI Veritas); CCNAv7: Introduction to Networks coursework (Cisco Networking Academy).
- **Languages:** Spanish (Native) · English (C1 Reading, Writing, Listening; Basic/Developing Spoken).
