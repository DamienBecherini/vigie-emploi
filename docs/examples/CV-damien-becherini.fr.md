# Damien BECHERINI

**DÉVELOPPEUR SENIOR BACK-END & IA APPLIQUÉE**
*(API en PHP et Python, plateformes Docker, agents et MCP · WordPress senior · plateforme de 170+ sites en production)*

damien@becherini.fr
Portfolio & études de cas : **[damien.becherini.fr](https://damien.becherini.fr)**
St-Pierre-lès-Nemours (77) — full remote ou Île-de-France, accès en train direct Paris Gare de Lyon
[LinkedIn](https://linkedin.com/in/damien-becherini) · [GitHub](https://github.com/DamienBecherini)

---

## Résumé

Développeur back-end — **12 ans d'informatique dont 7 d'ingénierie web**. Je conçois des **API**, je relie des applications aux systèmes existants (CRM, ERP, SaaS, SSO) et je les mets en production sur des **plateformes conteneurisées** que je sais aussi exploiter. **PHP 8 POO** et WordPress sont mon socle depuis 2019 ; **Python** fait tourner l'API de ma dernière plateforme et mes projets d'agents.

Je mets l'**IA au travail dans de vrais systèmes**, sous un cadre strict : décision avant le code, CI bloquante, revue humaine. Je développe au quotidien en guidant des agents (Claude Code, Cursor, Codex). J'ai conçu un **serveur MCP** qui laisse un agent piloter un moteur de calcul (**les chiffres viennent du moteur, jamais du modèle**), et un **agent LangGraph** qui tient à jour un guide public : il propose des corrections sourcées, je les relis avant fusion.

Pour l'**Université Paris-Saclay**, j'ai conçu et développé une plateforme d'hébergement pilotée par une **API de plus de 90 routes**, dimensionnée pour le parc de plusieurs centaines de sites WordPress et applications PHP de l'université : **plus de 170 sites en production, dont 150 migrés en un mois**, sans coupure de service.

---

## Compétences Techniques

*   **IA appliquée & agents :** **Claude Code** en usage avancé quotidien (agents en parallèle sur des worktrees Git, contrôles en CI avant fusion, revue humaine), Cursor, Codex ; **serveur MCP** de 17 outils ; **LangGraph** (projet public : agent de maintenance d'un guide technique, humain dans la boucle).
*   **Back-end & API :** **PHP 8 POO** (namespaces, Composer, services) ; **API REST** (routes sur mesure de l'API REST de WordPress, connecteurs CRM / ERP / SaaS, API d'orchestration de 90+ routes), documentation OpenAPI générée depuis les tests ; workers et files de tâches (Redis), webhooks, CLI, scripts Bash ; **Python** : API Flask en production, FastAPI, LangGraph et SDK Anthropic, paquets testés sous pytest (700+ tests).
*   **Intégration SI :** connecteurs **CRM / ERP / SaaS**, flux XML, webhooks, **SSO / CAS**, publication automatique vers un wiki ; migration d'applications PHP hétérogènes.
*   **Plateformes & DevOps :** **Docker / Compose**, Linux (Debian, Ubuntu), Nginx, MariaDB, Redis ; plan de contrôle séparé, supervision, sauvegardes isolées (Restic), auto-réparation, dimensionnement par tests de charge.
*   **CI/CD & qualité :** **GitHub Actions** (13 workflows publics sur 3 dépôts : qualité, tests, release multi-OS, déploiement), **GitLab CI/CD** (en mission) ; Vitest, Playwright, couverture, tests de mutation, **SonarQube**.
*   **WordPress & PHP senior :** plugins métier, thèmes FSE et blocs Gutenberg (React), WooCommerce B2B, WP-CLI à l'échelle, gouvernance des extensions sur une flotte, montées de version PHP outillées.
*   **Sécurité :** durcissement, WAF, CrowdSec, gestion des accès et des secrets, contrôle d'intégrité, **RGPD by design**.
*   **Front-end :** **React 19 + TypeScript**, JavaScript natif, accessibilité WCAG 2.2 AA vérifiée en CI ; Electron (pratiqué sur projet).

---

## Réalisations sélectionnées

*   **Plateforme d'hébergement de l'Université Paris-Saclay** — plateforme conteneurisée pilotée par une API Python : **170+ sites en production, 150 migrés en un mois**, 0 coupure, CLI de 200+ commandes, documentation N1 / N2 / N3 générée depuis le code. *[Étude de cas](https://damien.becherini.fr/realisations/hebergement-wordpress-universite-paris-saclay/)*
*   **Guide « Zero to Hero : On-Premise AI », tenu à jour par un agent LangGraph** — plus de 120 notes en français, autant en anglais ; toutes les deux semaines, l'agent fait la veille et propose des corrections sourcées que je relis avant fusion ; **11 corrections sur 11 retrouvées** en lui faisant rejouer une veille passée, aucune fausse. *[Guide en ligne](https://ia-on-prem.damien.becherini.fr/)* · *[Code de l'agent](https://github.com/DamienBecherini/vault-watch-agent)*
*   **Simulateur fiscal pour indépendants, piloté par l'IA via MCP** — application publique React 19 + TypeScript et Electron, publiée sur le Microsoft Store : **3 300+ tests unitaires et de composants**, 400+ de bout en bout, couverture 99 % de la logique, mutation 83 % (seuil de 80 % contrôlé chaque semaine), porte qualité SonarQube ; **serveur MCP de 17 outils**. *[Code sur GitHub](https://github.com/DamienBecherini/simulateur-independant-fr)*
*   **vigie-emploi, recherche d'emploi pilotée par un agent IA** — projet open source (MIT) : base SQLite, tableau de bord React, CLI et **serveur MCP** ; l'agent trie les alertes e-mail, note les offres avec une grille de règles versionnée et prépare les candidatures que l'utilisateur valide. Les règles calculent, pas le modèle ; ce CV en est sorti. *[Code sur GitHub](https://github.com/DamienBecherini/vigie-emploi)*
*   **Boutique WooCommerce B2B multilingue** — Éditions Musicales Artchipel : espace professionnel, remises par client, tunnel de devis, WPML, refactoring en PHP POO. *[Étude de cas](https://damien.becherini.fr/realisations/artchipel-woocommerce-b2b/)*

---

## Expérience Professionnelle

### 06/2025 – 10/2026 · Orsay · Hybride
**Développeur WordPress & concepteur de la plateforme d'hébergement — Freelance** — *Université Paris-Saclay*

Le brief initial (un panneau type cPanel / Plesk sous Docker) ne tenait pas : j'ai enquêté sur un existant peu documenté, rédigé le cahier des charges et proposé une plateforme conteneurisée sur mesure. POC de trois mois devenu seize mois de mission.

*   **API & automatisation :** API Python (Flask) de **plus de 90 routes**, workers asynchrones sur files Redis avec reprise sur interruption, CLI de **200+ commandes**, documentation OpenAPI générée à partir des tests.
*   **Production :** **plus de 170 sites en production, dont 150 migrés en un mois** (WordPress, Drupal, Joomla, SPIP, MediaWiki, GRR, Symfony, PHP sur mesure), bascule site par site avec retour arrière, 0 coupure.
*   **Sécurité & résilience :** plan de contrôle séparé, WAF, CrowdSec, sauvegardes isolées, auto-réparation ; dimensionnement par **tests de charge jusqu'à 250 sites sur un seul nœud**.
*   **WordPress à l'échelle :** thème institutionnel FSE par défaut, MU-plugins de durcissement, extensions imposées ou interdites sur toute la flotte ; intranet d'une direction reconstruit hors de SharePoint en ~20 jours.
*   **Équipe :** arbitrages avec la sécurité, les systèmes et les métiers ; encadrement d'un développeur, revues de code ; documentation publiée automatiquement sur le wiki de la DSI.

### 01/2019 – aujourd'hui · Remote / Île-de-France
**Développeur senior indépendant — WordPress, PHP et outils métier**

Missions pour des PME, agences, collectivités et institutions, du recueil du besoin à la mise en production.

*   **Intégration SI & API :** CRM, ERP et SaaS via API REST / JSON, flux XML, webhooks, listes de diffusion (HubSpot, Brevo).
*   **Développement sur mesure :** plugins métier PHP 8 POO, ATS avec back-office RH, cartographie interactive, boutiques WooCommerce B2B.
*   **Reprise & production :** reprise de code d'autres prestataires, dette technique, incidents critiques, migrations de CMS et de versions PHP, durcissement.
*   **Produits & IA :** simulateur fiscal, agent LangGraph et vigie-emploi, conçus et publiés en guidant des agents IA.

### 2016 – 2017 · Vercors
**Projet R&D IoT & systèmes embarqués (C/C++)**

Prototypage matériel et logiciel d'un écosystème connecté, en binôme : flotte de microcontrôleurs **Arduino** communiquant **par radio** avec un nœud central, **protocole sur mesure**, interface de pilotage bidirectionnelle.

### 01/2014 – 04/2016 · Vercors
**Technicien informatique & systèmes — Indépendant**

*   **Administration Linux & matériel :** **serveurs Linux haute performance** (calcul GPU intensif), nano-serveurs (Raspberry Pi, NAS, firewalls).
*   **Systèmes, réseaux & support :** réseaux locaux sécurisés, sauvegardes automatisées, récupération de données, dépannage.

---

## Formations & Certifications

*   **Docker Mastery** — Udemy (2025) : Docker, Compose et Swarm
*   **Top 5 % des évaluations LinkedIn** (2022) : WordPress, PHP, développement front-end
*   **Certification PHP** — CodinGame (2023)
*   **Développeur Web (niveau Bac+2)** — École Supérieure Aristée (2018)
*   **Bac S**, option Sciences de l'ingénieur (2003)

## Langues

*   Français natif
*   Anglais professionnel
