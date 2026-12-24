# EcoLense: System Architecture Overview

> **Attribution & Intellectual Property**  
> **EcoLense** was conceived, designed, and engineered as a sole initiative by **Kwesi Atopi Odum**. All platform concepts, systems architecture, visual design, and intellectual property belong exclusively to the founder.

---

## 1. Purpose & Scope

This document provides a **high-level architectural overview** of EcoLense—an environmental intelligence and geospatial monitoring platform focused on ecological tracking, community awareness, and decision support.

Proprietary analysis pipelines, model prompts, credential handling details, scoring heuristics, and exact endpoint contracts are intentionally omitted to protect platform security and intellectual property.

---

## 2. High-Level Architecture

EcoLense uses a decoupled **client–server architecture** with support for both persistent Node.js hosting and serverless deployment:

```text
+-------------------------------------------------------------------+
|                         Client Experience                         |
|  Boot Sequence -> Access Gate -> 3D Globe -> Monitoring Cockpit   |
|  Interactive Maps | Telemetry Charts | Field Portal | Exports     |
+-------------------------------+-----------------------------------+
                                |
                         HTTPS (Same-Origin /
                          Allowlisted CORS)
                                |
+-------------------------------v-----------------------------------+
|                      Application Server Layer                     |
|  Access Control & Gated Pages | API Proxy | Streaming Updates     |
|  Request Validation | Rate Limiting | Static & SPA Delivery       |
+---------------+---------------+---------------+-------------------+
                |               |               |
      +---------v---+   +-------v------+   +----v----------+
      | Geospatial  |   | External Env |   | Automated     |
      | & Satellite |   | & Air Quality|   | Synthesis &   |
      | Processing  |   | Data Feeds   |   | Briefing      |
      +---------+---+   +--------------+   +---------------+
                |
      +---------v---+
      | Scheduled   |
      | Ingestion & |
      | Cache Layer |
      +-------------+
```

---

## 3. Core Architectural Layers

### 3.1 Presentation Layer (Web Client)
A responsive single-page application structured around modular views:
- **Boot & Access Flow**: Initial loading sequence transitioning through a standalone founder attribution and credential gate before unlocking the interactive platform.
- **Spatial Entry & Visualization**: An interactive 3D globe experience providing high-level situational framing prior to entering the operational workspace.
- **Environmental Monitoring Cockpit**: A multi-panel dashboard combining interactive 2D mapping layers, topographic overlays, trend charts, regional boundary references, and street-level visual context.
- **Field Reporting Portal**: Dedicated interface supporting structured ground-level observations and media submissions.
- **Report Generation**: Client-side export pipeline capable of compiling briefs and visual snapshots into downloadable document formats.
- **Progressive Web App (PWA) Layer**: Service worker and manifest support for resilient asset caching and installability, explicitly bypassing protected routes and authenticated content.

### 3.2 Application Server & Proxy Layer
A unified backend server coordinates security, external integrations, and data orchestration:
- **Access & Route Protection**: Enforces server-side authentication and short-lived session validation ahead of both API operations and protected informational/legal pages. Static files that require authorization are stored outside the public web root and delivered exclusively through gated handlers.
- **Server-Side Integration Proxy**: Keeps all third-party credentials, service accounts, and private configuration strictly on the server—never bundled into client code.
- **Live & Historical Data Endpoints**: Aggregates, normalizes, and streams environmental telemetry (water, air quality, vegetation/canopy, and thermal/surface indicators) to the client.
- **Automated Briefing Engine**: Orchestrates server-side contextual synthesis to turn structured telemetry into readable summaries and crisis assessments.

### 3.3 Telemetry, Ingestion & Geospatial Pipeline
- **Scheduled Refresh Layer**: Background cron-driven workflows periodically ingest and cache upstream environmental and satellite observations to balance freshness with API reliability and quota efficiency.
- **Reference Geospatial Datasets**: Curated administrative and hydrological boundary datasets support regional clipping, spatial context, and overlay alignment.
- **Auxiliary Python Pipeline**: An isolated Python workflow supports specialized satellite catalog querying and preprocessing tasks outside the core web server runtime.
- **Statistical Trend Utilities**: Client and server helpers provide non-parametric trend evaluation and spatial filtering without exposing underlying calibration formulas.

### 3.4 Storage & Asset Handling
- **Lightweight Persistence & Caching**: File-backed JSON caches and report stores support rapid prototype iteration and fast reads while keeping deployment dependencies minimal.
- **Media Uploads**: Dedicated server-managed upload storage handles field report attachments separately from core source assets.

---

## 4. Security & Privacy Posture

EcoLense follows defense-in-depth principles at the architectural boundary:
- **Secret Isolation**: All private keys, service credentials, and access passcodes remain strictly server-side via environment configuration.
- **Constant-Time Verification & Throttling**: Credential verification uses server-side cryptographic comparison with per-client attempt throttling.
- **Ephemeral Sessions**: Authenticated sessions are signed server-side with bounded expiry and delivered using hardened cookie semantics alongside in-memory client state (avoiding persistent browser storage for auth tokens).
- **Protected Document Isolation**: Gated informational pages reside outside publicly served directories and enforce path confinement before delivery.
- **Safe Origin Policies**: Cross-origin access is explicitly allowlisted, and state-changing requests are validated against expected origin boundaries.
- **Cache Discipline**: Authenticated responses and gated endpoints disable shared and offline caching.

---

## 5. Deployment Topology

EcoLense supports dual deployment profiles from a shared codebase:
- **Container / Persistent Node Runtime**: Builds frontend assets and bundles the backend into a single executable runtime suitable for local development or managed cloud container environments.
- **Serverless Function Routing**: Serverless entrypoint wrappers and rewrite rules map API and gated page paths through the backend handler while allowing public static assets to be served efficiently from edge distribution.

---

## 6. Design Goals & Trade-Offs

| Principle | Architectural Choice | Rationale |
| :--- | :--- | :--- |
| **IP & Secret Protection** | Server-side proxy + gated static directory | Prevents credential leakage and unauthorized access to protected assets |
| **Low-Friction Field Access** | Progressive Web App + lightweight caching | Improves resilience in variable-connectivity environments |
| **Modularity** | Separated client UI, backend API, and Python pipeline | Allows geospatial processing and presentation layers to evolve independently |
| **Deployment Flexibility** | Dual Node.js / serverless compatibility | Supports rapid prototyping and scalable cloud hosting without rewrites |

---

*For inquiries regarding licensing, collaboration, or technical governance, contact the founder via the official EcoLense channels.*
