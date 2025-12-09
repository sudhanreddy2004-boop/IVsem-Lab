```python
def is_safe(board, row, col):
    for i in range(col):
        if board[i] == row or abs(board[i] - row) == abs(i - col):
            return False
    return True


def solve(col, board):
    if col == 8:
        # ⭐ PRINT USING STARS INSTEAD OF LIST
        for r in range(8):
            for c in range(8):
                if board[c] == r:
                    print("*", end=" ")
                else:
                    print("-", end=" ")
            print()
        return True

    for row in range(8):
        if is_safe(board, row, col):
            board[col] = row
            if solve(col + 1, board):   # recursive
                return True
            board[col] = -1            # backtrack

    return False
```

sample output:
```
- * - - - - - -
- - - - * - - -
- - - - - - * -
- - - - - * - -
- - * - - - - -
* - - - - - - -
- - - * - - - -
- - - - - - - *
```


# ---- MAIN ----
board = [-1] * 8
solve(0, board)
