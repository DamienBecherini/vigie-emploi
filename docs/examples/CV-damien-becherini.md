# Damien BECHERINI

**SENIOR BACK-END & APPLIED AI DEVELOPER**
*(APIs in PHP and Python, Docker platforms, agents and MCP · senior WordPress · platform with 170+ sites in production)*

damien@becherini.fr
Portfolio & case studies: **[damien.becherini.fr](https://damien.becherini.fr)**
St-Pierre-lès-Nemours, France — fully remote or Paris region, direct train to Paris Gare de Lyon
[LinkedIn](https://linkedin.com/in/damien-becherini) · [GitHub](https://github.com/DamienBecherini)

---

## Summary

Back-end developer — **12 years in IT, including 7 in web engineering**. I design **APIs**, connect applications to existing systems (CRM, ERP, SaaS, SSO) and put them into production on **containerised platforms** that I can also run. **Object-oriented PHP 8** and WordPress have been my foundation since 2019; **Python** runs the API of my latest platform and my agent projects.

I put **AI to work in real systems**, within a strict framework: decision before code, blocking CI, human review. I develop daily by guiding agents (Claude Code, Cursor, Codex). I designed an **MCP server** that lets an agent drive a calculation engine (**the figures come from the engine, never from the model**), and a **LangGraph agent** that keeps a public guide up to date: it proposes sourced corrections, and I review them before merging.

For **Université Paris-Saclay**, I designed and built a hosting platform driven by an **API with more than 90 routes**, sized for the university's fleet of several hundred WordPress sites and PHP applications: **more than 170 sites in production, 150 of them migrated in one month**, with no downtime.

---

## Technical Skills

*   **Applied AI & agents:** **Claude Code**, advanced daily use (parallel agents on Git worktrees, CI checks before merging, human review), Cursor, Codex; **MCP server** with 17 tools; **LangGraph** (public project: maintenance agent for a technical guide, human in the loop).
*   **Back-end & APIs:** **object-oriented PHP 8** (namespaces, Composer, services); **REST APIs** (custom routes of the WordPress REST API, CRM / ERP / SaaS connectors, orchestration API with 90+ routes), OpenAPI documentation generated from the tests; workers and task queues (Redis), webhooks, CLI, Bash scripts; **Python**: Flask API in production, FastAPI, LangGraph and the Anthropic SDK, packages tested with pytest (700+ tests).
*   **Systems integration:** **CRM / ERP / SaaS** connectors, XML feeds, webhooks, **SSO / CAS**, automatic publication to a wiki; migration of heterogeneous PHP applications.
*   **Platforms & DevOps:** **Docker / Compose**, Linux (Debian, Ubuntu), Nginx, MariaDB, Redis; separate control plane, monitoring, isolated backups (Restic), self-healing, sizing through load tests.
*   **CI/CD & quality:** **GitHub Actions** (13 public workflows across 3 repositories: quality, tests, multi-OS release, deployment), **GitLab CI/CD** (on assignments); Vitest, Playwright, coverage, mutation testing, **SonarQube**.
*   **Senior WordPress & PHP:** business plugins, FSE themes and Gutenberg blocks (React), B2B WooCommerce, WP-CLI at scale, plugin governance across a fleet, tooled PHP version upgrades.
*   **Security:** hardening, WAF, CrowdSec, access and secrets management, integrity checks, **GDPR by design**.
*   **Front-end:** **React 19 + TypeScript**, plain JavaScript, WCAG 2.2 AA accessibility checked in CI; Electron (used on a project).

---

## Selected Projects

*   **Université Paris-Saclay hosting platform** — containerised platform driven by a Python API: **170+ sites in production, 150 migrated in one month**, zero downtime, CLI with 200+ commands, L1 / L2 / L3 documentation generated from the code. *[Case study](https://damien.becherini.fr/realisations/hebergement-wordpress-universite-paris-saclay/)*
*   **"Zero to Hero: On-Premise AI" guide, kept up to date by a LangGraph agent** — more than 120 notes in French and as many in English; every two weeks, the agent watches for changes and proposes sourced corrections that I review before merging; **11 corrections out of 11 found again** when replaying a past watch, none of them wrong. *[Online guide](https://ia-on-prem.damien.becherini.fr/)* · *[Agent code](https://github.com/DamienBecherini/vault-watch-agent)*
*   **Tax simulator for French freelancers, driven by AI through MCP** — public React 19 + TypeScript and Electron application, published on the Microsoft Store: **3,300+ unit and component tests**, 400+ end-to-end, 99% coverage of the logic, 83% mutation score (80% threshold checked every week), SonarQube quality gate; **MCP server with 17 tools**. *[Code on GitHub](https://github.com/DamienBecherini/simulateur-independant-fr)*
*   **vigie-emploi, a job search driven by an AI agent** — open-source project (MIT): SQLite database, React dashboard, CLI and an **MCP server**; the agent triages e-mail alerts, scores offers with a versioned rule grid and prepares the applications that the user approves. The rules compute, not the model; this résumé was produced with it. *[Code on GitHub](https://github.com/DamienBecherini/vigie-emploi)*
*   **Multilingual B2B WooCommerce shop** — Éditions Musicales Artchipel: professional area, per-customer discounts, quote funnel, WPML, refactoring into object-oriented PHP. *[Case study](https://damien.becherini.fr/realisations/artchipel-woocommerce-b2b/)*

---

## Experience

### 06/2025 – 10/2026 · Orsay · Hybrid
**WordPress developer & designer of the hosting platform — Freelance** — *Université Paris-Saclay*

The initial brief (a cPanel / Plesk-style panel on Docker) did not hold up: I investigated a poorly documented existing setup, wrote the specification and proposed a bespoke containerised platform. A three-month proof of concept that became a sixteen-month assignment.

*   **API & automation:** Python (Flask) API with **more than 90 routes**, asynchronous workers on Redis queues with resume after interruption, CLI with **200+ commands**, OpenAPI documentation generated from the tests.
*   **Production:** **more than 170 sites in production, 150 of them migrated in one month** (WordPress, Drupal, Joomla, SPIP, MediaWiki, GRR, Symfony, custom PHP), site-by-site cutover with rollback, zero downtime.
*   **Security & resilience:** separate control plane, WAF, CrowdSec, isolated backups, self-healing; sizing through **load tests of up to 250 sites on a single node**.
*   **WordPress at scale:** institutional FSE theme by default, hardening MU-plugins, plugins required or banned across the whole fleet; a department's intranet rebuilt outside SharePoint in ~20 days.
*   **Team:** trade-offs with the security, systems and business teams; supervision of one developer, code reviews; documentation published automatically to the IT department's wiki.

### 01/2019 – present · Remote / Paris region
**Independent senior developer — WordPress, PHP and business tools**

Assignments for SMEs, agencies, local authorities and institutions, from gathering requirements to going live.

*   **Systems integration & APIs:** CRM, ERP and SaaS through REST / JSON APIs, XML feeds, webhooks, mailing lists (HubSpot, Brevo).
*   **Bespoke development:** object-oriented PHP 8 business plugins, an ATS with an HR back office, interactive mapping, B2B WooCommerce shops.
*   **Takeover & production:** taking over other providers' code, technical debt, critical incidents, CMS and PHP version migrations, hardening.
*   **Products & AI:** tax simulator, LangGraph agent and vigie-emploi, designed and published by guiding AI agents.

### 2016 – 2017 · Vercors, France
**IoT & embedded systems R&D project (C/C++)**

Hardware and software prototyping of a connected ecosystem, as a two-person team: a fleet of **Arduino** microcontrollers communicating **by radio** with a central node, **custom protocol**, two-way control interface.

### 01/2014 – 04/2016 · Vercors, France
**IT & systems technician — Self-employed**

*   **Linux & hardware administration:** **high-performance Linux servers** (intensive GPU computing), nano-servers (Raspberry Pi, NAS, firewalls).
*   **Systems, networks & support:** secure local networks, automated backups, data recovery, troubleshooting.

---

## Education & Certifications

*   **Docker Mastery** — Udemy (2025): Docker, Compose and Swarm
*   **Top 5% in LinkedIn skill assessments** (2022): WordPress, PHP, front-end development
*   **PHP certification** — CodinGame (2023)
*   **Web Developer (two-year post-secondary level)** — École Supérieure Aristée (2018)
*   **French scientific baccalaureate**, engineering sciences option (2003)

## Languages

*   French (native)
*   English (professional)
