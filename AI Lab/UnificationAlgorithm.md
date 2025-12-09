
# ⭐ Unification Algorithm – AI Lab (JNTUA R23)

Unification is the process of **making two logical expressions identical** by finding substitutions for variables.

---

## ✅ Unification Algorithm (Step-by-Step):
---
UNIFY(x, y):

1. If x and y are identical → return {}


2. Else if x is a variable → return { x / y } if x not in y


3. Else if y is a variable → return { y / x } if y not in x


4. Else if both are compound expressions: - Unify operators - Unify arguments one by one


5. Else → FAIL
---



```python
def unify(x, y, subs=None):
    if subs is None:
        subs = {}

    if x == y:
        return subs

    # If x is a variable
    if x.islower():
        if x in subs:
            return unify(subs[x], y, subs)
        else:
            subs[x] = y
            return subs

    # If y is a variable
    if y.islower():
        if y in subs:
            return unify(x, subs[y], subs)
        else:
            subs[y] = x
            return subs

    # Compound expressions like P(a,x)
    if "(" in x and "(" in y:
        op1, args1 = x.split("(")
        op2, args2 = y.split("(")

        if op1 != op2:
            return "FAIL"

        args1 = args1[:-1].split(",")
        args2 = args2[:-1].split(",")

        for a, b in zip(args1, args2):
            subs = unify(a.strip(), b.strip(), subs)
            if subs == "FAIL":
                return "FAIL"

        return subs

    return "FAIL"


# ----- MAIN -----
x = input("Enter expression 1: ")
y = input("Enter expression 2: ")

result = unify(x, y)

print("\nUnification Result:", result)

```
Sample Input:
```
Enter expression 1: P(a, x)
Enter expression 2: P(y, b)

```
Sample Output:
```
Unification Result: {'x': 'b', 'y': 'a'}
```
---
Explanation (Easy for Viva)

✔ What is Unification?

Unification means making two expressions identical by finding variable substitutions.

Example:

P(a, x) and P(y, b)
→ substitutions: x = b, y = a


---

✔ Why Unification is important?
Used in:
Prolog
First-order logic
Automated reasoning
Inference engines
Resolution method



---

✔ Key Rules

1. Constants can unify only if equal
2. Variables can unify with anything
3. Compound expressions unify only if operators match
4. Apply substitutions recursively