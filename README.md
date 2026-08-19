# Football Passing Networks ⚽️📊

This repository contains Python code to generate interactive, undirected passing networks using open event data from StatsBomb. It visualizes the starting XI's passing combinations, scaling line thickness based on pass volume, and offers toggles for standard white backgrounds or a visual green football pitch.

## Features
*   **Data Retrieval:** Automatically fetches match events using statsbombpy.
*   **Data Processing:** Filters for successful passes among the Starting XI and calculates average player positions.
*   **Network Graph:** Uses networkx to calculate the weight of undirected edges (total passes between any two players).
*   **Interactive Visualization:** Uses Plotly to render hoverable nodes and edges.
*   **Pitch Integration:** Supports projecting the graph onto a metric pitch using plotly_football_pitch.

## Prerequisites
You will need Python installed along with the following libraries:

pip install statsbombpy pandas networkx plotly plotly-football-pitch

## Usage
1. Open the Jupyter Notebook (or run the Python script).
2. The default script analyzes the Spain Women's vs. England Women's match (StatsBomb competition ID 72, season ID 107).
3. Two interactive plots will be generated:
    * Scenario A: A clean, white-background network.
    * Scenario B: A network overlaid on a green pitch.

## Acknowledgements
* Data provided by [StatsBomb](https://statsbomb.com/).
