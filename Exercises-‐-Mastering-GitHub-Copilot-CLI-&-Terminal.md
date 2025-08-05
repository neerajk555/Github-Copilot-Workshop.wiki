# Mastering GitHub Copilot CLI & Terminal

Welcome to your hands-on GitHub Copilot CLI and Terminal mastery journey! These exercises help you practice writing code, using GitHub Copilot CLI, and navigating your terminal with confidence. We'll use both **Java** and **Python**, giving you language flexibility and deeper understanding.

---

## 📋 Prerequisites

Before starting these exercises, ensure you have:

- ✅ GitHub Copilot CLI installed: `gh extension install github/copilot-cli`
- ✅ GitHub authentication completed: `gh auth login`
- ✅ Java installed and configured: `java -version`
- ✅ Python installed and accessible: `python3 --version`
- ✅ Basic familiarity with terminal commands
- ✅ Understanding of `gh copilot suggest`, `gh copilot explain`, and Git commandsitHub Copilot CLI & Terminal  
### 10 Practice Exercises using Java and Python

Welcome to your hands-on GitHub Copilot CLI and Terminal mastery journey! These exercises help you practice writing code, using GitHub Copilot CLI, and navigating your terminal with confidence. We’ll use both **Java** and **Python**, giving you language flexibility and deeper understanding.

---

## Prerequisites

- GitHub Copilot CLI installed (`gh extension install github/copilot-cli`)
- `gh auth login` completed
- Java and Python installed (`java -version`, `python3 --version`)
- Familiarity with `gh copilot suggest`, `gh copilot explain`, and basic Git terminal commands

---

## ✅ Exercise 1: Reverse a String (Python)

**🎯 Objective**: Use GitHub Copilot CLI to generate a function that reverses a string.

### Steps:

1. **Create a file:**
   ```bash
   touch reverse_string.py
   ```

2. **Open file in editor:**
   ```bash
   nano reverse_string.py
   # or
   code reverse_string.py
   ```

3. **Ask Copilot CLI:**
   ```bash
   gh copilot suggest -t "Write a Python function that reverses a string"
   ```

4. **Save and run:**
   ```bash
   python3 reverse_string.py
   ```

### 💡 Copilot Suggestion Output:
```python
def reverse_string(s):
    return s[::-1]

print(reverse_string("hello"))
```

### 📤 Expected Output:
```
olleh
```

### 🔍 Explanation:
Slicing with `[::-1]` reverses the string by stepping backwards through each character.

---

## ✅ Exercise 2: Check Palindrome (Java)

**🎯 Objective**: Create a method that checks if a string is a palindrome.

### Steps:

1. **Create file:**
   ```bash
   touch PalindromeChecker.java
   ```

2. **Ask Copilot CLI:**
   ```bash
   gh copilot suggest -t "Java method to check if a string is a palindrome"
   ```

### 💡 Copilot Suggestion:
```java
public class PalindromeChecker {
    public static boolean isPalindrome(String str) {
        String reversed = new StringBuilder(str).reverse().toString();
        return str.equals(reversed);
    }

    public static void main(String[] args) {
        System.out.println(isPalindrome("madam"));
    }
}
```

### 🏃‍♂️ Compile and Run:
```bash
javac PalindromeChecker.java
java PalindromeChecker
```

### 📤 Expected Output:
```
true
```

### 🔍 Explanation:
Uses `StringBuilder` to reverse the string and `equals()` method to compare with the original.

---

## ✅ Exercise 3: Count Words in a Sentence (Python)

**🎯 Objective**: Write a Python function to count the number of words in a sentence.

### Copilot Command:
```bash
gh copilot suggest -t "Python function to count words in a sentence"
```

### 💡 Solution:
```python
def count_words(sentence):
    return len(sentence.split())

print(count_words("This is a test sentence."))
```

### 📤 Expected Output:
```
5
```

### 🔍 Explanation:
The `split()` method breaks the sentence into a list of words, and `len()` counts the elements.

---

## ✅ Exercise 4: Sum of Digits (Java)

**🎯 Objective**: Sum all digits in a number using Java.

### 💡 Copilot Suggestion:
```java
public class DigitSum {
    public static int sumDigits(int number) {
        int sum = 0;
        while (number != 0) {
            sum += number % 10;
            number /= 10;
        }
        return sum;
    }

    public static void main(String[] args) {
        System.out.println(sumDigits(12345));
    }
}
```

### 🏃‍♂️ Compile and Run:
```bash
javac DigitSum.java
java DigitSum
```

### 📤 Expected Output:
```
15
```

### 🔍 Explanation:
Uses modulo operator (`%`) to extract the last digit and integer division (`/`) to remove it, repeating until all digits are processed.

---

## ✅ Exercise 5: Prime Number Checker (Python)

**🎯 Objective**: Use Copilot to write a prime checker function.

### Command:
```bash
gh copilot suggest -t "Python function to check if a number is prime"
```

### 💡 Solution:
```python
def is_prime(n):
    if n <= 1:
        return False
    for i in range(2, int(n**0.5) + 1):
        if n % i == 0:
            return False
    return True

print(is_prime(17))
```

### 📤 Expected Output:
```
True
```

### 🔍 Explanation:
Checks divisibility only up to the square root of `n` for efficiency, as factors beyond this would have corresponding factors below the square root.
---

## ✅ Exercise 6: Fibonacci Generator (Java)

**🎯 Objective**: Generate the first N Fibonacci numbers.

### 💡 Copilot Suggestion:
```java
public class Fibonacci {
    public static void printFibonacci(int n) {
        int a = 0, b = 1;
        for (int i = 0; i < n; i++) {
            System.out.print(a + " ");
            int next = a + b;
            a = b;
            b = next;
        }
    }

    public static void main(String[] args) {
        printFibonacci(10);
    }
}
```

### 🏃‍♂️ Compile and Run:
```bash
javac Fibonacci.java
java Fibonacci
```

### 📤 Expected Output:
```
0 1 1 2 3 5 8 13 21 34
```

### 🔍 Explanation:
Uses iterative approach with two variables to track the last two Fibonacci numbers, calculating the next one in sequence.
---

## ✅ Exercise 7: Read File & Print Lines (Python)

**🎯 Objective**: Open and read a file line by line.

### Terminal Setup:
```bash
echo -e "Hello\nWorld" > sample.txt
touch read_file.py
```

### 💡 Copilot Suggestion:
```python
def read_file(filename):
    with open(filename, 'r') as file:
        for line in file:
            print(line.strip())

read_file("sample.txt")
```

### 🏃‍♂️ Run:
```bash
python3 read_file.py
```

### 📤 Expected Output:
```
Hello
World
```

### 🔍 Explanation:
Uses context manager (`with`) for safe file handling and `strip()` to remove newline characters.
---

## ✅ Exercise 8: Factorial Recursion (Java)

**🎯 Objective**: Use recursion to find the factorial of a number.

### 💡 Copilot Suggestion:
```java
public class Factorial {
    public static int factorial(int n) {
        if (n <= 1) return 1;
        return n * factorial(n - 1);
    }

    public static void main(String[] args) {
        System.out.println(factorial(5));
    }
}
```

### 🏃‍♂️ Compile and Run:
```bash
javac Factorial.java
java Factorial
```

### 📤 Expected Output:
```
120
```

### 🔍 Explanation:
Recursive function with base case (`n <= 1`) and recursive case that multiplies `n` by factorial of `n-1`.
---

## ✅ Exercise 9: JSON to Dict Converter (Python)

**🎯 Objective**: Load a JSON string into a Python dictionary.

### Copilot CLI:
```bash
gh copilot suggest -t "Python function to convert JSON string to dictionary"
```

### 💡 Solution:
```python
import json

def json_to_dict(json_str):
    return json.loads(json_str)

print(json_to_dict('{"name": "Alice", "age": 30}'))
```

### 📤 Expected Output:
```
{'name': 'Alice', 'age': 30}
```

### 🔍 Explanation:
Uses the built-in `json` module and `loads()` method to parse JSON string into Python dictionary.
---

## ✅ Exercise 10: Command Line Arguments (Java)

**🎯 Objective**: Accept and print command-line arguments in Java.

### Copilot CLI:
```bash
gh copilot suggest -t "Java program to print command-line arguments"
```

### 💡 Solution:
```java
public class ArgsPrinter {
    public static void main(String[] args) {
        for (String arg : args) {
            System.out.println(arg);
        }
    }
}
```

### 🏃‍♂️ Terminal Execution:
```bash
javac ArgsPrinter.java
java ArgsPrinter Hello World
```

### 📤 Expected Output:
```
Hello
World
```

### 🔍 Explanation:
Uses enhanced for-loop to iterate through the `args` array passed to the `main` method.
---

## 🚀 Final Tips and Best Practices

### 💡 Essential Commands:
- **Generate code**: `gh copilot suggest -t "describe your task"`
- **Understand code**: `gh copilot explain "paste your code here"`
- **Make scripts executable**: `chmod +x script_name.sh`
- **Always test**: Run and verify Copilot suggestions before using in production

### 🔧 Advanced Tips:
- **Use specific descriptions** when asking Copilot for suggestions
- **Combine multiple small functions** rather than asking for complex solutions
- **Review and understand** each suggestion before implementing
- **Practice regularly** to improve your prompting skills

### 🛡️ Safety Reminders:
- **Always review** generated code for correctness
- **Test thoroughly** before deploying to production
- **Understand** what the code does, don't just copy-paste
- **Keep learning** - use Copilot as a learning tool, not a replacement for understanding

### 📚 Next Steps:
1. Try modifying these exercises with different requirements
2. Combine multiple exercises into larger projects
3. Explore Copilot CLI with other programming languages
4. Practice using Copilot for debugging and optimization tasks

*Remember: GitHub Copilot CLI is a powerful tool to enhance your productivity, but the best results come from combining AI assistance with your programming knowledge and critical thinking.*