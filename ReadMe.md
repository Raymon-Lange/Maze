# Maze Visualizer

A maze generation and solving visualizer built with Python and Pygame. It animates the full process — carving the maze, exploring paths, and highlighting the solution — then resets and repeats indefinitely.

## What it does

The visualizer runs a continuous loop with three animated phases:

1. **Build** — the maze is carved out cell by cell using recursive backtracking
2. **Explore** — the solver searches the maze, highlighting every cell it visits
3. **Solution** — the shortest path is drawn, then a stats overlay is shown before the next loop begins

### Algorithms

**Generation — Recursive Backtracking**
- Starts at a random cell and carves passages by visiting unvisited neighbors two cells away
- Backtracks when stuck, guaranteeing a perfect maze (exactly one path between any two points)

**Solving — A\* (first run)**
- Uses a priority queue ordered by `f = g + h`, where `g` is steps taken and `h` is Manhattan distance to the goal
- Efficiently finds the shortest path by always exploring the most promising node first

**Solving — Backtracking DFS (subsequent runs)**
- Simple depth-first search that tries each direction recursively
- Finds a valid path but not necessarily the shortest one

### Start and end placement
- Start is placed randomly in the **top-left quadrant**
- End is placed randomly in the **bottom-right quadrant**

### Cell colors
| Color | Meaning |
|-------|---------|
| Black | Wall |
| White | Open path |
| Pink | Start position |
| Green | End position |
| Light pink | Explored during solving |

---

## Installation

Make sure you have Python installed. You can download it from the [official website](https://www.python.org/downloads/).

### Installing dependencies

This project uses `pygame-ce` (Pygame Community Edition). Install it with:

```bash
pip install pygame-ce
```

Or install from the requirements file:

```bash
pip install -r requirements.txt
```

### Verifying pip

Python comes with pip pre-installed. You can verify this by running:

```bash
pip --version
```

If pip is not installed, download [get-pip.py](https://bootstrap.pypa.io/get-pip.py) and run:

```bash
python get-pip.py
```

---

## Running

```bash
python Display.py
```

Close the window to exit.
