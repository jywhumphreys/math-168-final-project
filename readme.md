# Connected-Set Power Imbalance in the Texas2k Grid

Code and data for our Math 168 final project analyzing generation–load
imbalance in the largest 2-connected component of the synthetic Texas2k
power grid, comparing the 2016 and 2024 summer-peak cases.

## Repository contents

- `Final_Data_Processing.ipynb` — main analysis notebook (parsing,
  2-connected component analysis, per-zone balance, figures)
- `Texas2k_series24_case1_2016summerPeak.RAW` — 2016 summer peak case
- `Texas2k_series24_case3_2024summerpeak.RAW` — 2024 summer peak case
- `fig1_map_2016.png` ... `fig4_region_balance.png` — generated figures

## Data source

The grid cases are from the Texas A&M Electric Grid Test Case Repository,
"Texas2k Series24 Cases with Improved Dynamics":
<https://electricgrids.engr.tamu.edu/activsg2000-dynamics-cases-2024/>

The cases are entirely synthetic and do not represent the real grid; their
load and generation profiles are derived from public data (Birchfield et
al., 2017).

## Requirements

- Python 3.9+
- networkx
- geopandas
- matplotlib
- numpy

Install with:

    pip install networkx geopandas matplotlib numpy

The map figures fetch a US states GeoJSON over the network for the Texas
border, so an internet connection is needed to regenerate Figures 1 and 2.

## How to reproduce

Open `Final_Data_Processing.ipynb` and run the cells in order:

1. Install dependencies.
2. `parse_raw_simple_graph` — builds an undirected graph from a `.RAW` file
   (buses as nodes, lines and transformers as edges).
3. `parse_bus_coordinates` — extracts bus latitude/longitude from the
   substation data.
4. Loads both cases and their coordinates.
5. Helper functions for load and generation totals.
6. `analyze_grid` — finds the largest 2-connected component and prints the
   load, generation, and relative imbalance R(S*) for each year.
7. `per_region_analysis` — aggregates load and max online generation by
   ERCOT weather zone.
8. Generates and saves all four figures.

Running the notebook top to bottom reproduces every number reported in the
paper and saves the four figures as PNG files.

## Notes

- 2-connected components are computed with
  `networkx.algorithms.approximation.k_components`, which is approximate.
- Generation totals count only online (in-service) generators.
- The grid is modeled as a simple graph, so parallel branches collapse to a
  single edge; this does not affect the node-connectivity results (see
  paper, Methods).