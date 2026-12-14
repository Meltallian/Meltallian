## Jérémie Bidaux

**Backend & Research Software Engineer** based near Lausanne, Switzerland (Renens).  
I build Python and Java backend services, scientific data pipelines, and containerized Linux deployments.

Background: MSc in Biology (University of Lausanne) and software engineering at **42 Lausanne** (C/C++, Unix systems). Professionally: enterprise Java at **Groupe Mutuel**, then Python backend & Linux DevOps at the **University of Lausanne**.

[LinkedIn](https://linkedin.com/in/YOUR_HANDLE) · [Email](mailto:jeremie.bidaux@gmail.com)

---

### Featured: [σ-Bridge](https://github.com/unilenlac/s-bridge)

A production FastAPI service I architected and deployed for the University of Lausanne's ENLAC research project on ancient manuscripts (~200 commits).

- Fetches manuscript transcriptions from a **DTS** (Distributed Text Services) endpoint, parses TEI-XML, tokenizes and lemmatizes Ancient Greek with **CLTK / Stanza** / *Ollama*, aligns textual variants with **CollateX**, and imports results into **Stemmarest**.
- Replaced a 7-year local-file workflow (2018–2025) with a centralized, server-hosted REST API and single-click pipeline.
- Deployed on **Rocky Linux** using rootless **Podman**, **Quadlet**, and **systemd** for declarative restarts and crash recovery.

`Python` `FastAPI` `Pydantic` `SQLModel` `Alembic` `Stanza` `httpx` `pytest` `Podman / Quadlet` `systemd` `Rocky Linux`

---

### Currently building: [unplug](https://github.com/Meltallian/unplug)

An active side project built with a friend *(adjust: e.g., owning the Python/FastAPI backend, async pipeline, and deployment)*: paste a YouTube link and get a playable guitar chord sheet.

- **Chord recognition:** Transformer model (BTC) decoded onto song bars.
- **Rhythm & structure:** Tempo, time signature, and bar tracking, including mid-song meter changes (6/8 ↔ 4/4).
- **Word-level alignment:** Lyrics aligned via **Whisper** so chord changes sit directly over the right syllable.
- **Engraved output:** MEI → Verovio → SVG rendering, interactive chord editor, capo/transposition, and PDF export.

`Python` `FastAPI` `Celery` `Redis` `PostgreSQL` `PyTorch` `Whisper` `Docker Compose`

---

### Live utility: [vaud-rental-radar](https://github.com/Meltallian/vaud-rental-radar)

A zero-cost, deterministic Swiss rental apartment aggregator and Telegram/Email alert service running 24/7 on Ubuntu/systemd for the Lausanne/Renens market.

- **Modular multi-tier ingestion:** Fault-isolated async Tier 1 adapters (**Flatfox** JSON API, **immobilier.ch**, **Cogestim**, **Régie Braun**) paired with zero-cost IMAP/TLS Tier 2 alert-email parsing (**Homegate**, **ImmoScout24**, **Comparis**, including SendGrid click-tracked links).
- **Deterministic domain core:** Strict FR/EN rent (*charges comprises* vs net) and lease-type classification (*standard* / *reprise de bail* vs *colocation* / *sous-location* / *temporary*), geo-radius filtering, and cross-source **SQLite (WAL)** deduplication.
- **Interactive Telegram & SMTP workflow:** Instant photo alerts with 1-click French visit-request drafts, confirmed SMTP/TLS email apply with double-send guard, daily digests, and fail-closed chat authorization.
- **Hardened & offline-tested:** Parameterized SQLite, HTML/URL sanitization, header-injection checks, and 45 offline unit tests with `pytest` + `respx`.

`Python` `httpx` `Pydantic` `BeautifulSoup4` `SQLite (WAL)` `Telegram Bot API` `IMAP / SMTP TLS` `pytest` `respx` `systemd`

---

### Live utility: [job_radar](https://github.com/Meltallian/job_radar)

A daily Vaud/Geneva software engineering job aggregator, commute filter, and application-tailoring pipeline running on Ubuntu/systemd.

- **Multi-source Romandie ingestion:** Fault-isolated async Tier 1 adapters (**Jobup**, **Job-Room**, **SwissDevJobs**, **CERN**, **Proton**, **EPFL**, **myScience**) paired with IMAP/TLS Tier 2 alert-email ingestion (**LinkedIn**, **Indeed**, **Jobup**) and cross-source **SQLite (WAL)** deduplication.
- **Deterministic filtering, scoring & SBB commute check:** Scores roles across Research SWE, Python/DevOps, and Java Backend tracks (0–3 yrs target, senior/dealbreaker exclusions) and verifies public-transit commute times (≤ 60 min from Renens VD) via the **SBB Open Data API** (`transport.opendata.ch`) with SQLite caching.
- **Guardrailed Gemini tailoring & ORP export:** Generates editable `.docx` cover letters and lossless **Reactive Resume** `.json` patches for top matches against a private fact bank (no hallucinated skills, dates, or employers), emails a daily 08:00 digest with attachments, and exports monthly Swiss **ORP** proof CSVs.
- **Hardened & offline-tested:** Header-only API auth (`x-goog-api-key`), parameterized SQLite, HTML/URL/email sanitization, and 17 offline unit tests with `pytest` + `respx`.

`Python` `httpx` `Pydantic` `BeautifulSoup4` `SQLite (WAL)` `Gemini API` `python-docx` `SBB Open Data API` `IMAP / SMTP TLS` `pytest` `respx` `systemd`

---

### Live utility: [cover-letter-studio](https://github.com/Meltallian/cover-letter-studio)

A self-hosted **FastAPI** web studio and API deployed on Ubuntu/systemd behind **Cloudflare Tunnel + Cloudflare Access** that turns a job posting URL or pasted description into grounded FR/EN cover letters in identical `.docx` & `.pdf` formats.

- **SSRF-safe ingestion & company research:** Validates `http`/`https` schemes and DNS/IPs on every redirect hop, parses `JobPosting` JSON-LD, and enriches drafts with employer context from Wikipedia, Wikidata/official websites, and web snippets.
- **Locked-down LLM & anti-hallucination guardrails:** Invokes headless Claude CLI (`--tools "" --restricted --json-schema`) inside an isolated temp directory against a private YAML knowledge bank, enforcing Swiss *"You, Me, Us"* structure, selective tool precision, and forbidden-claim checks.
- **Identical DOCX + PDF & CV matching:** Generates A4 Swiss business letters with `python-docx`, converts to PDF via isolated headless **LibreOffice**, and recommends the closest static CV variant.
- **Fail-closed auth & offline tests:** Verifies Cloudflare Access RS256 JWTs (`PyJWT`) and timing-safe Bearer tokens, backed by 15 offline unit/API tests (`pytest` + `respx`).

`Python` `FastAPI` `Pydantic` `httpx` `python-docx` `LibreOffice` `PyJWT` `Cloudflare Access` `pytest` `systemd`

---

### Other work

- **Order-management web app (Freelance, private):** Production **Django / Python** platform for a small business. Migrated 1,500+ legacy Excel records to a normalized **SQLite** database and automated courier-ready PDF generation. Deployed via **Docker** on a private Linux server (Synology); actively maintained.
- **[inception](https://github.com/Meltallian/inception):** NGINX + WordPress + MariaDB stack built from scratch with Docker Compose.
- **42 Lausanne:** Systems programming in C/C++, including a Unix shell (**Minishell**), an RFC 7230 HTTP/1.1 server (**Webserv**), a full-stack web app (**Transcendance**), plus [push_swap](https://github.com/Meltallian/push_swap), [philosophers](https://github.com/Meltallian/philosophers), and [C++ modules](https://github.com/Meltallian/CPP).

---

### Stack

- **Languages:** Python, Java, C, C++, SQL (PostgreSQL, SQLite), JavaScript, Bash, R
- **Backend & Data:** FastAPI, Django, Pydantic, SQLModel, Alembic, Celery, Redis, REST APIs, pytest
- **NLP & ML Tooling:** Stanza, CLTK, Ollama, PyTorch, Whisper
- **Infrastructure & Quality:** Linux (Rocky), Docker, Podman / Quadlet, systemd, Jenkins, SonarQube, Maven, Git
