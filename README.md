# Urban Graph Route & MST Visualizer

An academic desktop application for applying graph algorithms to urban street networks from OpenStreetMap.

## Features

- Load a city's driving network using OSMnx.
- Map origin and destination coordinates to nearby graph nodes.
- Calculate shortest paths with Dijkstra's algorithm using street lengths.
- Visualize a minimum spanning tree using NetworkX. The helper is named for Prim, but the current call uses the library's default MST algorithm.
- Compare algorithm execution times and display results with Matplotlib.

## Run locally

Install Python with Tk support and the external dependencies:

```bash
python -m pip install osmnx networkx matplotlib
python main.py
```

An internet connection is needed to obtain street-network data. Provide a city and coordinates in the GUI. The plotted routes and spanning trees are algorithm demonstrations, not a navigation service.

The commands reflect the source imports; execution was not retested for this update.
