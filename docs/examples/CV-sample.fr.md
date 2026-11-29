# Camille MOREAU

**DÉVELOPPEUSE BACK-END SENIOR — PHP & PYTHON**
*(API Symfony et FastAPI, flux de données entre outils métier, PostgreSQL · 8 ans d'expérience · SaaS et distribution)*

**Disponible à partir de février 2027** · camille.moreau@example.com
Portfolio & études de cas : **[camille-moreau.example.com](https://camille-moreau.example.com)**
Nantes (44) — hybride (deux jours sur site) ou full remote
[LinkedIn](https://linkedin.example.com/in/camille-moreau) · [GitLab](https://gitlab.example.org/cmoreau)

---

## Résumé

Développeuse back-end — **8 ans d'expérience**, dont les trois dernières comme développeuse senior d'une équipe SaaS. Je conçois des **API** sur lesquelles les autres équipes peuvent compter, je relie les applications aux systèmes déjà en place (ERP, paie, e-commerce, fournisseurs d'identité) et je les fais tourner en production. **PHP 8 et Symfony** sont mon socle ; **Python** (FastAPI, pandas) fait tourner mes flux de données et mes imports.

Je tiens à un code que la personne suivante peut reprendre : **tests automatisés avant les fonctionnalités**, contrats d'API clairs (OpenAPI), pull requests courtes et journaux lisibles. J'aime le moment où un traitement lent et fragile devient ennuyeux.

Chez **Orbelis**, un SaaS de planification du personnel, j'ai reconstruit l'API publique utilisée par plus de **300 entreprises clientes** : temps de réponse divisé par quatre, **99,95 % de disponibilité** sur douze mois, et une politique de versions qui nous a permis de faire évoluer l'API sans casser une seule intégration.

---

## Compétences Techniques

*   **Back-end & API :** **PHP 8** (Symfony 6 / 7, Doctrine, Messenger), **Python 3** (FastAPI, SQLAlchemy, pandas) ; API REST documentées en OpenAPI, webhooks, OAuth 2 / OpenID Connect, versions et dépréciation d'API.
*   **Données & intégration :** **PostgreSQL** (index, partitionnement, plans d'exécution), MySQL / MariaDB, Redis ; traitements ETL, imports CSV / XML / EDI, files de messages (RabbitMQ), connecteurs vers ERP, logiciels de paie et plateformes e-commerce.
*   **Qualité :** PHPUnit, pytest, tests de contrat, analyse statique (PHPStan niveau 8, mypy), revues de code ; couverture de tests maintenue au-dessus de 85 % sur les modules centraux.
*   **Infrastructure :** **Docker / Compose**, Linux, Nginx, GitLab CI/CD (build, tests, déploiement par environnement), bases de Kubernetes ; supervision avec Prometheus et Grafana, journaux structurés.
*   **Sécurité :** OWASP Top 10, gestion des secrets, accès au moindre privilège, traitement des données personnelles selon le RGPD (conservation, export, suppression).
*   **Front-end (assez pour livrer une fonctionnalité) :** TypeScript, Vue 3, Twig ; bases de l'accessibilité.
*   **Méthodes :** Scrum et Kanban, spécifications techniques, registres de décisions d'architecture, accompagnement de développeurs juniors.

---

## Réalisations sélectionnées

*   **API publique d'un SaaS de planification** — Orbelis : API reconstruite sur Symfony avec des routes versionnées, limitation de débit et webhooks ; **temps de réponse divisé par quatre**, 99,95 % de disponibilité sur douze mois, documentation générée depuis le code et lue par plus de 300 entreprises clientes.
*   **Connecteur d'export vers la paie** — Orbelis : exports mensuels vers quatre logiciels de paie, avec un mode d'essai et un rapport d'erreurs lisible ; tickets de support sur les exports **en baisse de 70 %** en six mois.
*   **Synchronisation des stocks d'une coopérative de distribution** — Coopérative Vallorge : service Python qui rapproche l'ERP et la boutique en ligne toutes les cinq minutes au lieu d'une fois par nuit ; **survente passée d'environ 40 commandes par semaine à moins de 3**.
*   **Migration d'une application PHP ancienne** — Coopérative Vallorge : portail fournisseurs passé de PHP 5.6 à PHP 8 et Symfony, étape par étape derrière les mêmes adresses, sans interruption de service.
*   **Contribution open source** — mainteneuse d'un petit bundle Symfony d'import CSV avec validation, utilisé par quelques dizaines de projets. *[Code](https://gitlab.example.org/cmoreau/csv-import-bundle)*

---

## Expérience Professionnelle

### 03/2023 – aujourd'hui · Nantes · Hybride
**Développeuse back-end senior** — *Orbelis (SaaS de planification du personnel, 45 personnes)*

Développeuse senior de l'équipe intégrations (quatre développeurs) : API publique, connecteurs et imports de données.

*   **API :** refonte de l'API publique (Symfony 7, PostgreSQL), politique de versions, limitation de débit, webhooks avec nouvelles tentatives automatiques.
*   **Intégrations :** connecteurs paie et RH, authentification unique OpenID Connect pour les grands comptes.
*   **Performance :** plans d'exécution revus, cache Redis, partitionnement des tables d'historique (**300 millions de lignes**).
*   **Données personnelles :** export et suppression sur demande, règles de conservation appliquées par des tâches planifiées, journal d'audit pour les administrateurs.
*   **Équipe :** revues de code, intégration de deux développeurs juniors, registres de décisions d'architecture, astreintes.

### 09/2020 – 02/2023 · Nantes · Sur site
**Développeuse back-end (PHP / Python)** — *Coopérative Vallorge (coopérative de distribution alimentaire, 120 magasins)*

Arrivée dans une équipe de trois pour reprendre les applications entre le siège, l'entrepôt et les magasins, pour la plupart écrites dix ans plus tôt et peu testées.

*   **Flux de données :** services Python entre l'ERP, l'entrepôt et la boutique en ligne ; imports fournisseurs (CSV, EDI) avec validation et rapports d'erreurs.
*   **Existant :** migration du portail fournisseurs vers PHP 8 et Symfony, tests unitaires et fonctionnels ajoutés avant chaque changement.
*   **Pilotage :** rapports quotidiens des ventes et des stocks pour les acheteurs, à la place d'une douzaine de tableurs tenus à jour à la main.
*   **Production :** pipelines GitLab CI/CD, déploiement Docker, tableaux de supervision partagés avec l'équipe support.

### 09/2016 – 08/2020 · Angers · Sur site
**Développeuse web PHP, en alternance puis en CDI** — *Brisemer (agence web, 12 personnes)*

*   **Projets clients :** sites et extranets pour des PME et des associations locales (Symfony, WordPress), réservation en ligne, intégration du paiement.
*   **Maintenance :** reprise de projets d'autres prestataires, mises à jour de sécurité, migrations d'hébergement.
*   **Outillage :** premiers pipelines de CI de l'agence, environnement de développement Docker partagé et conventions de code communes.

---

## Formations & Certifications

*   **Master informatique**, parcours génie logiciel (2018, en alternance)
*   **Licence informatique** (2016)
*   **Certification Symfony** (2022)
*   **Formation performance PostgreSQL**, 3 jours (2024)

## Langues

*   Français natif
*   Anglais professionnel (C1)
*   Espagnol (notions)

## Centres d'intérêt

*   Bénévole d'un club de course à pied : site et outil d'inscription aux courses
*   Présentations aux meetups PHP et PostgreSQL locaux
*   Jeux de société coopératifs
