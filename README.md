# TP 1 — Croissance bactérienne et température

**Auteurs :** Amira Zineb, aridj warda  
Master Biochimie Appliquée, USTO-MB

## Objectif
Étudier l'effet de la température (30 °C / 37 °C) sur la croissance de *E. coli*, *S. aureus* et *P. aeruginosa*.

## Données
`data/raw/croissance.csv` : souche, temperature (°C), replicat, temps_h (h), DO600 (densité optique à 600 nm).

## Reproduire l'analyse
```bash
conda env create -f environment.yml
conda activate tp1
jupyter lab
```
## Analyse statistique
Comparaison des taux de croissance à 30 °C et 37 °C par test t de Student (seuil α = 0,05).
![Courbes de croissance](téléchargement.png)

