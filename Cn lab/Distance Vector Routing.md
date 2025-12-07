# ⚠️ Bro, This is My Own Way — Not ChatGPT  
### I Practiced This Using CodeChef 💻🔥

# ⭐ Distance Vector Routing Algorithm – CN Lab (JNTUA R23)
### Simple, Exam-Ready, and Viva-Friendly  
(Complete Program + Input + Output + Explanation + Viva)

---

## ✅ C Program – Distance Vector Routing (Bellman–Ford Based)

```c
#include <stdio.h>

struct node {
    int dist[20];
    int next[20];
} router[20];

int main() {
    int n;
    printf("Enter number of routers: ");
    scanf("%d", &n);

    int cost[20][20];

    printf("Enter cost adjacency matrix (9999 for no link):\n");
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++) {
            scanf("%d", &cost[i][j]);
            cost[i][j] = (i == j) ? 0 : cost[i][j];
        }

    // Initialize routing tables
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            router[i].dist[j] = cost[i][j];
            router[i].next[j] = j;
        }
    }

    int updated;
    do {
        updated = 0;

        for (int i = 0; i < n; i++) {       // For each router
            for (int j = 0; j < n; j++) {   // For each destination
                for (int k = 0; k < n; k++) {  // For each neighbor
                    if (router[i].dist[j] > cost[i][k] + router[k].dist[j]) {
                        router[i].dist[j] = cost[i][k] + router[k].dist[j];
                        router[i].next[j] = k;
                        updated = 1;
                    }
                }
            }
        }

    } while (updated);

    printf("\nFinal Distance Vector Routing Tables:\n");
    for (int i = 0; i < n; i++) {
        printf("\nRouter %d:\n", i);
        printf("Dest\tNextHop\tCost\n");
        for (int j = 0; j < n; j++) {
            printf("%d\t%d\t%d\n", j, router[i].next[j], router[i].dist[j]);
        }
    }

    return 0;
}
```
Sample Input 
```
4
0 1 3 9999
1 0 1 4
3 1 0 2
9999 4 2 0
```
Sample Output:
```
Router 0:
Dest  NextHop  Cost
0     0        0
1     1        1
2     1        2
3     2        4
```

Explanation (Record / Viva)

✔ What is Distance Vector Routing?

Distance Vector Routing is a dynamic routing algorithm that uses the Bellman-Ford equation to compute shortest paths.

Each router maintains a routing table containing:

Destination

Cost

Next hop


Routers exchange their tables periodically until no more changes occur.


---

🧠 How the Algorithm Works (Simple Explanation)

1. Router knows only its direct neighbors


2. Routers exchange distance vectors


3. Router updates table using:



⭐ Bellman–Ford Formula
```
D[i][j] = min( D[i][j], cost(i,k) + D[k][j] )
```
4. Repeat until no updates → network convergence

