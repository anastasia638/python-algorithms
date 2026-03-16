# Python Algorithms

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python) ![Algorithms](https://img.shields.io/badge/Algorithms-DSA-purple) ![Status](https://img.shields.io/badge/Status-Active-brightgreen)

> Python implementations of classic algorithms and data structures, with time/space complexity analysis for each implementation.

## Table of Contents
- [Overview](#overview)
- [Topics Covered](#topics-covered)
- [Project Structure](#project-structure)
- [How to Run](#how-to-run)
- [Complexity Reference](#complexity-reference)
- [Author](#author)

## Overview

A growing collection of algorithm and data structure implementations in Python, organized by category. Each file contains clean, commented code alongside Big-O complexity analysis.

## Topics Covered

### Sorting Algorithms
| Algorithm | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) |

### Data Structures
- Linked Lists (singly and doubly)
- Stacks and Queues
- Binary Search Trees
- Hash Tables
- Heaps (min/max)
- Graphs (adjacency list & matrix)

### Graph Algorithms
- BFS and DFS traversal
- Dijkstra's shortest path
- Kruskal's MST
- Topological sort

### Dynamic Programming
- Fibonacci (memoization vs tabulation)
- Knapsack problem
- Longest Common Subsequence
- Coin change problem

## Project Structure

```
python-algorithms/
├── sorting/
│   ├── bubble_sort.py
│   ├── merge_sort.py
│   ├── quick_sort.py
│   └── heap_sort.py
├── data-structures/
│   ├── linked_list.py
│   ├── stack.py
│   ├── queue.py
│   ├── bst.py
│   └── hash_table.py
├── graphs/
│   ├── bfs.py
│   ├── dfs.py
│   └── dijkstra.py
├── dynamic-programming/
│   ├── fibonacci.py
│   ├── knapsack.py
│   └── lcs.py
└── README.md
```

## How to Run

```bash
git clone https://github.com/anastasia638/python-algorithms.git
cd python-algorithms

# Run any algorithm file directly
python3 sorting/merge_sort.py
python3 graphs/dijkstra.py
```

## Author

**Meriem Silmi** — Computer Science Student, France  
Licence 3 | Université Lyon 1
