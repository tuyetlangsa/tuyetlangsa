<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="Duong Hoang Long — Backend Software Engineer" src="./assets/banner-dark.svg" width="100%">
</picture>

<br />

I am a software engineer focused on building reliable backend systems in **C# / ASP.NET Core** and **PostgreSQL**—applying Clean Architecture, CQRS, and Transactional Outbox workflows alongside full-stack **TypeScript / Next.js** applications.

**Contact & Live Demos:** [longong344@gmail.com](mailto:longong344@gmail.com) · [Rehi Live](https://rehi-deploy.vercel.app) · [NextERP Live](https://next-erp-dusky.vercel.app)

---

### Featured Projects

#### Rehi — AI-Powered Read-It-Later & Knowledge Management Platform
[Live App](https://rehi-deploy.vercel.app) · [`Rehi-backend`](https://github.com/tuyetlangsa/Rehi-backend) · [`rehi-deploy`](https://github.com/tuyetlangsa/rehi-deploy) · [`Rehi-browser-extension`](https://github.com/tuyetlangsa/Rehi-browser-extension)

- **Backend Architecture (.NET 8):** Clean Architecture + CQRS (`MediatR`, `FluentValidation`) REST API built with ASP.NET Core Minimal APIs, EF Core 9, PostgreSQL, and a `Quartz.NET` Transactional Outbox for idempotent async processing.
- **AI RAG & Spaced Repetition:** RAG Q&A pipeline over saved articles with Azure OpenAI and Azure AI Search, combined with PostgreSQL Full-Text Search (`tsvector`) and highlight-driven spaced-repetition flashcards.
- **Offline-First Web & Extension:** Next.js 15 / React 19 offline-first PWA (`Serwist`, `Dexie` IndexedDB) paired with a Plasmo Chrome Manifest V3 extension for saving articles and capturing inline highlights.

#### RPOM — Restaurant POS & Operations Management Platform
[Admin Console Live](https://next-erp-dusky.vercel.app) · [`NextERP`](https://github.com/tuyetlangsa/NextERP) · [`printservice`](https://github.com/tuyetlangsa/printservice) · [`rpom-documentation`](https://github.com/tuyetlangsa/rpom-documentation)

- **End-to-End 4-Component Platform:** Spans a `.NET 10` Clean Architecture / CQRS backend (PostgreSQL 17, `pgvector`, `Quartz.NET` Outbox, AI Operations Assistant), a 3-subsystem Web Operations POS SPA (Cashier, Order, Kitchen KDS), a Back-Office ERP console, and a dedicated print service.
- **Back-Office Admin Console (`NextERP`):** Multi-window desktop UI built with Next.js 16, React 19, TypeScript, Tailwind CSS 4, and Syncfusion EJ2 for master data, pricing configuration, RBAC, inventory, and reporting.
- **Print Service & Architecture Docs:** Standalone C# Windows Service (`Rpom.PrintService`) polling station print jobs and rendering DevExpress `.repx` layouts, backed by conceptual/logical ERDs (DBML), business flows, and specs in `rpom-documentation`.

#### Claim Request System — Internal Approval & Overtime Management
[`ClaimRequest-backend`](https://github.com/tuyetlangsa/ClaimRequest-backend)

- **Backend & Domain Workflows:** ASP.NET Core Clean Architecture API (`Domain`, `Application`, `Infrastructure`, `APIs`) with Entity Framework Core (Code First) powering multi-step claim and overtime approvals.
- **Scheduled Jobs & Containerization:** Automated `Quartz.NET` attendance anomaly checks and templated email alerts, containerized with Docker Compose and Caddy.

---

### Core Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & Architecture** | `C#` `.NET 8 / .NET 10` `ASP.NET Core` `Minimal APIs` `EF Core` `Clean Architecture` `CQRS (MediatR)` `FluentValidation` `Quartz.NET` `Transactional Outbox` |
| **Databases & Search** | `PostgreSQL` `SQL Server` `Full-Text Search (tsvector)` `pgvector` `IndexedDB (Dexie)` |
| **Frontend & Platforms** | `TypeScript` `Next.js` `React` `Tailwind CSS` `PWA (Serwist)` `Chrome Extensions (MV3 / Plasmo)` |
| **AI, DevOps & Testing** | `Azure OpenAI` `Azure AI Search` `Claude SDK` `Docker` `GitHub Actions` `xUnit` `Testcontainers` `Serilog & Seq` `Caddy` |

---

### Engineering Focus

- Enforcing clear **Clean Architecture** and **CQRS** boundaries so business rules remain testable and decoupled from transport and persistence.
- Designing reliable asynchronous workflows using the **Transactional Outbox** pattern, scheduled workers, and idempotent event handlers.
- Applying schema-first domain modeling and automated integration testing (`xUnit`, `Testcontainers`) to catch contract regressions early.
- Delivering complete vertical slices across backend APIs, offline-first web clients, browser extensions, and Windows background services.

---

<p align="center">
  <sub>Ho Chi Minh City, Vietnam · <a href="mailto:longong344@gmail.com">longong344@gmail.com</a></sub>
</p>
