# 🤖 AI State Space Search Solver

### 🚀 Overview
This project implements fundamental Artificial Intelligence search algorithms to solve pathfinding and navigation problems in a defined state space. The goal is to navigate an agent from a starting coordinate to a goal state while avoiding obstacles, optimizing for path cost and execution time.

The application parses an input grid configuration and compares the performance of different search strategies.

### 🧠 Algorithms Implemented
I implemented a generic search engine capable of switching between strategies:
* **Uninformed Search (Blind):**
    * **Breadth-First Search (BFS):** Guarantees the shortest path in unweighted graphs.
    * **Depth-First Search (DFS):** Explores deep into the search tree (memory efficient but not optimal).
    * **Uniform Cost Search (UCS):** Explores paths based on cumulative cost.
* **Informed Search (Heuristic):**
    * **A* (A-Star):** Uses a heuristic function ($f(n) = g(n) + h(n)$) to find the optimal path efficiently.
    * **Greedy Best-First Search:** Prioritizes nodes estimated to be closest to the goal.

### 📂 Input Format
The solver reads problem instances from `.in` files (e.g., `proiecti.in`), which define:
1.  **Grid Dimensions:** Size of the search space ($N \times M$).
2.  **Initial State:** Starting coordinates of the agent.
3.  **Goal State:** Target coordinates.
4.  **Obstacles:** Locations of blocked cells that the agent must navigate around.

### 🛠️ Tech Stack
* **Language:** C++ (Efficient memory management for large state spaces)
* **Concepts:** Graph Theory, Heuristics (Manhattan/Euclidean Distance), Priority Queues, Recursion.

### 📊 Performance Analysis
The project includes a comparative analysis (documented in `AIdocumentation.pdf`) measuring:
* **Completeness:** Does the algorithm find a solution if one exists?
* **Optimality:** Does it find the lowest-cost path?
* **Time Complexity:** Number of nodes expanded.
* **Space Complexity:** Maximum nodes stored in memory.

### ⚙️ How to Run
```bash
# Compile the solver
g++ -o solver main.cpp

# Run with input file
./solver < proiecti.in