<div align="center">

<img src="optimized_flight_trip_final/Source_Code/flight.jpg" alt="Optimized Flight Trip Banner" width="760" />

# Optimized Flight Trip

**Graph-based flight route optimization & algorithm benchmark platform comparing 7 uninformed and informed AI search strategies over 36,520 global airline routes with an interactive Streamlit + Plotly map dashboard.**

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](optimized_flight_trip_final/Source_Code/home.py)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.33.0-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](optimized_flight_trip_final/Source_Code/requirements.txt)
[![Plotly](https://img.shields.io/badge/Plotly-5.9.0-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)](optimized_flight_trip_final/Source_Code/classes_alg_fun.py)
[![Algorithms](https://img.shields.io/badge/Search-BFS%20%7C%20DFS%20%7C%20UCS%20%7C%20A*-10b981?style=for-the-badge)](optimized_flight_trip_final/Source_Code/classes_alg_fun.py)

[Watch Application Demo Video](Optimized%20flight%20Trip%20Demo.mp4) · [Interactive App Source](optimized_flight_trip_final/Source_Code/home.py) · [Evaluation Notebook](optimized_flight_trip_final/Source_Code/optimized_flight_trip.ipynb)

</div>

---

## Overview

**Optimized Flight Trip** formulates commercial air travel between global airports as a weighted undirected state-space search problem (`GraphProblem`). Built on top of AIMA search abstractions (`Problem`, `Node`, `Graph`, `PriorityQueue`), the app computes flight itineraries across **36,520 route records** spanning **3,100 source / 3,097 destination airports**, **475 airlines**, and **225 countries**, then plots each algorithm's route and execution latency side-by-side.

### Implemented Search Algorithms (`classes_alg_fun.py`)

| Category | Algorithm | Function Name | Evaluation / Heuristic Strategy |
|---|---|---|---|
| **Uninformed** | Breadth-First Search | `breadth_first_graph_search` | Shallowest hop count (`FIFO` frontier) |
| **Uninformed** | Depth-First Search | `depth_first_graph_search` | Deep exploration (`LIFO` stack frontier) |
| **Uninformed** | Depth-Limited Search | `depth_limited_search(problem, limit=50)` | Recursive depth cap (`50`) |
| **Uninformed** | Iterative Deepening Search | `iterative_deepening_search` | Progressive depth limits `0..∞` |
| **Informed** | Uniform Cost Search | `uniform_cost_search` | Cumulative path distance `f(n) = g(n)` |
| **Informed** | Greedy Best-First Search | `greedy_best_first_graph_search` | Straight-line heuristic `f(n) = h(n)` |
| **Informed** | A\* Search | `astar_search` | Optimal combined score `f(n) = g(n) + h(n)` |

> Heuristic `GraphProblem.h(node)` uses 3D Euclidean distance over `(Latitude, Longitude, Altitude)` coordinates stored in `world_map.locations`, while edge weights correspond to route `Distance` in `Dataset.csv`.

---

## Dashboard & Workflow

```mermaid
flowchart LR
  CSV["Dataset.csv<br/>36,520 Routes · 16 Columns"] --> Graph["UndirectedGraph()<br/>Bidirectional Weighted Graph"]
  Select["Streamlit Sidebar<br/>Country -> City -> Airport"] --> Problem["GraphProblem(src, dst)"]
  Graph --> Problem
  Problem --> Bench["Run Selected Search Algorithms<br/>& Measure Execution Time"]
  Bench --> Map["Plotly Scattermapbox<br/>Overlaid Global Flight Paths"]
  Bench --> Bar["Plotly Express Bar Chart<br/>Execution Time Comparison"]
```

### Interactive Features (`home.py`)
- **Cascading Airport Selector:** Filter Source & Destination dynamically by `Country -> City -> Airport` in the Streamlit sidebar (`page_icon="✈️"`).
- **Multi-Route Geographic Map:** Renders interactive `open-street-map` paths via `draw_path` and `add_trace_path` (`Scattermapbox`), overlaying trajectories returned by each search strategy.
- **Latency Benchmarking:** Measures and visualizes `"Algorithms Execution Elapsed Time"` with `plotly.express.bar`.
- **Research Notebook:** Includes full exploratory analysis, formulation, and end-to-end route tests (e.g., *Imam Khomeini International Airport* → *Raleigh Durham International Airport*) in `optimized_flight_trip.ipynb`.

---

## Repository Structure

```text
Optimized-Flight-Trip/
├── Optimized flight Trip Demo.mp4                 # Walkthrough demonstration video
├── optimized_flight_trip_final/Source_Code/
│   ├── home.py                                    # Streamlit web UI entrypoint
│   ├── classes_alg_fun.py                         # Graph classes, 7 search algorithms & Plotly helpers
│   ├── utils.py                                   # PriorityQueue, memoize & AIMA helper utilities
│   ├── optimized_flight_trip.ipynb                # Jupyter Notebook formulation & benchmarks
│   ├── Dataset.csv                                # 36,520 airline route edges + coordinates
│   ├── flight.jpg                                 # Sidebar visual banner
│   └── requirements.txt                           # Pinned dependencies (numpy, pandas, plotly, streamlit)
└── README.md
```

---

## Getting Started

> **Important:** Run Streamlit from inside `optimized_flight_trip_final/Source_Code/` so `home.py` resolves `Dataset.csv` and `flight.jpg` relative to the working directory.

```bash
cd optimized_flight_trip_final/Source_Code
pip install -r requirements.txt
streamlit run home.py
```

### Pinned Dependencies (`requirements.txt`)
`streamlit==1.33.0` · `plotly==5.9.0` · `pandas==2.2.2` · `numpy==1.26.4`

---

## Author

**Mohamed Emad Fawzy**  
GitHub: [@Mo-3mad](https://github.com/Mo-3mad) · LinkedIn: [moo-emad](https://linkedin.com/in/moo-emad)
