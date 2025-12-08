
# ⭐ Heuristic Search (Greedy Best-First Search) – Python Program  
### Dynamic Input Version (Simple & Exam Ready)

---

## ✅ Python Code – Full Program

```python
def heuristic_search(graph, h, start, goal):
    open_list = [start]
    visited = []

    while open_list:
        # Select node with smallest heuristic value
        node = min(open_list, key=lambda x: h[x])
        open_list.remove(node)
        visited.append(node)

        if node == goal:
            print("Visited:", visited)
            return

        # Add neighbors
        for neigh in graph[node]:
            if neigh not in visited:
                open_list.append(neigh)

    print("Goal not reachable")


# ----- MAIN -----
n = int(input("Nodes: "))
nodes = input("Node names: ").split()

graph = {node: [] for node in nodes}
h = {}

print("Heuristics:")
for node in nodes:
    h[node] = int(input(f"{node}: "))

print("Adjacency (space separated neighbors):")
for node in nodes:
    graph[node] = input(f"{node}: ").split()

start = input("Start: ")
goal = input("Goal: ")

heuristic_search(graph, h, start, goal)
```

Sample Input:
```
Nodes: 5
Node names: A B C D E

Heuristics:
A: 7
B: 4
C: 6
D: 2
E: 0

Adjacency (space separated neighbors):
A: B C
B: D
C: D E
D: E
E:

Start: A
Goal: E
```
Sample Output:
```
Visited: ['A', 'B', 'D', 'E']
```
---
Explanation (Short & Exam-Ready)

✔ What is Heuristic Search?

Heuristic Search (Greedy Best-First Search) chooses the next node using only:

h(n) = heuristic value

It always picks the node closest to the goal based on heuristic value.


---

✔ Steps of Algorithm

1. Start at the initial node

2. Pick the node with lowest heuristic value

3. Visit it

4. Add its neighbors to open list

5. Repeat until goal found


---

✔ Applications

AI search problems

Pathfinding

Robot navigation

Game AI