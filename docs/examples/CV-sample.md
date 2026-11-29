# Camille MOREAU

**SENIOR BACK-END DEVELOPER — PHP & PYTHON**
*(Symfony and FastAPI APIs, data flows between business systems, PostgreSQL · 8 years of experience · SaaS and retail)*

**Available from February 2027** · camille.moreau@example.com
Portfolio & case studies: **[camille-moreau.example.com](https://camille-moreau.example.com)**
Nantes, France — hybrid (two days on site) or fully remote
[LinkedIn](https://linkedin.example.com/in/camille-moreau) · [GitLab](https://gitlab.example.org/cmoreau)

---

## Summary

Back-end developer — **8 years of experience**, the last three as the senior developer of a SaaS team. I design **APIs** that other teams can rely on, I connect applications to the systems already in place (ERP, payroll, e-commerce, identity providers) and I keep them running in production. **PHP 8 and Symfony** are my foundation; **Python** (FastAPI, pandas) runs my data flows and imports.

I care about code that the next person can take over: **automated tests before features**, clear API contracts (OpenAPI), short pull requests and readable logs. I like the moment when a slow, fragile process becomes a boring one.

At **Orbelis**, a SaaS for staff scheduling, I rebuilt the public API used by more than **300 client companies**: response time divided by four, **99.95% availability** over twelve months, and a versioning policy that let us change the API without breaking a single integration.

---

## Technical Skills

*   **Back-end & APIs:** **PHP 8** (Symfony 6 / 7, Doctrine, Messenger), **Python 3** (FastAPI, SQLAlchemy, pandas); REST APIs documented with OpenAPI, webhooks, OAuth 2 / OpenID Connect, API versioning and deprecation.
*   **Data & integration:** **PostgreSQL** (indexes, partitioning, query plans), MySQL / MariaDB, Redis; ETL jobs, CSV / XML / EDI imports, message queues (RabbitMQ), connectors to ERP, payroll and e-commerce platforms.
*   **Quality:** PHPUnit, pytest, contract tests, static analysis (PHPStan level 8, mypy), code reviews; test coverage kept above 85% on the core modules.
*   **Infrastructure:** **Docker / Compose**, Linux, Nginx, GitLab CI/CD (build, tests, deployment by environment), basic Kubernetes; monitoring with Prometheus and Grafana, structured logs.
*   **Security:** OWASP Top 10, secrets management, least-privilege access, personal data handling under the GDPR (retention, export, deletion).
*   **Front-end (enough to deliver a feature):** TypeScript, Vue 3, Twig; accessibility basics.
*   **Methods:** Scrum and Kanban, technical specifications, architecture decision records, mentoring of junior developers.

---

## Selected Projects

*   **Public API of a scheduling SaaS** — Orbelis: API rebuilt on Symfony with versioned endpoints, rate limiting and webhooks; **response time divided by four**, 99.95% availability over twelve months, documentation generated from the code and read by more than 300 client companies.
*   **Payroll export connector** — Orbelis: monthly exports to four payroll software packages, with a dry-run mode and a readable error report; support tickets on exports **down by 70%** in six months.
*   **Stock synchronisation for a retail cooperative** — Coopérative Vallorge: Python service that reconciles the ERP and the online shop every five minutes instead of once a night; **overselling down from about 40 orders a week to fewer than 3**.
*   **Migration of a legacy PHP application** — Coopérative Vallorge: supplier portal moved from PHP 5.6 to PHP 8 and Symfony, step by step behind the same URLs, with no service interruption.
*   **Open-source contribution** — maintainer of a small Symfony bundle for CSV imports with validation, used by a few dozen projects. *[Code](https://gitlab.example.org/cmoreau/csv-import-bundle)*

---

## Experience

### 03/2023 – present · Nantes · Hybrid
**Senior back-end developer** — *Orbelis (SaaS for staff scheduling, 45 people)*

Senior developer of the integrations team (four developers): public API, connectors and data imports.

*   **API:** redesign of the public API (Symfony 7, PostgreSQL), versioning policy, rate limiting, webhooks with automatic retries.
*   **Integrations:** payroll and HR connectors, single sign-on with OpenID Connect for large accounts.
*   **Performance:** query plans reviewed, caching with Redis, partitioning of the history tables (**300 million rows**).
*   **Personal data:** export and deletion on request, retention rules applied by scheduled jobs, audit trail for administrators.
*   **Team:** code reviews, onboarding of two junior developers, architecture decision records, on-call rota.

### 09/2020 – 02/2023 · Nantes · On site
**Back-end developer (PHP / Python)** — *Coopérative Vallorge (food retail cooperative, 120 shops)*

Joined a team of three to take over the applications between the head office, the warehouse and the shops, most of them written ten years earlier and barely tested.

*   **Data flows:** Python services between the ERP, the warehouse and the online shop; supplier imports (CSV, EDI) with validation and error reports.
*   **Legacy:** migration of the supplier portal to PHP 8 and Symfony, unit and functional tests added before each change.
*   **Reporting:** daily sales and stock reports for the purchasing team, replacing a dozen spreadsheets kept up to date by hand.
*   **Production:** GitLab CI/CD pipelines, Docker deployment, monitoring dashboards shared with the support team.

### 09/2016 – 08/2020 · Angers · On site
**PHP web developer, work-study then permanent contract** — *Brisemer (web agency, 12 people)*

*   **Client projects:** websites and extranets for SMEs and local associations (Symfony, WordPress), online booking, payment integration.
*   **Maintenance:** takeover of projects built by other providers, security updates, hosting migrations.
*   **Tooling:** the agency's first CI pipelines, a shared Docker development environment and common coding standards.

---

## Education & Certifications

*   **Master's degree in computer science**, software engineering track (2018, work-study)
*   **Bachelor's degree in computer science** (2016)
*   **Symfony certification** (2022)
*   **PostgreSQL performance training**, 3 days (2024)

## Languages

*   French (native)
*   English (professional, C1)
*   Spanish (basic)

## Interests

*   Volunteer for a running club: website and race registration tool
*   Talks at local PHP and PostgreSQL meetups
*   Cooperative board games
