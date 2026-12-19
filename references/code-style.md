# Code style

The user has to read this code and explain it in an interview. Every choice favours the reader over the writer.

## Names and structure

- Use plain names: `student`, `session`, `total`. No abbreviations the brief doesn't use.
- Prefer the four-line version to the one-liner. Write explicit `for` loops and `if` blocks.
- No nested comprehensions, lambdas, chained ternaries, clever one-liners, metaclasses or decorator magic.
- Keep business rules in one module, so the user can find every rule in one place.
- Keep functions small, each doing one thing.
- Use the standard library before adding a dependency.

```python
# Avoid
names = [s["name"] for s in students if s["active"] and s["grade"] > 8]

# Write
names = []
for student in students:
    if student["active"] and student["grade"] > 8:
        names.append(student["name"])
```

## Docstrings and comments

These apply in every language (Go doc comments, JSDoc, and so on).

- No module docstring. At most one plain line at the top saying what the file does, and never how to run it.
- A function docstring is one human line saying what the function does. Skip it when the name already says that.
- Comments explain why, not what. Use few of them.

## Tests

- Test behaviour and the edge cases from the brief and the trap list. Never write a test that only checks the code runs or imports.
- Name each test after the trap it covers: `test_parent_cannot_see_other_family`.
- If the tests are graded, write one focused test per trap and no filler.
- Run the tests before every commit.
