### 1. **Basic Function Annotation**
Write a Python function that adds two numbers. Annotate the function with a docstring explaining its purpose.

```python
def add_numbers(a: int, b: int) -> int:
    """
    Adds two integers and returns the result.
    """
    return a + b

# Example usage:
print(add_numbers(3, 5))  # Output: 8
```

---

### 2. **Class with Methods**
Create a `Calculator` class with methods for addition, subtraction, multiplication, and division. Add docstrings to each method.

```python
class Calculator:
    """Simple calculator class."""

    def add(self, x, y):
        """Return the sum of x and y."""
        return x + y

    def subtract(self, x, y):
        """Return the difference of x and y."""
        return x - y

    def multiply(self, x, y):
        """Return the product of x and y."""
        return x * y

    def divide(self, x, y):
        """Return the quotient of x and y."""
        if y == 0:
            raise ValueError("Cannot divide by zero.")
        return x / y

# Example usage:
calc = Calculator()
print(calc.add(2, 3))       # Output: 5
print(calc.divide(10, 2))   # Output: 5.0
```

---

### 3. **Contextual Variable Naming**
Write a function that takes a list of numbers and returns their average. Use descriptive variable names and comments.

```python
def calculate_average(numbers):
    """
    Calculate the average of a list of numbers.
    """
    total_sum = sum(numbers)
    count = len(numbers)
    if count == 0:
        return 0
    average = total_sum / count
    return average

# Example usage:
print(calculate_average([1, 2, 3, 4, 5]))  # Output: 3.0
```

---

### 4. **Multi-step Data Processing**
Implement a function that reads a text file, counts the frequency of each word, and returns the top 5 most common words.

```python
from collections import Counter

def top_5_words(filename):
    """
    Reads a text file and returns the top 5 most common words.
    """
    with open(filename, 'r') as file:
        text = file.read().lower()
        words = text.split()
        word_counts = Counter(words)
        return word_counts.most_common(5)

# Example usage:
# print(top_5_words('sample.txt'))
```

---

### 5. **Error Handling**
Write a function that divides two numbers and handles division by zero with a custom error message.

```python
def safe_divide(a, b):
    """
    Divides a by b, returns a custom error message if b is zero.
    """
    try:
        return a / b
    except ZeroDivisionError:
        return "Error: Cannot divide by zero."

# Example usage:
print(safe_divide(10, 0))  # Output: Error: Cannot divide by zero.
```

---

### 6. **Unit Test Creation**
Write unit tests for a function that reverses a string. Use Python’s `unittest` framework.

```python
import unittest

def reverse_string(s):
    """Reverses the input string."""
    return s[::-1]

class TestReverseString(unittest.TestCase):
    def test_reverse(self):
        self.assertEqual(reverse_string("hello"), "olleh")
        self.assertEqual(reverse_string(""), "")
        self.assertEqual(reverse_string("a"), "a")

if __name__ == "__main__":
    unittest.main()
```

---

### 7. **API Request Example**
Create a function that fetches JSON data from a public API and prints the result.

```python
import requests

def fetch_todo():
    """
    Fetches a TODO item from a public API and prints the result.
    """
    response = requests.get("https://jsonplaceholder.typicode.com/todos/1")
    if response.status_code == 200:
        print(response.json())
    else:
        print("Failed to fetch data.")

# Example usage:
# fetch_todo()
```

---

### 8. **List Comprehension Practice**
Write a function that takes a list of numbers and returns a new list containing only the even numbers, using list comprehension.

```python
def filter_even_numbers(numbers):
    """
    Returns a list of even numbers from the input list.
    """
    return [num for num in numbers if num % 2 == 0]

# Example usage:
print(filter_even_numbers([1, 2, 3, 4, 5, 6]))  # Output: [2, 4, 6]
```

---

### 9. **Decorator Usage**
Implement a decorator that logs the execution time of a function.

```python
import time

def log_execution_time(func):
    """
    Decorator that logs the execution time of a function.
    """
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"Execution time: {end - start:.4f} seconds")
        return result
    return wrapper

@log_execution_time
def slow_function():
    time.sleep(1)
    return "Done"

# Example usage:
# slow_function()
```

---

### 10. **Contextual Refactoring**
Refactor a function that uses global variables to instead use function arguments and return values. Add comments explaining the changes.

```python
# Before refactoring (using global variable)
total = 0

def add_to_total(value):
    global total
    total += value

# After refactoring (no global variable)
def add_to_total_refactored(current_total, value):
    """
    Adds value to current_total and returns the new total.
    """
    return current_total + value

# Example usage:
total = 0
total = add_to_total_refactored(total, 5)