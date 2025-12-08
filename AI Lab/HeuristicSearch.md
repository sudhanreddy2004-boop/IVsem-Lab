
# ⭐ Heuristic Search (Greedy Best-First Search) – Python Program  
### Dynamic Input Version (Simple & Exam Ready)

---

## ✅ Python Code – Full Program
```python
def heuristic_search(graph, h, start, goal):
    open_list = [start]
    visited = []

    while open_list:
        # Pick node with smallest heuristic value
        node = min(open_list, key=lambda x: h[x])
        open_list.remove(node)
        visited.append(node)

        if node == goal:
            print("\nVisited Order:", visited)
            return

        for neigh in graph[node]:
            if neigh not in visited:
                open_list.append(neigh)

    print("Goal not reachable")


# ----- MAIN -----
graph = {}
h = {}

n = int(input("Enter number of nodes: "))

print("Enter node names:")
nodes = []
for i in range(n):
    nodes.append(input().strip())

print("\nEnter adjacency list:")
for node in nodes:
    graph[node] = input(f"Neighbors of {node} (space separated): ").split()

print("\nEnter heuristic values:")
for node in nodes:
    h[node] = int(input(f"Heuristic of {node}: "))

start = input("\nEnter start node: ").strip()
goal = input("Enter goal node: ").strip()

heuristic_search(graph, h, start, goal)
```
Sample Input:
```
Enter number of nodes: 5
Enter node names:
A
B
C
D
E

Enter adjacency list:
Neighbors of A (space separated): B C
Neighbors of B (space separated): D
Neighbors of C (space separated): E
Neighbors of D (space separated):
Neighbors of E (space separated):

Enter heuristic values:
A: 7
B: 4
C: 2
D: 6
E: 0

Enter start node: A
Enter goal node: E

```
Sample Output:
```
Visited Order: ['A', 'C', 'E']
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