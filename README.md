# Gennadiy Konev — Backend, Odoo Logistics & Local AI Engineer

Former Senior Application Developer at Oracle (building backend systems since 1998). I design practical Go services, PostgreSQL/Odoo integrations, and offline LLM tools that run on modest hardware without cloud API bills[cite: 8].

Available for direct contracts, custom Odoo/logistics microservices, and local AI PoCs · Remote worldwide

---

## What I Build

* **Odoo & Logistics Microservices (Go + PostgreSQL):** External routing, multi-vehicle bin packing, OSRM road geometry, and printable A4 LIFO load sheets that plug into Odoo without bloating the ERP core.
* **Offline Local AI & NL-to-SQL:** Pure Go CLI tools and pipelines powered by `llama.cpp` and small Gemma/Qwen models running on consumer or legacy GPUs (e.g., 4 GB VRAM) or CPU-only setups[cite: 8].
* **High-Performance Backend & Embedded Systems:** Java 21 / Helidon, Go (`CGO_ENABLED=0`), C++, PostgreSQL, and Docker—from sub-second search APIs to ARM-based IoT devices[cite: 8].

---

## Featured Demo: `lb_logistics` (Odoo + Go)

* **Problem:** Standard Odoo has Fleet and Inventory (`stock_picking`), but no built-in multi-vehicle routing, road-distance optimization, or LIFO cargo layout.
* **Approach:** A standalone Go service reading live coordinates from Odoo PostgreSQL, reading vehicle limits from an external `fleet_specs.json`, running first-fit bin packing by weight and volume, and fetching road geometry from OSRM.
* **Output:** Interactive Leaflet map with directional arrows and a one-click printable A4 LIFO Load Sheet for warehouse staff.
* **Deployment:** Runs via Docker Compose alongside Odoo in 5 minutes (no core Odoo modules modified).

---

## Working Engineering Systems (Public Demos)

| Project | Domain | Stack | What It Does |
| :--- | :--- | :--- | :--- |
| [`lockbox-nl2sql-cli-demo`](https://github.com/genhorse/lockbox-nl2sql-cli-demo) | Local AI / SQL | Pure Go (`CGO_ENABLED=0`) · `llama.cpp` · Gemma 4 · SQLite / PostgreSQL | Offline NL-to-SQL CLI with JSON schema hints supporting SQLite, PostgreSQL, MySQL, and Oracle. |
| [`lockbox-ocr-cli-demo`](https://github.com/genhorse/lockbox-ocr-cli-demo) | Vision OCR | Pure Go · `llama.cpp` · Qwen3-VL-2B | Offline Vision-OCR proof of concept—part of the LockBox Analytics architecture. |
| [`api-partscatalog-demo`](https://github.com/genhorse/api-partscatalog-demo) | Backend API | Java 21 · Helidon 4 · PostgreSQL 17 | High-performance Parts Catalog API with sub-second Triad search on 100k+ records and full i18n. |
| [`triad-search-service`](https://github.com/genhorse/triad-search-service) | Search Engine | Triad indexing · Thin Backend | Fast search engine built on Triad-based indexing and minimal backend overhead. |
| [`ai-garage-inspector`](https://github.com/genhorse/ai-garage-inspector) | DevOps / AI | Python · Jenkins · SonarQube · DeepSeek-Coder | AI-driven self-healing CI/CD pipeline using local LLM remediation. |
| [`cpp-iot-garage-admin`](https://github.com/genhorse/cpp-iot-garage-admin) | Embedded / IoT | C++ · ARM (NanoPi NEO) · Mobile UI | Resource-optimized IoT asset management system for low-memory Linux SBCs. |

---

