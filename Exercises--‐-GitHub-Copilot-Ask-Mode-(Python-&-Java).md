
# GitHub Copilot Ask Mode - Practice Exercises (Python & Java)

> **Objective**: Practice using [GitHub Copilot's Ask Mode](https://docs.github.com/en/copilot/using-github-copilot/copilot-chat/copilot-chat-in-your-ide#asking-questions-about-code) to generate, understand, and modify code with AI assistance.

---

## ✅ Exercise 1: Hello World Formatter

**Goal**: Write a program that prints "Hello, World!" in a stylized format (border, indentation, etc.)

### 🔹 Python
```
def print_hello():
    print("="*20)
    print("   Hello, World!   ")
    print("="*20)

print_hello()
```
🔸 Java
java
```
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("====================");
        System.out.println("   Hello, World!   ");
        System.out.println("====================");
    }
}
```
Ask Mode Use:
💬 “How can I make this output look more like a box in the terminal?”

✅ Exercise 2: Sum of Digits
Goal: Write a function that takes an integer and returns the sum of its digits.

🔹 Python
python
```
def sum_of_digits(n):
    return sum(int(d) for d in str(abs(n)))

print(sum_of_digits(1234))  # 10
```
🔸 Java
java
```
public class DigitSum {
    public static int sumOfDigits(int n) {
        n = Math.abs(n);
        int sum = 0;
        while (n != 0) {
            sum += n % 10;
            n /= 10;
        }
        return sum;
    }

    public static void main(String[] args) {
        System.out.println(sumOfDigits(1234)); // 10
    }
}
```
Ask Mode Use:
💬 “What is the time complexity of this function?”

✅ Exercise 3: Palindrome Checker
Goal: Check if a string is a palindrome.

🔹 Python
python
```
def is_palindrome(s):
    return s == s[::-1]

print(is_palindrome("radar"))  # True
```
🔸 Java
java

```
public class Palindrome {
    public static boolean isPalindrome(String s) {
        return s.equals(new StringBuilder(s).reverse().toString());
    }

    public static void main(String[] args) {
        System.out.println(isPalindrome("radar")); // true
    }
}
```
Ask Mode Use:
💬 “Can you explain what s[::-1] is doing in Python?”

✅ Exercise 4: Factorial (Recursion)
Goal: Implement recursive factorial.

🔹 Python
python
```
def factorial(n):
    if n == 0: return 1
    return n * factorial(n - 1)

print(factorial(5))  # 120
```
🔸 Java
java
```
public class Factorial {
    public static int factorial(int n) {
        if (n == 0) return 1;
        return n * factorial(n - 1);
    }

    public static void main(String[] args) {
        System.out.println(factorial(5)); // 120
    }
}
```
Ask Mode Use:
💬 “How do I convert this recursive function to iterative?”

✅ Exercise 5: Fibonacci (Memoization)
Goal: Use memoization to speed up recursive Fibonacci.

🔹 Python
python
```
from functools import lru_cache

@lru_cache(maxsize=None)
def fib(n):
    if n < 2: return n
    return fib(n-1) + fib(n-2)

print(fib(30))
```
🔸 Java
java

```
import java.util.HashMap;

public class Fibonacci {
    static HashMap<Integer, Integer> memo = new HashMap<>();

    public static int fib(int n) {
        if (n < 2) return n;
        if (!memo.containsKey(n))
            memo.put(n, fib(n - 1) + fib(n - 2));
        return memo.get(n);
    }

    public static void main(String[] args) {
        System.out.println(fib(30));
    }
}
```
Ask Mode Use:
💬 “Can you optimize this recursive function with memoization?”

✅ Exercise 6: Sorting an Array
Goal: Sort an array of integers using a built-in sort.

🔹 Python
python
```
arr = [5, 2, 9, 1]
arr.sort()
print(arr)
```

🔸 Java
java
```
import java.util.Arrays;

public class SortArray {
    public static void main(String[] args) {
        int[] arr = {5, 2, 9, 1};
        Arrays.sort(arr);
        System.out.println(Arrays.toString(arr));
    }
}
```
Ask Mode Use:
💬 “What sorting algorithm does Arrays.sort() use?”

✅ Exercise 7: Prime Checker
Goal: Check if a number is prime.

🔹 Python
python
```
def is_prime(n):
    if n <= 1: return False
    for i in range(2, int(n**0.5)+1):
        if n % i == 0:
            return False
    return True
```
🔸 Java
java

```
public class PrimeCheck {
    public static boolean isPrime(int n) {
        if (n <= 1) return false;
        for (int i = 2; i <= Math.sqrt(n); i++)
            if (n % i == 0) return false;
        return true;
    }
}
```
Ask Mode Use:
💬 “Why do we check up to the square root when testing primes?”

✅ Exercise 8: File I/O (Read + Write)
Goal: Write to and read from a file.

🔹 Python
```
Edit
with open("demo.txt", "w") as f:
    f.write("Hello, file!")

with open("demo.txt", "r") as f:
    print(f.read())
```
🔸 Java
java
```
import java.io.*;

public class FileDemo {
    public static void main(String[] args) throws IOException {
        FileWriter writer = new FileWriter("demo.txt");
        writer.write("Hello, file!");
        writer.close();

        BufferedReader reader = new BufferedReader(new FileReader("demo.txt"));
        System.out.println(reader.readLine());
        reader.close();
    }
}
```
Ask Mode Use:
💬 “How can I make sure file operations are safe and use try-with-resources in Java?”

✅ Exercise 9: Reverse Words in a Sentence
Goal: Reverse words, not characters, in a sentence.

🔹 Python
python
```
def reverse_words(s):
    return ' '.join(reversed(s.split()))

print(reverse_words("hello world"))  # "world hello"
```
🔸 Java
java

```
public class ReverseWords {
    public static String reverseWords(String sentence) {
        String[] words = sentence.split(" ");
        StringBuilder result = new StringBuilder();
        for (int i = words.length - 1; i >= 0; i--)
            result.append(words[i]).append(" ");
        return result.toString().trim();
    }
}
```
Ask Mode Use:
💬 “What are the edge cases for reversing words in a string?”

✅ Exercise 10: Basic OOP - Class with Method
Goal: Create a class Person with name and age, and a greet method.

🔹 Python
python
```
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def greet(self):
        return f"Hello, I'm {self.name} and I'm {self.age} years old."

p = Person("Alice", 30)
print(p.greet())
```
🔸 Java
java
```
public class Person {
    String name;
    int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public String greet() {
        return "Hello, I'm " + name + " and I'm " + age + " years old.";
    }

    public static void main(String[] args) {
        Person p = new Person("Alice", 30);
        System.out.println(p.greet());
    }
}
```
Ask Mode Use:
💬 “How do I add a toString method or override equals for this class?”