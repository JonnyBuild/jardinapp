# Assistant Arrosage

Wizard interactif pour dimensionner un réseau d'arrosage goutte-à-goutte (potager, jardin).

## Ce qu'il calcule

- Débit total nécessaire (L/h, m³/h)
- Pression et HMT requis
- Diamètres des tuyaux (collecteur principal + branches par parcelle)
- Pompe recommandée (3 niveaux : économique / recommandée / confort)
- Liste de matériel à acheter
- Consommation prévisionnelle (eau, électricité, coût mensuel et saisonnier)

## Usage

Ouvrir `index-v2.html` dans un navigateur. Aucun serveur ni build nécessaire.

## Sources d'eau supportées

- Réseau (avec pression bar)
- Puits (profondeur)
- Forage (profondeur)
- Étang (hauteur d'aspiration)

## Stack

HTML + Alpine.js 3.x via CDN. Aucune dépendance.
