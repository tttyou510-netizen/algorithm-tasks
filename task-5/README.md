# Task 5: Bipartite Checker (BFS Coloring)

## Overview
An implementation of the **Bipartite Checker** problem using **Breadth-First Search (BFS) 2-Coloring** in Python.

Given a list of people and pairs of conflicts between them, the goal is to split everyone into **two conflict-free teams** (`Team A` and `Team B`) such that no two people who have a conflict end up in the same team—or report if an odd-length conflict cycle makes splitting impossible.

### Key Features:
- **BFS 2-Coloring**: Assigns alternating colors (`0` and `1`) across each connected component using `collections.deque`.
- **Disconnected Component Handling**: Iterates over all nodes to handle separate conflict groups cleanly.
- **Conflict Detection**: Immediately detects odd cycles (or self-conflicts) where two conflicting nodes receive the same color.

---

## Complexity Analysis

| Metric | Complexity | Notes |
| :--- | :--- | :--- |
| **Time Complexity** | $\mathcal{O}(V + E)$ | Visits every person ($V$) and conflict edge ($E$) at most once |
| **Space Complexity** | $\mathcal{O}(V + E)$ | Stores the adjacency list, color map, and BFS queue |

---

## File Structure
- `bipartite_checker.py`: BFS 2-coloring implementation (`split_into_teams`) and runnable examples.

---

## How to Run

```bash
python bipartite_checker.py
```

---

## Example Output

```text
=== Example 1: Valid Two-Team Split ===
Result: Successfully split into two conflict-free teams.
Team A: ['Ali', 'Omar', 'Youssef']
Team B: ['Sara', 'Mona', 'Nour']

=== Example 2: Odd Cycle Conflict (Impossible) ===
Result: Cannot split into 2 teams: conflict cycle found between 'Karim' and 'Hassan'.
```
