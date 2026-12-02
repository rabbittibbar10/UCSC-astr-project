# Finding star clusters with graphs

This project treats the stars within 100 parsecs of the Sun as a graph: each star is a node, and two stars are joined if they are close together in space (and, in the "5D" version, also move alike across the sky). Groups of joined stars are candidate star clusters; the project finds the Hyades, Coma Berenices and the eta Chamaeleontis cluster, tests them against chance, and checks how far the graph can follow the Hyades' tidal tails.

## Data

- **`table1c.dat`**: the Gaia Catalogue of Nearby Stars, VizieR catalogue J/A+A/649/A6 (Gaia Collaboration 2021, A&A 649, A6). It is **not** in this repository because it is too large. Download it from VizieR and put it in the same folder as the notebooks.
- **`hyacomb.tsv`**: the published Hyades and Coma Berenices members, VizieR table J/A+A/649/A6/hyacomb. It **is** in this repository.

## How to run

1. Run `main.ipynb` from top to bottom, then **save it**.
2. Run `part2.ipynb` from top to bottom. Its first code cell runs `main.ipynb` itself with `%run`, which reads the saved copy of `main.ipynb`, so `main.ipynb` must be saved first.

The notebooks save their figures as PNG files in the project folder; `report.html` uses them.

## Python packages

- numpy
- pandas
- matplotlib
- scipy
