# Automatisation des Ventes

Projet de Fin d'Année — Matière : Logiciels  
**Auteur :** Imene Amira | **IDE :** VS Code | **Langage :** Python 3.x

---

## Contexte

Une entreprise de e-commerce utilise un fichier Excel pour suivre ses ventes. Ce script Python automatise l'analyse de ces données : génération, calculs, export et visualisation.

---

## Lancer le projet

```bash
pip install matplotlib        # optionnel (graphiques bonus)
python automatisation_ventes.py
```

---

## Étapes réalisées

1. **Générer `ventes.csv`** — fichier source avec les colonnes `ID, Prix, Quantite, Remise`
2. **CA Brut** — `Prix × Quantité` pour chaque ligne
3. **CA Net** — application de la remise en pourcentage
4. **TVA (20%)** — calculée sur le CA Net
5. **CA Total** — somme des CA Nets, affichée dans la console
6. **Meilleur produit** — ID du produit avec le plus gros CA Net
7. **Exporter `resultats_final.csv`** — toutes les colonnes originales + colonnes calculées

---

## Formules

| Colonne | Formule |
|---|---|
| CA Brut | `Prix × Quantité` |
| CA Net | `CA_Brut × (1 − Remise / 100)` |
| TVA | `CA_Net × 0.20` |
| CA Total | `Σ CA_Net` |

---

## Fichiers générés

| Fichier | Description |
|---|---|
| `ventes.csv` | Données brutes générées par le script |
| `resultats_final.csv` | Données enrichies avec les colonnes calculées |
| `graphiques_ventes.png` | Graphiques Matplotlib (bonus) |

---

## Bonus

- **Graphiques Matplotlib** — bar chart CA Brut/Net par produit + camembert de répartition
- **Lecture dynamique** — fonctionne avec n'importe quel fichier CSV, quelle que soit sa taille