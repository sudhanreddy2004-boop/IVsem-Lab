# ⚠️ Bro, This is My Own Way — Not ChatGPT.  
### I Practiced This Using CodeChef 💻🔥

(You can put your program or notes below)


# ⭐ Dijkstra’s Algorithm – Complete CN Lab Record (JNTUA R23)

This file contains:
✔ C Program  
✔ Input  
✔ Output  
✔ Explanation  
✔ Viva Questions  
(All combined in one place)

---

## ✅ C Program (Dijkstra’s Algorithm)

```c
#include <stdio.h>
#define INF 999999

int main() {
    int n, m, source;

    printf("Enter number of nodes: ");
    scanf("%d", &n);

    printf("Enter number of edges: ");
    scanf("%d", &m);

    int cost[n][n];

    // Initialize cost matrix with INF
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            cost[i][j] = INF;

    printf("Enter edges (u v w):\n");
    for (int i = 0; i < m; i++) {
        int u, v, w;
        scanf("%d %d %d", &u, &v, &w);
        u--; v--;  
        cost[u][v] = w;
        cost[v][u] = w;  
    }

    printf("Enter the source node: ");
    scanf("%d", &source);
    source--;

    int dist[n], visited[n];

    for (int i = 0; i < n; i++) {
        dist[i] = INF;
        visited[i] = 0;
    }

    dist[source] = 0;

    // Dijkstra Algorithm
    for (int k = 0; k < n; k++) {
        int min = INF, u = -1;

        for (int i = 0; i < n; i++)
            if (!visited[i] && dist[i] < min) {
                min = dist[i];
                u = i;
            }

        visited[u] = 1;

        for (int v = 0; v < n; v++) {
            if (!visited[v] && cost[u][v] != INF &&
                dist[u] + cost[u][v] < dist[v]) {
                dist[v] = dist[u] + cost[u][v];
            }
        }
    }

    printf("\nShortest paths from source %d:\n", source);
    for (int i = 0; i < n; i++) {
        printf("Node %d → Distance = %d\n", i, dist[i]);
    }

    return 0;
}
```
---
```
Enter number of nodes: 6
Enter number of edges: 7
Enter edges (u v w):
1 2 4
1 3 4
2 3 2
3 4 4
3 5 2
4 6 3
5 6 3
Enter the source node: 1
```
---
```
Shortest paths from source 0:
Node 0 → Distance = 0
Node 1 → Distance = 4
Node 2 → Distance = 4
Node 3 → Distance = 8
Node 4 → Distance = 6
Node 5 → Distance = 9
```
What is Dijkstra’s Algorithm?

A shortest path algorithm.

Finds minimum distance from one source to all other nodes.

Used in routing protocols like OSPF.

2️⃣ How It Works (Simple Steps)

Start from the source.

Set distances (0 for source, INF for others).

Pick the unvisited node with the smallest distance.

Update distance of its neighbors.

Mark it visited.

Repeat until all nodes are visited.
