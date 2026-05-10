# Formules hydrauliques — moteur ENGINE

Référence des calculs implémentés dans l'objet `ENGINE` de `../index-v2.html`.

## Constantes

- `VELOCITY = 1.2` m/s — vitesse cible d'écoulement dans les tuyaux
  (compromis perte de charge / dimensionnement raisonnable)

## Table des diamètres PE disponibles

| Ø ext (mm) | Ø int (mm) | Pouces  |
| ---------- | ---------- | ------- |
| 16         | 13         | 1/2"    |
| 20         | 16         | 1/2"    |
| 25         | 21         | 3/4"    |
| 32         | 26         | 1"      |
| 40         | 35         | 1"1/4   |
| 50         | 44         | 1"1/2   |
| 63         | 55         | 2"      |

## Choix du diamètre — `findDiameter(flowLH)`

Pour un débit Q en L/h :

1. Convertir Q en m³/s : `Q_m3s = Q_LH / 3_600_000`
2. Section nécessaire : `S = Q_m3s / VELOCITY` (en m²) → conversion en mm²
3. Diamètre minimal : `D = 2·√(S/π)` (mm)
4. Choisir le premier diamètre interne dans la table ≥ D

## Hauteur Manométrique Totale — `hmt(hauteur, longueur)`

```
HMT = hauteur_aspiration + 15 + 0.065 × longueur_totale
```

- `15` = pertes de charge fixes (filtre, raccords, coudes) en mètres
- `0.065 × L` = pertes linéaires approximatives (m de colonne d'eau / m de tuyau)
- `hauteur_aspiration` = profondeur puits/forage ou hauteur étang

## Puissance pompe — `power(flowM3h, hmt)`

```
P (W) = (1000 × 9.81 × Q_m3s × HMT) / rendement
```

avec `rendement = 0.5` (pompes de jardin, valeur conservatrice).

## Pression équivalente

`1 bar ≈ 10 m de colonne d'eau` → `pression_bar = HMT / 10`

## Plages de débit goutteurs (référence métier)

| Type                    | Débit (L/h) | Usage typique |
| ----------------------- | ----------- | ------------- |
| Goutteur simple         | 2           | Potager       |
| Goutteur réglable       | 4           | Polyvalent    |
| Goutteur auto-régulant  | 2           | Pente         |
| Micro-aspergeur 90°     | 40          | Massifs       |
| Micro-aspergeur 360°    | 70          | Pelouse       |
| Tuyau poreux            | 8           | Haies         |

## Plages de débit / écart par plante

| Plante     | Débit (L/h) | Écart (cm) |
| ---------- | ----------- | ---------- |
| Tomates    | 2           | 50         |
| Salades    | 1.5         | 30         |
| Courgettes | 4           | 80         |
| Fraisiers  | 1           | 25         |
| Haricots   | 2           | 40         |
| Arbustes   | 4           | 100        |
| Fleurs     | 2           | 30         |

## Hypothèses de consommation

- Mois ≈ 4.33 semaines
- Saison d'arrosage = 6 mois
- Pompe nécessaire si source ≠ réseau
