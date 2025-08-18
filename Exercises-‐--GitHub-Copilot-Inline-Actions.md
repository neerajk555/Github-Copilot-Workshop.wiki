
## 🔹 Exercise 1: Refactor a loop into a list comprehension
**Starter code:**
```python
squares = []
for i in range(10):
    squares.append(i * i)
```
👉 Inline Action: "Convert this loop into a list comprehension"

---

## 🔹 Exercise 2: Optimize string concatenation
**Starter code:**
```python
result = ""
for word in ["hello", "world", "copilot"]:
    result += word + " "
```
👉 Inline Action: "Optimize string concatenation using join()"

---

## 🔹 Exercise 3: Add error handling
**Starter code:**
```python
import json

with open("data.json") as f:
    data = json.load(f)
```
👉 Inline Action: "Add error handling for FileNotFoundError and JSONDecodeError"

---

## 🔹 Exercise 4: Replace recursion with iteration
**Starter code:**
```python
def factorial(n: int) -> int:
    if n == 0:
        return 1
    return n * factorial(n - 1)
```
👉 Inline Action: "Rewrite this recursively defined function as an iterative version"

---

## 🔹 Exercise 5: Add type hints
**Starter code:**
```python
def add(a, b):
    return a + b
```
👉 Inline Action: "Add Python type hints"

---

## 🔹 Exercise 6: Simplify conditional logic
**Starter code:**
```python
if x > 10:
    result = "big"
else:
    result = "small"
```
👉 Inline Action: "Simplify this using a ternary expression"

---

## 🔹 Exercise 7: Replace manual search with built-in
**Starter code:**
```python
found = False
for item in items:
    if item == target:
        found = True
        break
```
👉 Inline Action: "Use Python’s in keyword instead of manual search"

---

## 🔹 Exercise 8: Add logging
**Starter code:**
```python
def process_data(data: list[int]) -> list[int]:
    return [x * 2 for x in data]
```
👉 Inline Action: "Add logging to show when the function starts and ends"

---

## 🔹 Exercise 9: Explain code
**Starter code:**
```python
numbers = [x for x in range(20) if x % 2 == 0]
```
👉 Inline Action: "Explain what this code does" (Copilot should insert a comment)

---

## 🔹 Exercise 10: Convert synchronous to async
**Starter code:**
```python
import requests

def fetch_url(url: str) -> str:
    response = requests.get(url)
    return response.text
```
👉 Inline Action: "Convert this to an