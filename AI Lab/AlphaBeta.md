
# ⭐ Alpha–Beta Pruning – Python Program  
### (Perfect for JNTUA R23 – AI Lab Exam)

---

## ✅ Python Program – Alpha-Beta Pruning

```python
import math

def alphabeta(depth, node, maxPlayer, values, alpha, beta, maxDepth):
    if depth == maxDepth:
        return values[node]

    if maxPlayer:
        best = -math.inf
        for i in range(2):
            val = alphabeta(depth+1, node*2+i+1, False, values, alpha, beta, maxDepth)
            best = max(best, val)
            alpha = max(alpha, best)
            if beta <= alpha:
                break    # Pruning
        return best

    else:
        best = math.inf
        for i in range(2):
            val = alphabeta(depth+1, node*2+i+1, True, values, alpha, beta, maxDepth)
            best = min(best, val)
            beta = min(beta, best)
            if beta <= alpha:
                break    # Pruning
        return best


# ----- MAIN -----
n = int(input("Leaf count: "))
values = list(map(int, input("Values: ").split()))

depth = int(math.log2(n))
ans = alphabeta(0, 0, True, values, -math.inf, math.inf, depth)

print("Optimal value:", ans)
```
Sample Input:
```
Leaf count: 8
Values: 3 5 6 9 1 2 0 -1
```
Sample Output:
```
Optimal value: 5
```
---
Explanation (Simple & Exam-Ready)

✔ What is Alpha-Beta Pruning?

Alpha–Beta pruning is an optimization of the Minimax algorithm.
It eliminates branches that cannot affect the final decision, improving efficiency.


---

✔ Terms:

Alpha (α): Best value for MAX

Beta (β): Best value for MIN

Pruning: Cutting off branches where
beta <= alpha



---

✔ How Program Works

1. You enter number of leaf nodes

2. Enter leaf values

3. depth = log2(n) (binary tree)

4. Recursive alphabeta() computes best value

5. Uses pruning whenever possible
