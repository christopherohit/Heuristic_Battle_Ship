# Heuristic_Battle_Ship

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Algorithm](https://img.shields.io/badge/Algorithm-A*%20%26%20BFS-blue?style=flat-square)
![Topic](https://img.shields.io/badge/Focus-Heuristic%20Search-green?style=flat-square)

Heuristic search algorithms (**A*** and **Breadth-First Search**) implemented in Python for Battleship strategy, island-to-island pathfinding, and classic state-space search problems.

---

## Overview

This repository organizes heuristic and graph search implementations across three main modules and standalone scripts:

- **A* & Classic Search (`A Star/`)**: Graph-based A* pathfinding (`A Start.py`), 8-Puzzle solver (`8_Puzzle.py`), and algorithmic problem sets.
- **Ocean Island Pathfinding (`Ocean/`)**: Grid and coordinate mapping (`Ocean.py`, `point_in_map.py`, `Distance.py`, `Compare.py`) to compute valid canoe routes between islands within distance constraints, alongside C++ BFS/DFS demos (`demoBFS.cpp`, `demoDFS.cpp`).
- **Battleship Strategy (`Battle_Ship/`)**: Configuration, action selection, and game runner scripts (`Main_nict.py`, `_config.py`, `action.py`, `intro.py`, `join_game.py`).
- **Standalone Search Scripts**: Root-level graph traversal and utility scripts including `BFS.py`, `Draw_Dis.py`, `Sofm.py`, `essay.py`, `pccv.py`, and `sort_matrix.py`.

---

## Search & Pathfinding Flow

```mermaid
flowchart LR
    A[Problem Input / Map Grid] --> B{Search Module}
    B --> C[A* Search: A Start.py / 8_Puzzle.py]
    B --> D[BFS Traversal: BFS.py / demoBFS.cpp]
    B --> E[Ocean Routing: Ocean.py & Distance.py]
    B --> F[Battleship Agent: Main_nict.py & action.py]
    C --> G[Optimal Path / Heuristic Solution]
    D --> G
    E --> G
    F --> G
```

---

## Repository Structure

```text
Heuristic_Battle_Ship/
├── A Star/
│   ├── A Start.py          # Graph and A* search implementation
│   ├── 8_Puzzle.py         # 8-puzzle heuristic search
│   └── ...                 # Additional algorithm exercises
├── Battle_Ship/
│   ├── Main_nict.py        # Battleship entry point
│   ├── _config.py          # Game configuration
│   ├── action.py           # Move & action heuristics
│   ├── intro.py
│   └── join_game.py
├── Ocean/
│   ├── Ocean.py            # Island-to-island pathfinding solver
│   ├── point_in_map.py     # Grid mapping & coordinate utilities
│   ├── Distance.py         # Distance calculations
│   ├── Compare.py          # Dictionary & route comparison helpers
│   ├── demoBFS.cpp         # C++ BFS reference
│   └── demoDFS.cpp         # C++ DFS reference
├── BFS.py                  # Standalone Breadth-First Search example
├── Draw_Dis.py
├── Sofm.py
├── essay.py
├── pccv.py
├── sort_matrix.py
└── README.md
```

---

## Usage

Run individual Python scripts directly from the repository root (Python 3):

```bash
# Breadth-First Search demo
python BFS.py

# A* search implementation
python "A Star/A Start.py"

# Ocean island routing solver
cd Ocean && python Ocean.py

# Battleship runner
cd Battle_Ship && python Main_nict.py
```
