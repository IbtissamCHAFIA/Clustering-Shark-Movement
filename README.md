# Clustering Shark Movement

This project groups Bull Sharks and Tiger Sharks by how they move, using acoustic telemetry data. It turns each shark's detections into one directed movement graph per half-day (day or night). Every graph is summarised by extracted graph-structure, space and depth features. Sharks are then compared using all of their graphs together, through an energy distance, and clustered with exact K-Medoids. A last notebook tests how much the clusters depend on the analysis choices.

## Contents

- Data Source
- Repository structure
- Notebook guide and execution order
- Outputs
- How to use
- Environment and setup
- Additional notes

## Data Source

The primary dataset is hosted on Zenodo and can be accessed via [this link](https://doi.org/10.5281/zenodo.15250000).

The notebooks read three files from it: `Detections.csv` (time, shark, station), `Stations.csv` (receiver location, sub-area, depth) and `Sharks.csv` (species, sex, length, release site).

## Repository structure

```
Clustering Shark Movement/
├── Notebooks/
│   ├── Graphs construction.ipynb
│   ├── Graphs features extraction.ipynb
│   ├── Sharks clustering.ipynb
│   └── Sensitivity analysis.ipynb
└── Outputs/
```

## Notebook guide and execution order

| Order | Notebook | Purpose |
|---|---|---|
| 1 | `Graphs construction.ipynb` | Split the detections by shark, date and period: day (`jour`, 06:00–17:59) or night (`nuit`, 18:00–05:59). Build one directed graph per shark and half-day: stations are nodes, and an edge links two stations visited less than 60 min apart, weighted by the shortest gap in minutes. Each node carries `Sub_Area`, `Depth_m`, `Latitude`, `Longitude` and `n_detections`. Each connected component is saved as a `.gml` file. |
| 2 | `Graphs features extraction.ipynb` | Turn each graph into one row of features in three families. **Graph structure:** stations visited, mean transit time, share of edges that cross sub-areas. **Space:** share of stations in each sub-area, and centre of activity (COA) weighted by detections (Simpfendorfer et al., 2002). **Depth:** mean and range of station depth. Also checks the features and draws a summary figure. |
| 3 | `Sharks clustering.ipynb` | Preprocess the features: log of skewed features, standardisation, and equal weight for each family. Compute the energy distance between sharks and run exact k-medoids. Choose K from bootstrap stability (ARI ≥ 0.6), with the elbow as a supporting check and a rule for one-shark outlier clusters. Profile the clusters, test links with species, sex, length and release site, and run robustness checks (k-means, unweighted families, mean + std summaries). |
| 4 | `Sensitivity analysis.ipynb` | Build the per-shark table. Change one choice at a time (time threshold of 30, 45, 90 or 120 min, 24-hour windows, short gaps, feature families, sharks with fewer than 10 graphs) and compare the clusters with the main ones. Repeat the bootstrap with blocks of 7 and 30 days. Compute the effect sizes of the links with species, sex, release site and length. |

## Outputs

`Outputs/` contains the result tables and the figures.

| File | Produced by | Content |
|---|---|---|
| `station_map.png` | Graphs construction | All receiver stations, coloured by sub-area. |
| `example_graph_2021-04-06_jour_B10M_0.png` | Graphs construction | The largest movement graph (shark B10M, day of 2021-04-06), drawn at real station positions. Node colour = sub-area, edge label = minutes. |
| `graph_features.csv` | Graphs features extraction | Feature table, with one row per graph (6,181 graphs). It keeps shark, date, period, component and file name, followed by the graph-structure, sub-area share, COA and depth features. |
| `features_figure.png` | Graphs features extraction | (a) COA of 4 example sharks, (b) their graph-structure and depth features, (c) sub-area use of every shark. |
| `k_selection.png` | Sharks clustering | (a) Bootstrap stability and distortion for each K, with the stable run and the selected K. (b) Split tree showing how clusters split from one K to the next. |
| `clusters_map_K6.png` | Sharks clustering | For the selected K = 6: (a) MDS map of the sharks from the energy distance, with medoids starred, and (b) the distance heatmap ordered by cluster. |
| `clusters_profiles_K6.png` | Sharks clustering | Cluster profiles: COA and 50% core areas on a map, sub-area use, graph structure and depth features, and share of day and night graphs. |
| `shark_table.csv` | Sensitivity analysis | One row per tagged shark (30): species, sex, length, release date and site, first and last detection, days monitored and detected, half-days with and without a graph, number of graphs, cluster. |
| `sensitivity_analysis.csv` | Sensitivity analysis | Agreement (ARI) with the main clusters, cluster sizes and outliers for each changed choice. |
| `block_bootstrap.csv` | Sensitivity analysis | Stability for each K with 7-day and 30-day blocks, and without the sharks with fewer than 10 graphs, with the selected K. |
| `association_tests.csv` | Sensitivity analysis | Tests and effect sizes for species, sex, release site and length. |

**Intermediate files** are written to the data folder, not to this repository:

- `Data/detections_by_shark_day_night/<shark>/<date>_<period>.csv` holds the detections split by shark and half-day.
- `Data/data_graphs/graphs/<date>_<period>_<shark>_<component>.gml` holds the movement graphs (e.g. `2018-12-08_jour_B01F_0.gml`).

## How to use

1. Download the data from the Zenodo link.
2. In the Configuration cell of each notebook, change `DATA_DIR` and `OUTPUT_DIR` to point to your own folders.
3. Run `Graphs construction.ipynb` to build the movement graphs.
4. Run `Graphs features extraction.ipynb` to create `Outputs/graph_features.csv`.
5. Run `Sharks clustering.ipynb` to choose K, cluster the sharks and save the figures. To force a number of clusters, set `K_MAIN` to an integer instead of `None`.
6. Run `Sensitivity analysis.ipynb` to build the shark table and test the analysis choices. It runs 12 processes in parallel: lower `N_JOBS` on a small computer.

## Environment and setup

| Component | Version |
|---|---|
| Python | 3.12.7 |
| NumPy | 2.5.3 |
| pandas | 3.0.1 |
| NetworkX | 3.6.1 |
| Matplotlib | 3.10.8 |
| seaborn | 0.13.2 |
| contextily | 1.7.1 |
| SciPy | 1.17.1 |
| scikit-learn | 1.8.0 |
| tqdm | 4.67.3 |

`Sensitivity analysis.ipynb` was run with NumPy 2.5.4, pandas 2.3.3, NetworkX 3.7, scikit-learn 1.9.1 and joblib 1.6.0, and gives the same clusters.

## Additional notes

- The paths in the notebooks are absolute and specific to one machine. Update them before running.
- The basemaps (contextily, OpenStreetMap) need an internet connection.
- Clustering uses `SEED = 42` and `N_BOOT = 200` bootstrap resamples, and tests K from 2 to 8.
- Sharks with fewer than `SMALL_N = 10` graphs are kept but flagged (hollow markers in the figures).
- Shark information (species, sex, length, release site) only describes the clusters. It is never used to build them.
- The clusters depend on the 60-minute threshold: with 30, 45, 90 or 120 minutes, the ARI with the main clusters is 0.57 to 0.71. Read the membership of single sharks with caution.
