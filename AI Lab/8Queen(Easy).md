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