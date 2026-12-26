English | [Українська](./README.ua.md)

# Gennadiy Konev — Backend, Odoo Logistics & Local AI Engineer

Former Senior Application Developer at Oracle (building backend systems since 1998). I design Go services, PostgreSQL/Odoo integrations, and offline LLM tools that run on regular hardware without cloud API bills.

Open for direct contracts, custom Odoo modules and microservices (Go / Python / C++), and acquisition/licensing inquiries · Remote worldwide

---

## What I Build

* **Odoo Custom Modules & External Microservices (Go / Python / C++):** Multi-vehicle routing, bin packing by weight and volume, OSRM road geometry, and printable A4 LIFO load sheets. Heavy math stays outside the ERP core so Odoo stays responsive.
* **Offline Local AI & NL-to-SQL:** Pure Go CLI tools and pipelines powered by `llama.cpp` and small Gemma/Qwen models. Runs on modest or legacy GPUs (e.g., 4 GB VRAM) or CPU-only machines.
* **High-Performance Backend & Embedded Systems:** Java 21 / Helidon, Go (`CGO_ENABLED=0`), C++, PostgreSQL, and Docker—from sub-second catalog search APIs to low-memory ARM IoT boards.

---

## Commercial Product: LockBox Analytics (For Sale / Licensing)

**LockBox Analytics** (v2.5.1) is a ready-to-deploy offline B2B software suite written in Pure Go (`CGO_ENABLED=0`) with `llama.cpp`:

* **`doc-scanner`:** Local Vision-OCR module (`Qwen3-VL-2B`) for extracting structured data from documents without sending files to external clouds.
* **`logisticsd`:** Multi-vehicle routing engine with OSRM geometry, LIFO loading rules, and vehicle capacity checks.
* **`dbanalyticsd`:** Offline NL-to-SQL analytics service for querying business databases in plain language.

The codebase is frozen and verified on live Windows, macOS, and Linux desktop setups, with prebuilt binaries published in the release for all three platforms. It ships with offline RSA-PSS cryptographic licensing (`license.bin`) for subscription-based or white-label commercial deployments. Available for full codebase acquisition or licensing — the public CLI demos in the table below are open extracts from this architecture.

---

## Working Engineering Systems (Public Demos)

| Project | Domain | Stack | What It Does |
| :--- | :--- | :--- | :--- |
| [`lockbox-odoo-logistics-demo`](https://github.com/genhorse/lockbox-odoo-logistics-demo) | Odoo / Logistics | Go · PostgreSQL · OSRM · Docker · Leaflet | Multi-vehicle first-fit routing for Odoo `stock_picking`, interactive map with directional arrows, and printable A4 LIFO load sheet. |
| [`lockbox-nl2sql-odoo-demo`](https://github.com/genhorse/lockbox-nl2sql-odoo-demo) | Odoo / Local AI | Pure Go (`CGO_ENABLED=0`) · PostgreSQL · `llama.cpp` · Gemma 4 · Docker | Read-only NL-to-SQL microservice for Odoo invoices (`account_move`) using a Zero-View CTE and zero Odoo core changes. |
| [`lockbox-nl2sql-cli-demo`](https://github.com/genhorse/lockbox-nl2sql-cli-demo) | Local AI / SQL | Pure Go (`CGO_ENABLED=0`) · `llama.cpp` · Gemma 4 · SQLite / PostgreSQL | Offline NL-to-SQL CLI with JSON schema hints for SQLite, PostgreSQL, MySQL, and Oracle. |
| [`lockbox-ocr-cli-demo`](https://github.com/genhorse/lockbox-ocr-cli-demo) | Vision OCR | Pure Go · `llama.cpp` · Qwen3-VL-2B | Offline Vision-OCR proof of concept—part of the LockBox Analytics architecture. |
| [`api-partscatalog-demo`](https://github.com/genhorse/api-partscatalog-demo) | Backend API | Java 21 · Helidon 4 · PostgreSQL 17 | Parts Catalog API with sub-second Triad search on 100k+ records and i18n support. |
| [`triad-search-service`](https://github.com/genhorse/triad-search-service) | Search Engine | Triad indexing · Thin Backend | Fast search service using Triad-based indexing and minimal backend overhead. |
| [`ai-garage-inspector`](https://github.com/genhorse/ai-garage-inspector) | DevOps / AI | Python · Jenkins · SonarQube · DeepSeek-Coder | Self-healing CI/CD pipeline demo using local LLM code remediation. |
| [`cpp-iot-garage-admin`](https://github.com/genhorse/cpp-iot-garage-admin) | Embedded / IoT | C++ · ARM (NanoPi NEO) · Mobile UI | Lightweight IoT asset management system for low-memory Linux SBCs. |

---

## Core Stack

`Go` · `Python` · `C++` · `PostgreSQL` · `Odoo Integration` · `Docker` · `llama.cpp` · `Gemma / Qwen` · `Java 21 / Helidon` · `Linux`

---

## Let's Work Together

Need a custom routing/logistics service for Odoo, a local LLM/OCR pipeline, or want to discuss licensing or acquiring **LockBox Analytics**?

* **Email:** [gennadiy.konev@gmail.com](mailto:gennadiy.konev@gmail.com)
* **LinkedIn:** [linkedin.com/in/gennadiy-konev](https://www.linkedin.com/in/gennadiy-konev/)
* **Articles (Medium):** [medium.com/@gennadiy.konev](https://medium.com/@gennadiy.konev)

Send a short description of your task and constraints — I reply with a practical technical take and a realistic estimate.
