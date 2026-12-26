[English](./README.md) | Українська

# Геннадій Конєв — Backend, Odoo Logistics & Local AI Engineer

Колишній Senior Application Developer в Oracle (розробка бекенд-систем з 1998 року). Проєктую Go-сервіси, інтеграції з PostgreSQL та Odoo, а також офлайн LLM-інструменти, що працюють на звичайному залізі без витрат на хмарні API.

Відкритий до прямих контрактів, замовної розробки модулів і мікросервісів під Odoo (Go / Python / C++), а також питань придбання чи ліцензування продуктів · Remote worldwide

---

## Що я розробляю

* **Кастомні модулі та зовнішні мікросервіси для Odoo (Go / Python / C++):** Багатомашинна маршрутизація, пакування замовлень за вагою та об'ємом, дорожня геометрія OSRM і друковані маршрутні листи завантаження LIFO (A4). Важка логіка винесена за межі ядра ERP, щоб не навантажувати Odoo.
* **Офлайн локальний ШІ та NL-to-SQL:** CLI-інструменти та пайплайни на чистому Go з `llama.cpp` і компактними моделями Gemma/Qwen. Працюють на скромних або старих GPU (від 4 GB VRAM) чи CPU-серверах.
* **Високопродуктивний бекенд та Embedded-системи:** Java 21 / Helidon, Go (`CGO_ENABLED=0`), C++, PostgreSQL і Docker — від швидкого пошуку по каталогах до легких систем для ARM IoT-плат.

---

## Комерційний продукт: LockBox Analytics (продаж / ліцензування)

**LockBox Analytics** (v2.5.1) — готова офлайн B2B-платформа на чистому Go (`CGO_ENABLED=0`) з `llama.cpp`:

* **`doc-scanner`:** Локальний Vision-OCR модуль (`Qwen3-VL-2B`) для витягування структурованих даних із документів без передачі файлів у хмару.
* **`logisticsd`:** Рушій багатомашинної маршрутизації з OSRM-геометрією, правилами LIFO та перевіркою місткості автопарку.
* **`dbanalyticsd`:** Офлайн NL-to-SQL сервіс для аналітичних запитів до баз даних природною мовою.

Кодова база заморожена та перевірена на реальних системах Windows, macOS і Linux, а в релізі опубліковані готові бінарники під усі три платформи. Реалізовано офлайн криптографічне ліцензування RSA-PSS (`license.bin`) для комерційної моделі за підпискою або white-label. Доступно для повного придбання вихідного коду чи ліцензування — відкриті CLI-демо в таблиці нижче є публічними прикладами з цієї архітектури.

---

## Робочі інженерні системи (публічні демо)

| Проєкт | Напрям | Стек | Що робить |
| :--- | :--- | :--- | :--- |
| [`lockbox-odoo-logistics-demo`](https://github.com/genhorse/lockbox-odoo-logistics-demo) | Odoo / Логістика | Go · PostgreSQL · OSRM · Docker · Leaflet | Розподіл замовлень Odoo `stock_picking` по машинах, інтерактивна карта зі стрілками напрямку та друкований A4 LIFO-лист завантаження. |
| [`lockbox-nl2sql-odoo-demo`](https://github.com/genhorse/lockbox-nl2sql-odoo-demo) | Odoo / Local AI | Pure Go (`CGO_ENABLED=0`) · PostgreSQL · `llama.cpp` · Gemma 4 · Docker | Read-only NL-to-SQL мікросервіс для інвойсів Odoo (`account_move`) на базі Zero-View CTE без жодних змін у ядрі Odoo. |
| [`lockbox-nl2sql-cli-demo`](https://github.com/genhorse/lockbox-nl2sql-cli-demo) | Local AI / SQL | Pure Go (`CGO_ENABLED=0`) · `llama.cpp` · Gemma 4 · SQLite / PostgreSQL | Офлайн NL-to-SQL CLI з JSON-підказками схеми для SQLite, PostgreSQL, MySQL та Oracle. |
| [`lockbox-ocr-cli-demo`](https://github.com/genhorse/lockbox-ocr-cli-demo) | Vision OCR | Pure Go · `llama.cpp` · Qwen3-VL-2B | Офлайн Vision-OCR proof of concept — частина архітектури LockBox Analytics. |
| [`api-partscatalog-demo`](https://github.com/genhorse/api-partscatalog-demo) | Backend API | Java 21 · Helidon 4 · PostgreSQL 17 | API каталогу запчастин із субсекундним тріадним пошуком на 100k+ записів і підтримкою i18n. |
| [`triad-search-service`](https://github.com/genhorse/triad-search-service) | Пошуковий рушій | Triad indexing · Thin Backend | Швидкий пошуковий сервіс на базі тріадної індексації з мінімальним навантаженням на бекенд. |
| [`ai-garage-inspector`](https://github.com/genhorse/ai-garage-inspector) | DevOps / AI | Python · Jenkins · SonarQube · DeepSeek-Coder | Демо CI/CD-пайплайна з автоматичним виправленням коду через локальну LLM. |
| [`cpp-iot-garage-admin`](https://github.com/genhorse/cpp-iot-garage-admin) | Embedded / IoT | C++ · ARM (NanoPi NEO) · Mobile UI | Легка система обліку активів для одноплатних Linux-комп'ютерів із малою пам'яттю. |

---

## Основний стек

`Go` · `Python` · `C++` · `PostgreSQL` · `Odoo Integration` · `Docker` · `llama.cpp` · `Gemma / Qwen` · `Java 21 / Helidon` · `Linux`

---

## Зв'язок та співпраця

Потрібен кастомний сервіс маршрутизації/логістики для Odoo, локальний LLM/OCR пайплайн або обговорення ліцензування чи купівлі **LockBox Analytics**?

* **Email:** [gennadiy.konev@gmail.com](mailto:gennadiy.konev@gmail.com)
* **LinkedIn:** [linkedin.com/in/gennadiy-konev](https://www.linkedin.com/in/gennadiy-konev/)
* **Статті (Medium):** [medium.com/@gennadiy.konev](https://medium.com/@gennadiy.konev)

Надішліть короткий опис задачі та обмежень — відповім практичною технічною оцінкою й реалістичними термінами.
