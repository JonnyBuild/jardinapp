# Assistant Arrosage — volks.eco

> Wizard de dimensionnement de réseau d'arrosage goutte-à-goutte. MVP perso, single-file.

## Structure

```
jardinapp/
├── index-v2.html   # App complète : HTML + CSS + Alpine.js + moteur de calcul
└── docs/           # Formules hydrauliques, tables de référence
```

## Stack

- HTML monolithique + Alpine.js 3.x (CDN)
- Aucun build, aucune dépendance npm — ouvrir `index-v2.html` dans un navigateur suffit
- État géré par `arrosageApp()` (function Alpine, ~200 lignes)
- Calculs hydrauliques dans l'objet `ENGINE` (haut du `<script>`)

## Architecture interne (index-v2.html)

- Wizard 4 étapes : 0 (accueil) → 1 (jardin) → 2 (choix) → 3 (résultats)
- 3 entités principales : `source`, `parcelles[].plantes[]`, `config`
- Getters réactifs : `totalPoints`, `totalLongueur`, `volumeSemaine`, `pumpOptions`
- Méthode `calculate()` recalcule tout (débit, HMT, diamètres, inventaire, conso)

## Conventions

- Français pour le texte UI et les commentaires
- Variables CSS pour les couleurs (`--jaune`, `--bleu`, `--vert`, `--gris`)
- Unités : mm/cm pour distances, L/h pour débits, bar pour pressions, m pour HMT
- Émojis assumés dans l'UI (icônes step, types de plantes, etc.)

## Pour modifier les calculs

Lire `docs/hydraulique.md` avant de toucher l'objet `ENGINE`.

## Never

- Pas de framework lourd (React/Vue/Next) — c'est un MVP single-file volontairement
- Pas de build tool — Alpine via CDN, c'est le choix
- Pas de découpage en modules tant que le fichier reste sous ~2000 lignes
