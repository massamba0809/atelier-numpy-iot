# Atelier NumPy — Capteurs IoT

## Contexte

Une entreprise dispose de plusieurs capteurs installés dans différents bâtiments. Ces capteurs mesurent régulièrement la **température**, l'**humidité**, la **pression** et la **consommation énergétique**.

Ce notebook a pour objectif de préparer et d'analyser ces données avec **NumPy**, avant leur transmission à un futur système de **Machine Learning** chargé de détecter des situations anormales.

## Contenu du projet

| Fichier | Description |
|---|---|
| `atelier_numpy_iot.ipynb` | Notebook Jupyter contenant l'ensemble de l'atelier, code exécuté + explications |

## Plan du notebook

1. **Listes Python vs tableaux NumPy** — comparaison des performances et du comportement des opérations.
2. **Création des données** — `zeros`, `ones`, `full`, `eye`, `arange`, `linspace`, données aléatoires reproductibles.
3. **Exploration des tableaux** — dimensions, taille, type, forme (`ndim`, `size`, `dtype`, `shape`).
4. **Indexation et slicing** — accès à des valeurs précises ou à des plages de valeurs.
5. **Filtrage booléen** — détection des températures anormales à l'aide de masques booléens.
6. **Manipulation des dimensions** — matrices multi-capteurs, `flatten`, transposée, sous-matrices.
7. **Concaténation** — fusion des données de plusieurs bâtiments (`concatenate`, `vstack`).
8. **Calcul scientifique** — statistiques descriptives, standardisation, normalisation Min-Max, conversion Fahrenheit.
9. **Broadcasting** — application automatique de corrections de calibration par capteur.
10. **Bonus** — détection d'anomalies multi-capteurs, statistiques par capteur, export CSV.

Chaque question est accompagnée du code, du résultat obtenu et d'une **explication pédagogique** justifiant la démarche.

## Prérequis

- Python 3.x
- [NumPy](https://numpy.org/)
- Jupyter Notebook / JupyterLab (ou VS Code avec l'extension Jupyter)

## Installation

```bash
pip install numpy notebook
```

## Utilisation

```bash
jupyter notebook atelier_numpy_iot.ipynb
```

Puis exécuter les cellules dans l'ordre (`Kernel > Restart & Run All`) pour reproduire l'ensemble des résultats. Les données étant générées avec des graines aléatoires fixes (`np.random.seed(...)`), les résultats sont **reproductibles** d'une exécution à l'autre.

## Livrable

Conformément aux consignes de l'atelier, ce dépôt contient le notebook `atelier_numpy_iot.ipynb` à pousser sur un dépôt public GitHub personnel.

## Auteur
massamba fall sene
