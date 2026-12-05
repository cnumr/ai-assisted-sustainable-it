# ai-assisted-sustainable-it

Des skills pour concevoir, développer et auditer des services numériques
éco-conçus.

## Installation

```bash
npx skills@latest add cnumr/ai-assisted-sustainable-it
```

Le CLI choisit l'agent cible, l'installation globale ou dans le projet, les
skills à installer et le mode copie ou lien symbolique. Les skills publics
sont `ecodesign`, `ecocode` et `audit-ecoconception`.

## Mise à jour

Le CLI enregistre la source des skills installés et peut les mettre à jour :

```bash
npx skills@latest check       # signale les mises à jour disponibles
npx skills@latest update -y   # met à jour (projet si dans un projet, sinon global)
```

Les skills vérifient eux-mêmes, au plus une fois par semaine, si une mise à
jour est disponible, et la proposent sans jamais l'installer sans votre accord.
La date du dernier contrôle est stockée dans
`${XDG_STATE_HOME:-~/.local/state}/ai-assisted-sustainable-it/last-update-check`.

## Prérequis

- MCP `mcp-greenit` : requis pour tous les skills, source de référence des fiches RWEB.
- MCP `playwright` : requis pour les audits fonctionnels et runtime dans le navigateur.

Le CLI d'installation ne configure pas ces MCP.

`mcp-greenit` est hébergé : son référentiel évolue sans mise à jour de votre
côté, tandis que les skills restent stables.

## Utilisation

`ecodesign` et `ecocode` s'appliquent automatiquement lorsque vous concevez
ou modifiez une solution. Aucun appel explicite n'est requis. Ils ne posent
aucune question : lorsqu'ils ont changé la solution, la réponse se termine par
une seule ligne « 🌱 Éco-conception appliquée » qui cite les fiches RWEB de
`mcp-greenit`, leur source de référence.

Les fiches s'appliquent par paliers, des plus performantes (impact et priorité
5/5) aux moins prioritaires, sur le code touché par chaque tâche. Le fichier
versionné `ecoconception.md`, à la racine du projet, garde le palier courant et
le statut de chaque fiche ; le palier suivant démarre quand aucune fiche n'est
plus à faire.

| Nom exact             | Déclenchement | Périmètre                                                                     |
| --------------------- | ------------- | ----------------------------------------------------------------------------- |
| `ecodesign`           | Automatique   | Conception produit et technique.                                              |
| `ecocode`             | Automatique   | Implémentation, build et cache.                                               |
| `audit-ecoconception` | Explicite     | Audite l'eco-conception fonctionnelle et l'ecocode, le code ou le navigateur. |

Les répertoires distribués sont `skills/ecodesign`, `skills/ecocode` et
`skills/audit-ecoconception`.

Pour un audit explicite, les hôtes qui reconnaissent le préfixe `$` acceptent :

```text
$audit-ecoconception fonctionnel
$audit-ecoconception code front
$audit-ecoconception code back
$audit-ecoconception code
$audit-ecoconception navigateur https://example.com
```

`audit-ecoconception` audite l'eco-conception fonctionnelle et l'ecocode.
`ecodesign` et `ecocode` restent proactifs lors de la conception et de la
modification d'une solution.

Une demande naturelle équivalente est portable entre les hôtes.

Après l'analyse, choisissez la suite : résultat dans la conversation,
document Markdown, brouillon ou création d'issue, plan d'action, ou
corrections dans la session. Les écritures et intégrations externes demandent
toujours votre accord explicite.
