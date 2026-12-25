# Gennadiy Konev — Backend, Odoo Logistics & Local AI Engineer

Former Senior Application Developer at Oracle (backend development since 1998). I build Go services, PostgreSQL and Odoo integrations, and offline LLM tools that run on regular hardware without cloud API costs.

Open for direct contracts, custom Odoo/logistics microservices, and local AI PoCs · Remote worldwide

---

## What I Build

* **Odoo & Logistics Microservices (Go + PostgreSQL):** External routing, multi-vehicle bin packing by weight and volume, OSRM road geometry, and printable A4 LIFO load sheets. Works alongside Odoo without bloating the ERP core.
* **Offline Local AI & NL-to-SQL:** Pure Go CLI tools and pipelines powered by `llama.cpp` and small Gemma/Qwen models. Runs on modest or legacy GPUs (e.g., 4 GB VRAM) or CPU-only servers.
* **Backend & Embedded Systems:** Java 21 / Helidon, Go (`CGO_ENABLED=0`), C++, PostgreSQL, and Docker—from fast catalog search APIs to low-memory ARM IoT boards.

---

## Featured Demo: `lb_logistics` (Odoo + Go)

* **Problem:** Standard Odoo has Fleet and Inventory (`stock_picking`), but no built-in multi-vehicle routing, road-distance calculation, or LIFO cargo layout.
* **Approach:** A standalone Go service that reads live coordinates from Odoo PostgreSQL, loads vehicle limits from an external `fleet_specs.json`, runs first-fit bin packing, and fetches road geometry from OSRM.
* **Output:** Interactive Leaflet map with directional arrows and a printable A4 LIFO Load Sheet for warehouse staff.
* **Deployment:** Runs via Docker Compose next to Odoo in 5 minutes. No core Odoo modules modified.

---

## Working Engineering Systems (Public Demos)

| Project | Domain | Stack | What It Does |
| :--- | :--- | :--- | :--- |
| [`lockbox-nl2sql-cli-demo`](https://github.com/genhorse/lockbox-nl2sql-cli-demo) | Local AI / SQL | Pure Go (`CGO_ENABLED=0`) · `llama.cpp` · Gemma 4 · SQLite / PostgreSQL | Offline NL-to-SQL CLI with JSON schema hints for SQLite, PostgreSQL, MySQL, and Oracle. |
| [`lockbox-ocr-cli-demo`](https://github.com/genhorse/lockbox-ocr-cli-demo) | Vision OCR | Pure Go · `llama.cpp` · Qwen3-VL-2B | Offline Vision-OCR proof of concept—part of the LockBox Analytics architecture. |
| [`api-partscatalog-demo`](https://github.com/genhorse/api-partscatalog-demo) | Backend API | Java 21 · Helidon 4 · PostgreSQL 17 | Parts Catalog API with sub-second Triad search on 100k+ records and i18n support. |
| [`triad-search-service`](https://github.com/genhorse/triad-search-service) | Search Engine | Triad indexing · Thin Backend | Fast search service using Triad-based indexing and minimal backend overhead. |
| [`ai-garage-inspector`](https://github.com/genhorse/ai-garage-inspector) | DevOps / AI | Python · Jenkins · SonarQube · DeepSeek-Coder | Self-healing CI/CD pipeline demo using local LLM code remediation. |
| [`cpp-iot-garage-admin`](https://github.com/genhorse/cpp-iot-garage-admin) | Embedded / IoT | C++ · ARM (NanoPi NEO) · Mobile UI | Lightweight IoT asset management system for low-memory Linux SBCs. |

---

## Core Stack

`Go` · `PostgreSQL` · `Odoo Integration` · `Docker` · `llama.cpp` · `Gemma / Qwen` · `Java 21 / Helidon` · `C++` · `Python` · `Linux`

---

## Let's Work Together

Need a custom routing/logistics service for Odoo, a local LLM/NL-to-SQL setup, or a practical backend prototype?
Send a short description of your task and constraints (via LinkedIn or your preferred email) — I'll reply with a clear technical take and realistic estimate.
