[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/I7NCKCh8)

# Week 10 Coding #8: Haunted Hotel Sweep

**Student:** MD AHANAF AKIF RAFID  
**GitHub:** [rafidahanaf666](https://github.com/rafidahanaf666)

---

## Summary

This assignment models a haunted hotel as an undirected graph where rooms and areas are nodes and hallways, stairs, and doors are edges. The goal is to implement four graph helper functions that let a security guard sweep the hotel safely.

BFS (breadth-first search) explores the hotel level by level using a queue, visiting all areas closest to the start before going deeper. DFS (depth-first search) explores as far down one path as possible before backtracking, using a stack.

The `visited` set is critical in both traversals because the hotel has loops — without it, the guard would walk in circles forever and never finish the sweep.

---

## Approach

### `get_neighbors`
Used `dict.get(area, [])` to safely return the neighbor list or an empty list if the area is not in the graph. No extra checks needed.

### `has_path`
Checked upfront whether `start` or `target` is missing from the graph, and handled `start == target` as an immediate `True`. Then ran BFS from `start`, returning `True` the moment `target` is found among neighbors, or `False` if the queue empties without finding it.

### `bfs_order`
Used `collections.deque` as the queue. Added `start` to `visited` before the loop to avoid duplicates. Popped from the left, appended each unvisited neighbor to both `visited` and the queue, and recorded each popped node in the result list.

### `dfs_order`
Used a plain list as a stack (`stack.pop()` from the right). Pushed neighbors in `reversed()` order so that the first neighbor in the original list ends up on top of the stack and is visited first. Marked nodes as visited only when popped, not when pushed, to handle cases where the same node is pushed multiple times before being visited.

### `count_reachable_areas` (Stretch)
Reused the BFS pattern from `bfs_order` and returned `len(visited)` at the end — the size of the visited set is exactly the number of reachable areas.

---

## Complexity

### `get_neighbors`
- **Time:** O(1) average — dictionary lookup by key
- **Space:** O(1) — returns a reference to the existing list, no copy

### `has_path`
- **Time:** O(V + E) — each node is visited at most once; each edge is checked at most once
- **Space:** O(V) — the visited set and queue together hold at most V entries

### `bfs_order`
- **Time:** O(V + E) — same reasoning as `has_path`
- **Space:** O(V) — visited set and queue both scale with the number of nodes

### `dfs_order`
- **Time:** O(V + E) — each node and edge is processed at most once
- **Space:** O(V) — visited set and stack both scale with the number of nodes

### Stretch: `count_reachable_areas`
- **Time:** O(V + E) — full BFS over the reachable subgraph
- **Space:** O(V) — visited set holds all reachable nodes

---

## Edge-Case Checklist

- [x] Empty graph — all functions return `[]`, `False`, or `0` correctly
- [x] Missing start area — `bfs_order`, `dfs_order` return `[]`; `has_path` returns `False`; `count_reachable_areas` returns `0`
- [x] Missing target area — `has_path` returns `False`
- [x] `start == target` — `has_path` returns `True` if the area exists, `False` if it does not
- [x] Graph with a cycle — the `visited` set prevents infinite loops in all traversals
- [x] Disconnected graph — `has_path` correctly returns `False` for areas in a separate component; BFS/DFS only visit the reachable component
- [x] Area with no neighbors — `get_neighbors` returns `[]`; `dfs_order` returns `["Attic"]` for the isolated Attic node

---

## Tests Added

No new tests were added beyond the provided test suite. All provided tests pass.

---

## Known Limitations

No known limitations.

---

## Assistance & Sources

**AI used?** Yes

What it helped with:
- Structuring the DFS stack loop and the `reversed()` trick for preserving neighbor order
- Thinking through why nodes should be marked visited on pop (not on push) in DFS
- Reviewing edge-case coverage

**Other sources:**
- [Python docs — collections.deque](https://docs.python.org/3/library/collections.html#collections.deque)
- [Python docs — dict.get](https://docs.python.org/3/library/stdtypes.html#dict.get)