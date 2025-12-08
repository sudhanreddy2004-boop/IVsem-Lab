Note: Code originally taken from StackOverflow and modified for lab practice.

# ⭐ A* Search Algorithm – Python Program  
### (Perfect for JNTUA R23 – AI Lab Exam)

---

## ✅ Python Program – A* Search (Dynamic Input)

```python
def A_star(graph, start, goal, h):
    path = [start]
    cost = 0
    current = start

    while current != goal:
        next_node = None
        best_f = float('inf')

        for neigh, g_cost in graph[current].items():
            f = g_cost + h[neigh]   # f = g + h
            if f < best_f:
                best_f = f
                next_node = neigh
                real_cost = g_cost

        if next_node is None:
            print("No path found!")
            return

        cost += real_cost
        path.append(next_node)
        current = next_node

    print("Path:", path)
    print("Total Cost:", cost)



# ------------------ DYNAMIC INPUT ------------------
n = int(input("Enter number of nodes: "))
nodes = input("Enter node names: ").split()

graph = {node: {} for node in nodes}
h = {}

print("\nEnter heuristics:")
for node in nodes:
    h[node] = int(input(f"{node}: "))

print("\nEnter adjacency list (format: neigh cost), 'end' to stop:")
for node in nodes:
    print(f"For {node}:")
    while True:
        x = input()
        if x == "end":
            break
        neigh, cost = x.split()
        graph[node][neigh] = int(cost)

start = input("\nStart node: ")
goal = input("Goal node: ")

A_star(graph, start, goal, h)
```
Sample Input 
```
Enter number of nodes: 5
Enter node names: A B C D E

Enter heuristics:
A: 5
B: 4
C: 2
D: 1
E: 0

Enter adjacency list (format: neigh cost), 'end' to stop:
For A:
B 1
C 4
end
For B:
D 2
end
For C:
D 3
E 7
end
For D:
E 1
end
For E:
end

Start node: A
Goal node: E
```
Sample Output:
```
Path: ['A', 'B', 'D', 'E']
Total Cost: 4

```
---
Explanation (Easy for Exam / Viva)

✔ What is A* Search?

A* is an informed search algorithm that finds the shortest path using:

g(n) → actual cost so far

h(n) → heuristic cost to goal

f(n) = g(n) + h(n)

It always expands the node with the lowest f value.


---

✔ How this program works?

1. Take graph (neighbors + cost)

2. Take heuristics for every node

3. Start from the initial node

4. For each neighbor compute:


f = g + h

5. Pick node with minimum f

6. Continue until goal is reached

7. Display final path + cost




---

✔ Why use A*?

Faster than BFS/DFS

Uses heuristic → reaches goal quickly

Guaranteed optimal if heuristic is admissible

---
## 💬 Found an issue or bug?

If you find any mistake in code, output, or explanation —  
please open a GitHub issue or comment below.  
I will get notified immediately and fix it as soon as possible.

[Report a Problem](https://github.com/kRamu81/IVsem-Lab/issues/new)