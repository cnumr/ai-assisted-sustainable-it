# Changelog

## 3.2.0 — 2026-12-05

### Ajouté

- `ecodesign` et `ecocode` agissent sans poser de question et terminent la
  réponse par une ligne « 🌱 Éco-conception appliquée » lorsqu'ils ont changé
  la solution.
- Les trois skills vérifient au plus une fois par semaine la disponibilité
  d'une mise à jour (`npx skills check`) et proposent `npx skills update`,
  lancé uniquement avec l'accord de l'utilisateur.
- `ecodesign` et `ecocode` appliquent les fiches `mcp-greenit` par paliers,
  de 5/5 jusqu'à l'ensemble du référentiel, et suivent la progression dans
  `ecoconception.md` à la racine du projet.

### Modifié

- `ecodesign` et `ecocode` s'appuient sur `mcp-greenit` comme source de
  référence. Leurs règles internes sont déplacées dans
  `references/regles-repli.md` et ne sont chargées que si le MCP n'est pas
  configuré ou ne répond pas, ce qui allège la fenêtre de contexte.
  `mcp-greenit` devient requis pour tous les skills.
- Limite le coût en contexte de `mcp-greenit` : une ou deux recherches par
  tâche, et une fiche complète seulement si l'aperçu ne suffit pas.

## 3.1.0 — 2026-09-13

### Ajouté

- Ajoute l'audit d'ecoconception fonctionnelle aux perimetres fonctionnel,
  front, back, complet et navigateur, avec des constats separes de l'ecocode.
- Ajoute les regles de preuve produit : les hypotheses metier non prouvees sont
  declarees `a_verifier` avec les donnees necessaires.

### Modifié

- Rend la mesure EcoIndex runtime autonome : le navigateur applique la methode
  fournie par `mcp-greenit`, puis utilise ses trois metriques pour le calcul.

## 3.0.2 — 2026-09-08

### Modifié

- Définit un protocole EcoIndex navigateur reproductible pour les audits runtime :
  viewport fixe, première visite sans données locales, défilement, attentes,
  métriques `eco-index-*`, navigation avec cache et traçabilité du rapport.

## 3.0.1 — 2026-08-26

### Changements incompatibles

- Renomme les skills publics en `ecodesign`, `ecocode` et
  `audit-ecoconception`, sans alias pour `design`, `development` ni l'ancien
  skill d'audit `ecocode`.
- Rend le périmètre d'audit explicite avec `code front`, `code back`, `code`
  et `navigateur <URL>`.

## 3.0.0 — 2026-08-26

### Changements incompatibles

- Distribue désormais uniquement les skills `design`, `development` et
  `ecocode` via `npx skills@latest add cnumr/ai-assisted-sustainable-it`.
- Supprime les plugins, profils d'agents, hooks, commandes et installations
  spécifiques aux plateformes historiques.

## 2.3.1 — 2026-07-30

### Corrigé

- Sépare strictement `audits/front` (analyse statique du dépôt) de
  `audits/frontend` (audit runtime navigateur) : `front` ne référence plus
  d'URL, d'authentification ni de Playwright, et son EcoIndex est explicitement
  qualifié d'estimation basée sur le code source, jamais d'une mesure.
- Élargit le périmètre de `audits/front` au-delà de Node/HTML : couvre
  désormais les gabarits serveur (JSP, Twig, Blade, Thymeleaf, ERB…) quel que
  soit le langage (PHP, Java, Python, Ruby, .NET…).
- Documente explicitement les outils MCP Playwright requis par
  `audits/frontend` (et son agent) pour éviter qu'un harness invoque le
  navigateur via bash au lieu du MCP.
- Resynchronise les agents OpenCode (`ecocode-front-analyzer`,
  `ecocode-frontend-analyzer`, `ecocode-orchestrator`) avec leurs équivalents
  canoniques.

## 2.3.0 — 2026-07-30

### Ajouté

- Approfondit `/ecocode frontend` avec une matrice de sondes runtime pour le
  réseau, les scripts, les médias, les composants, les analytics et la qualité
  web, sans dépendance Lighthouse supplémentaire.
- Ajoute un garde-fou de cohérence EcoIndex : les pages de grade C à G doivent
  expliquer leurs contributeurs mesurés ou leurs limites de mesure.
- Enrichit le rapport runtime avec une synthèse, la couverture des sondes, les
  constats transverses, les gains potentiels, un plan d'action P1 à P4, une
  conclusion et une annexe de preuves.

### Corrigé

- Corrige la configuration du rédacteur OpenCode et le test Claude Code du
  routage `/ecocode`.

## 2.2.1 — 2026-07-29

### Corrigé

- Valide les front matters YAML de tous les fichiers Markdown suivis par Git et
  corrige les descriptions des skills d'audit front-end et back-end.

## 2.2.0 — 2026-07-29

### Ajouté

- Ajoute `/ecocode frontend`, un audit runtime distinct de l'audit statique
  `front`, qui requiert le MCP Playwright et produit
  `docs/ecocode/audits/{timestamp}-audit-frontend.md`.
- Ajoute l'analyseur Codex dédié, la reprise d'un parcours après
  authentification utilisateur et les schémas structurés des observations
  runtime.
- Documente les entrées URL, JSON et l’assistance
  `/ecocode frontend init`.

### Corrigé

- Rend le plugin et ses profils d’agents découvrables par Codex après
  installation manuelle.
- Ferme les schémas JSON d’entrée et de sortie, sécurise la fusion des reprises
  d’authentification et exige une confirmation avant les actions susceptibles
  de modifier un état distant.

## 2.1.0 — 2026-07-24

### Ajouté

- Ajoute des profils d'agents d'audit spécialisés pour Codex, alignés sur les
  rôles déjà disponibles dans Claude Code et OpenCode.

### Modifié

- Documente le routage d'audit commun à Claude Code, OpenCode et Codex, avec
  exécution parallèle des analyses front-end et back-end pour `/ecocode`.
- Laisse Codex sélectionner les modèles des agents afin d'éviter les versions
  figées.

## 2.0.0 — 2026-07-23

### Changements incompatibles

- Le dépôt devient `ai-assisted-sustainable-it` et ne distribue plus que l'outil d'éco-conception `ecocode`.
- Les outils d'accessibilité sont désormais disponibles dans [ai-assisted-a11y](https://github.com/hrenaud/ai-assisted-a11y).

### Modifié

- Réorganise les skills en `design`, `development` et `audits`.
- Déplace les spécifications et plans Superpowers dans `.superpowers/`.
- Aligne les guides d'installation et les métadonnées des plugins sur `cnumr`.

## 1.2.0 — 2026-07-21

### Ajouté

- Étend le guide proactif `ecocode/dev-guide` à la conception sobre des solutions.

### Corrigé

- Aligne le test de structure RGAA sur l'agent `rgaa-page-analyzer`.
- Clarifie que `ecocode` lance les audits sur demande, tandis que `ecocode/dev-guide` applique les règles de codage de manière proactive.

## 1.1.0 — 2026-07-01

### Ajouté

- Skill RGAA 4.2.1 complet : flow multi-pages, statuts C/NC/NA/⚠, taux de conformité (fourchette bas/haut), rapport horodaté + checklist manuelle
- Agents RGAA : `rgaa-orchestrator` (coordination), `rgaa-page-analyzer` (analyse par page via MCP + Playwright), `rgaa-reporter` (rapport markdown), `rgaa-checklist` (checklist manuelle des tests ⚠)
- Commande `/rgaa` avec support multi-URLs et détection du type d'audit (rapide par défaut)
- Prérequis MCP `mcp-rgaa` documenté dans README, CLAUDE.md et fichiers d'installation

- Mode développement passif : guide compact de 19 règles Green IT (RWEB_0007 à RWEB_0106) injecté automatiquement à chaque session via le hook `SessionStart` — Claude applique les bonnes pratiques d'éco-conception en écrivant du code sans appel explicite à `/ecocode`
- Reprise d'audit existant : `/ecocode plan`, `/ecocode fix`, `/ecocode fix RWEB_XXX` reprennent depuis le dernier audit sans re-analyser ; détection automatique à chaque appel `/ecocode` quand des audits existent dans `docs/ecocode/audits/`
- Sous-skill `ecocode/resume` : lecture des fichiers d'audit markdown, extraction des problèmes et des scores, routage vers `ecocode-planner` ou `ecocode-fix-suggester`
- Deux modes d'exécution : `auto` (audit complet sans interruption avec résumé final) et `interactif` (confirmations avant l'écriture des fichiers et avant le plan d'action)
- Agent `ecocode-report-writer` : écriture automatique des résultats d'audit dans des fichiers markdown horodatés séparés par couche (`docs/ecocode/audits/{timestamp}-audit-front.md`, `docs/ecocode/audits/{timestamp}-audit-back.md`) au lieu de l'affichage terminal
- Agent `ecocode-planner` : génération sur demande d'un plan d'action priorisé P1→P4 dans `docs/ecocode/plans/{timestamp}-plan.md`, avec cases à cocher, code avant/après adapté au framework, et commandes exactes
- Skill `ecocode/report-writer` : format des fichiers d'audit (front et back)
- Skill `ecocode/planner` : format du plan d'action (matrice effort/impact, cases à cocher)
- Rapport light + guide de correction complet interactif : après chaque audit, une question propose un guide détaillé avec code avant/après, liste précise des éléments trouvés et commandes exactes — généré depuis le contexte existant sans relecture de fichiers

### Corrigé

- Adaptation des noms d'outils MCP renommés : préfixe `greenit_` ajouté aux fonctions `mcp-greenit`, correction de `rgaa_chercher_fiche` → `rgaa_chercher` dans le skill `rgaa`

## 1.0.0 — 2026-05-18

### Ajouté

- Skills `ecocode`, `ecocode/front`, `ecocode/back` couvrant les 115 bonnes pratiques Green IT
- Agents `ecocode-orchestrator`, `ecocode-front-analyzer`, `ecocode-back-analyzer`, `ecocode-fix-suggester`
- Support multi-plateforme : Claude Code, OpenCode, Cursor, Gemini, Codex
- Hook `SessionStart` — injection du bootstrap ecocode en début de session
- Plugin OpenCode avec `config` hook et `experimental.chat.messages.transform`
- Gestion de l'authentification Playwright : détection auto, 2FA (TOTP, SMS, push), cas WebAuthn non automatisables
- Script `scripts/bump-version.sh` pour la synchronisation des versions
- Documentation développeur : `docs/contributing.md`, `docs/releasing.md`, `docs/testing.md`
