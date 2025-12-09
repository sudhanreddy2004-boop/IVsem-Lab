# ⭐ 8-Queen Problem – Short Backtracking Code  
### (Perfect for R23 – JNTUA – AI Lab Exam)

---

## ✅ Python Program – 8-Queen (Shortest Version)

```python
def is_safe(board, row, col):
    for i in range(col):
        if board[i] == row or abs(board[i] - row) == abs(i - col):
            return False
    return True

def solve(col, board):
    if col == 8:
        print(board)
        return True
    for row in range(8):
        if is_safe(board, row, col):
            board[col] = row
            if solve(col + 1, board):#recursive
                return True
            board[col] = -1 #backtrack
    return False #no row possible in column

board = [-1] * 8
solve(0, board)
```
Sample Output:
```
[0, 4, 7, 5, 2, 6, 1, 3]
```
Explanation (Short & Viva-Friendly)

✔ What is 8-Queen Problem?

Place 8 queens on a chessboard so that:

No two queens attack each other

No same row

No same column

No diagonal attack



---

✔ How this program works?

board[col] = row → stores queen’s position

is_safe() checks

row conflict

diagonal conflict


solve(col, board)
tries all rows

places queen if safe

moves to next column

backtracks automatically
---
Note: based on Learn Lab Exam point view 8 Queen
---

```python
# ---------- N Queens Full Working Code ----------

class Solution:
    def solveNQueens(self, n: int):
        res = []
        board = [["."] * n for _ in range(n)]

        col = [False] * n
        diag1 = [False] * (2 * n - 1)  # row - col + n - 1
        diag2 = [False] * (2 * n - 1)  # row + col

        def backtrack(row: int):
            if row == n:
                # Convert board rows to strings
                res.append(["".join(r) for r in board])
                return

            for c in range(n):
                d1 = row - c + n - 1
                d2 = row + c

                # Check if safe
                if not col[c] and not diag1[d1] and not diag2[d2]:
                    col[c] = diag1[d1] = diag2[d2] = True
                    board[row][c] = "Q"

                    backtrack(row + 1)

                    # Backtrack
                    board[row][c] = "."
                    col[c] = diag1[d1] = diag2[d2] = False

        backtrack(0)
        return res


# ---------- Input / Output Handling ----------

if __name__ == "__main__":
    n = int(input().strip())

    solver = Solution()
    solutions = solver.solveNQueens(n)

    # Print all solutions
    for sol in solutions:
        for row in sol:
            print(row)
        print()  # Blank line between solutions
```
```
.Q..
...Q
Q...
..Q.

..Q.
Q...
...Q
.Q..
```

