# 🧠 GitHub Copilot Inline Code Action – Practice Exercises (Python & Java)

Practice 10 real-world exercises to understand how GitHub Copilot provides **inline code suggestions**. These examples work well when you use **descriptive comments** or start typing function signatures.

---

## ✅ Setup

Make sure you have:

- GitHub Copilot extension installed in **VS Code** or **JetBrains IDE**
- A file open with **`.py`** or **`.java`** extension
- Copilot is enabled in the editor
- Type comments or partial code, and Copilot will suggest inline completions (press `Tab` to accept)

---

## 🐍 Exercises 1–5: Python

### 1. Recursive Fibonacci Function

python
```
# Write a recursive function to calculate Fibonacci numbers
def fibonacci(n):
```
💡 Copilot Suggestion
python
```
    if n <= 1:
        return n
    return fibonacci(n-1) + fibonacci(n-2)
```
✅ Explanation
Recognizes recursion from the function name and gives a classic implementation.

2. Sum of Even Numbers in List
python
```
# Return sum of even numbers from a list
def sum_even(nums):
```
💡 Copilot Suggestion
python
```
    return sum(x for x in nums if x % 2 == 0)
```
✅ Explanation
Uses generator expression to filter and sum even values inline.

3. Check if String is Palindrome
python
```
# Check if a string is a palindrome
def is_palindrome(s):
```
💡 Copilot Suggestion
python
```
    return s == s[::-1]
```
✅ Explanation
Uses slicing to compare the string with its reverse.

4. Merge Two Dictionaries
python
```
# Merge two dictionaries into one
def merge_dicts(a, b):
```
💡 Copilot Suggestion
python
```
    return {**a, **b}
```
✅ Explanation
Inline syntax to merge dictionaries in Python 3.5+.

5. Count Words in a File
python
```
# Read a file and return the number of words
def count_words(filename):
```
💡 Copilot Suggestion
python
```
    with open(filename, 'r') as f:
        return len(f.read().split())
```
✅ Explanation
Efficiently opens the file and counts split words.

☕ Exercises 6–10: Java
6. Reverse a String
java
```
// Reverse a string
public static String reverse(String s) {
```
💡 Copilot Suggestion
java
```
    return new StringBuilder(s).reverse().toString();
```
✅ Explanation
Uses StringBuilder's built-in reverse() method.

7. Check if Number is Prime
java
```
// Check if a number is prime
public static boolean isPrime(int n) {
```
💡 Copilot Suggestion
java
```
    if (n <= 1) return false;
    for (int i = 2; i <= Math.sqrt(n); i++) {
        if (n % i == 0) return false;
    }
    return true;
```
✅ Explanation
Optimized loop with square root check to reduce iterations.

8. Find Maximum in an Array
java
```
// Return the maximum element in an array
public static int findMax(int[] arr) {
```
💡 Copilot Suggestion
java
```
    int max = arr[0];
    for (int i = 1; i < arr.length; i++) {
        if (arr[i] > max) max = arr[i];
    }
    return max;
```
✅ Explanation
Standard loop to find max using comparison.

9. Count Vowels in a String
java
```
// Count number of vowels in a string
public static int countVowels(String s) {
```
💡 Copilot Suggestion
java
```
    int count = 0;
    for (char c : s.toLowerCase().toCharArray()) {
        if ("aeiou".indexOf(c) != -1) count++;
    }
    return count;
```
✅ Explanation
Checks presence of vowels using indexOf.

10. Sort an Integer Array
java
```
// Sort an array of integers
public static void sortArray(int[] arr) {
```
💡 Copilot Suggestion
java
```
    Arrays.sort(arr);
```
✅ Explanation
Uses Java's built-in sort method.

💡 Tips to Improve Inline Suggestions
Start with clear, descriptive comments

Try partial expressions, like:

Python: for i in range(

Java: for (int i = 0;

Accept suggestions using Tab or Enter

Add more context above your code to refine results

📁 Optional: Build a Practice Workspace
Create a copilot-practice repo with:

```
copilot-practice/
├── python/
│   └── exercises.py
├── java/
│   └── Exercises.java
└── README.md

```
Fill each file with these examples and play with Copilot to modify or extend the code.