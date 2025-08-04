**Languages**: Java & Python  
**Goal**: Master Smart Actions (Next Edit Suggestions) by practicing real-world refactoring, bug fixing, and code quality improvements with GitHub Copilot.

---

## 🧠 Exercise 1: Refactor Duplicate Code (Python)
python
```
def greet_user(name):
    print(f"Hello {name}")
    print("Welcome to the system")

def welcome_guest(name):
    print(f"Hello {name}")
    print("Welcome to the system")
```
🎯 Goal: Let Copilot suggest removing the duplicated logic.

✅ Expected Refactor:

python
```
def print_welcome_message(name):
    print(f"Hello {name}")
    print("Welcome to the system")

def greet_user(name):
    print_welcome_message(name)

def welcome_guest(name):
    print_welcome_message(name)
```
💡 Exercise 2: Bug Fix Suggestion (Java)
java
```
public class Calculator {
    public int divide(int a, int b) {
        return a / b;
    }
}
```
🎯 Goal: Trigger smart action to handle division by zero.

✅ Expected Fix:

java
```
public class Calculator {
    public int divide(int a, int b) {
        if (b == 0) {
            throw new IllegalArgumentException("Cannot divide by zero");
        }
        return a / b;
    }
}
```
🔄 Exercise 3: Loop to Stream Refactor (Java)
java
```
List<String> names = Arrays.asList("Alice", "Bob", "Charlie");
List<String> upper = new ArrayList<>();
for (String name : names) {
    upper.add(name.toUpperCase());
}
```
🎯 Goal: Use Copilot to suggest Java Stream API.

✅ Expected Refactor:

java
```
List<String> upper = names.stream()
                          .map(String::toUpperCase)
                          .collect(Collectors.toList());
```
🚨 Exercise 4: Dead Code Detection (Python)
python
```
def main():
    return
    print("This will never be printed")
```
🎯 Goal: Let Copilot suggest removing unreachable code.

✅ Expected Fix:

python
```
def main():
    return
```
🛠️ Exercise 5: Refactor to Use List Comprehension (Python)
python
```
squares = []
for i in range(10):
    squares.append(i * i)
```
🎯 Goal: Copilot should suggest Pythonic list comprehension.

✅ Expected Refactor:

python
```
squares = [i * i for i in range(10)]
```
🔁 Exercise 6: Simplify If-Else Statement (Java)
java
```
public String getStatus(int code) {
    if (code == 200) {
        return "OK";
    } else {
        return "Error";
    }
}
```
🎯 Goal: Use Copilot to suggest a ternary operator.

✅ Expected Refactor:

java
```
public String getStatus(int code) {
    return code == 200 ? "OK" : "Error";
}
```
🔍 Exercise 7: Improve Variable Naming (Python)
python
```
def calc(a, b):
    return a * b
```
🎯 Goal: Let Copilot suggest more meaningful variable names.

✅ Expected Rename:

python
```
def calculate_area(width, height):
    return width * height
```
⚠️ Exercise 8: Null Safety Suggestion (Java)
java
```
public void printLength(String text) {
    System.out.println(text.length());
}
```
🎯 Goal: Use Copilot to prevent NullPointerException.

✅ Expected Fix:

java
```
public void printLength(String text) {
    if (text != null) {
        System.out.println(text.length());
    } else {
        System.out.println("Text is null");
    }
}
```
🧪 Exercise 9: Suggest Unit Test (Python)
python
```
def is_even(n):
    return n % 2 == 0
```
🎯 Goal: Let Copilot generate a unit test.

✅ Expected Test:

python
```
import unittest

class TestMath(unittest.TestCase):
    def test_is_even(self):
        self.assertTrue(is_even(2))
        self.assertFalse(is_even(3))

if __name__ == "__main__":
    unittest.main()
```
🔄 Exercise 10: Remove Redundant Else After Return (Java)
java
```
public boolean isPositive(int n) {
    if (n > 0) {
        return true;
    } else {
        return false;
    }
}
```
🎯 Goal: Copilot should simplify boolean return logic.

✅ Expected Refactor:

java
```
public boolean isPositive(int n) {
    return n > 0;
}
```
✅ Tips to Practice Smart Actions
Use VS Code + GitHub Copilot or GitHub Copilot Chat.

**Use "Copilot: Show Next Edit Suggestions" via Command Palette or right-click.**

Focus on:

* Removing duplication
* Improving readability
* Ensuring null safety
* Writing cleaner, more idiomatic code

