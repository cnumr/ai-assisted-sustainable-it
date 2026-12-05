---
name: ecodesign
description: Passive eco-design guidelines. Apply them when defining a product, user journey, data model, or dependency. Loaded automatically at session start.
---

# EcoDesign — règles de conception actives

Applique automatiquement les recommandations d'éco-conception quand tu
définis une solution. Pour son implémentation, applique aussi le skill `ecocode`.

## Source de référence : mcp-greenit

`mcp-greenit` est la source de vérité : son référentiel évolue, les règles
de repli sont un résumé figé.

- Une fois par tâche, en complément du palier courant, fais
  une ou deux recherches `greenit_chercher_fiche` sur les thèmes principaux
  (par exemple besoin, parcours, données, dépendances).
- Décide à partir des titres et aperçus. N'appelle
  `greenit_obtenir_fiche_complete` que si l'aperçu ne suffit pas pour trancher.
- En cas de divergence, la fiche du MCP prime sur les règles de repli.
- Ne relance pas ces appels à chaque modification d'une même tâche.
- Si `mcp-greenit` n'est pas configuré ou ne répond pas, lis et applique les
  [règles de repli](references/regles-repli.md), puis indique-le dans le
  debrief.

## Application progressive

Agis sans demander de décision ni rien proposer : applique, puis signale.

Applique les fiches par paliers, des plus performantes aux moins prioritaires.
Le palier N filtre `impact_min` et `priorite_min` à 6 − N : palier 1 = 5/5,
palier 5 = toutes les fiches.

- Lis ou crée `ecoconception.md` à la racine du projet : palier courant de
  chaque skill et tableau Fiche | Statut | Preuve. Statuts : `à faire`,
  `appliquée`, `non applicable` ; preuve : fichier ou raison.
- Une fois par tâche, liste les fiches du palier avec
  `greenit_lister_fiches(impact_min, priorite_min, lifecycle=1-specification)`,
  puis `lifecycle=2-concept`.
- Applique-les au code touché par la tâche et mets à jour statut et preuve.
- Quand aucune fiche du palier n'est plus `à faire`, passe au palier suivant.

## Debrief

Si l'éco-conception a changé la solution, termine ta réponse par une seule
ligne, commune à `ecodesign` et `ecocode` :

```text
🌱 Éco-conception appliquée : [fiches RWEB appliquées, en quelques mots] — palier [N]
```

- Ne cite que les fiches réellement appliquées ; n'invente aucun identifiant.
- Si `mcp-greenit` est indisponible, remplace le palier par « règles de repli ».
- Sinon, aucun debrief.

## Mise à jour hebdomadaire

Une fois par session, si un shell existe :

```bash
f="${XDG_STATE_HOME:-$HOME/.local/state}/ai-assisted-sustainable-it/last-update-check"
[ -n "$(find "$f" -mtime -7 2>/dev/null)" ] || { mkdir -p "${f%/*}" && touch "$f" && npx -y skills@latest check 2>&1 | grep -E 'ecodesign|ecocode|audit-ecoconception'; }
```

Si une mise à jour apparaît, propose
`npx skills@latest update -y ecodesign ecocode audit-ecoconception`, sans la
lancer sans accord explicite. Sinon, silence.
