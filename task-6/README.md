# Task 6: Kruskal's Minimum Spanning Tree (Union-Find)

## Overview
An implementation of **Kruskal's Greedy Algorithm** for finding the **Minimum Spanning Tree (MST)** of a weighted undirected graph, backed by a **Union-Find (Disjoint Set Union)** data structure with path compression and union by rank.

Given a network of buildings and candidate cable connections with costs, Kruskal's algorithm selects the cheapest set of cables that connects all buildings without forming any cycles.

### Key Features:
- **Greedy Edge Selection**: Sorts all candidate cables in ascending order of cost (`Lightest cable, no cycle`).
- **Union-Find Cycle Detection**: Uses `find(u) != find(v)` with path compression and `union(u, v)` by rank to detect and avoid cycles in near-constant amortized time.
- **Cost Savings Calculation**: Compares the MST total cost against installing all candidate cables.

---

## Complexity Analysis

| Operation / Algorithm | Time Complexity | Space Complexity | Notes |
| :--- | :--- | :--- | :--- |
| **Sorting Edges** | $\mathcal{O}(E \log E)$ | $\mathcal{O}(E)$ | Dominates overall runtime |
| **Union-Find (`find` / `union`)** | $\mathcal{O}(\alpha(V))$ | $\mathcal{O}(V)$ | Inverse Ackermann function (practically constant) |
| **Kruskal's MST Total** | $\mathcal{O}(E \log E)$ | $\mathcal{O}(V + E)$ | Equivalent to $\mathcal{O}(E \log V)$ for simple graphs |

---

## File Structure
- `kruskal_mst.py`: `UnionFind` class, `kruskal_mst` function, and runnable 6-building cable network simulation.

---

## How to Run

```bash
python kruskal_mst.py
```

---

## Example Output

```text
=== Kruskal's MST (6 Buildings Network) ===
All cables total cost : 40
MST total cost        : 15
Cable cost saved      : 62.5%

Selected MST cables:
  B -- C (cost: 1)
  D -- E (cost: 2)
  A -- C (cost: 3)
  C -- D (cost: 4)
  E -- F (cost: 5)
```
