# Sudoku Solver using CSP & AI Techniques
An **interactive Sudoku solver** implementing **5 different AI algorithms** using **Constraint Satisfaction Problem (CSP)** techniques. Built with **IPython Widgets** for a rich GUI experience inside Jupyter Notebook.
# Features
- **5 Solving Algorithms:**
  - Backtracking DFS (Pure)
  - AC-3 + MRV (Arc Consistency)
  - Forward Checking with MRV & LCV
  - Simulated Annealing (Metaheuristic)
  - Algorithm Comparison & Benchmarking

- **Interactive Widgets:**
  - Generate puzzles (Easy → Expert)
  - Solve with selected algorithm
  - Race two algorithms against each other
  - Compare all 4 algorithms
  - Test all difficulty levels

- **Beautiful Visuals:**
  - Color-coded board (given cells vs solved cells)
  - Real-time performance metrics
  - Visual comparison with bar charts

# Quick Start
# Prerequisites
bash
pip install jupyter ipywidgets matplotlib numpy

# Interactive Demo
Generate a puzzle (Easy → Expert)
Solve with your chosen algorithm
Compare all algorithms side-by-side
Race two algorithms against each other

# Algorithms Implemented
Backtracking DFS	Complete Search	Pure DFS exploring all possibilities
AC-3 + MRV	Constraint Propagation	Arc consistency with Minimum Remaining Values heuristic
Forward Checking	Lookahead	Prunes domains with MRV + Least Constraining Value ordering
Simulated Annealing	Metaheuristic	Probabilistic hill climbing with temperature cooling

# Technical Implementation
Core Concepts:
**CSP (Constraint Satisfaction Problem)**
Variables: 81 cells on the board
Domains: {1-9} for each cell
Constraints: Row, column, and 3x3 box uniqueness
**Heuristics**
MRV (Minimum Remaining Values): Pick most constrained cell first
LCV (Least Constraining Value): Try values that leave most options
Degree Heuristic: Tie-breaker for MRV
**Inference**
AC-3: Arc consistency propagation
Forward Checking: Domain pruning after each assignment

# References
Russell, S., & Norvig, P. (2020). Artificial Intelligence: A Modern Approach (4th ed.). Pearson.
AC-3 Algorithm: Wikipedia
Simulated Annealing: [Kirkpatrick et al., 1983]
