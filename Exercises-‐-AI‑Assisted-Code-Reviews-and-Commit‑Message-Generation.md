# AI‑Assisted Code Reviews and Commit‑Message Generation: Practice Exercises

This set of exercises focuses on understanding and applying AI in automating code reviews and generating meaningful commit messages. Each exercise is followed by a detailed solution and explanation.

---

## Exercise 1: Spot the Issue

### Problem
Given the following code snippet, identify a potential issue that an AI-assisted code review tool might flag:

python
```
def divide(a, b):
    return a / b
```
Solution
Issue Identified: Division by zero risk.

Explanation: An AI-powered code review tool would likely flag the absence of a check to ensure that b is not zero, which would lead to a ZeroDivisionError.

Exercise 2: Suggesting Improvements
Problem
An AI model suggests replacing the loop below with a list comprehension. Explain why.

python
```
result = []
for x in range(10):
    result.append(x * 2)
```
Solution
Improved Version:

python
```
result = [x * 2 for x in range(10)]
```
Explanation: List comprehensions are more concise and generally more performant. AI models trained on clean code practices suggest such changes to improve readability and efficiency.

Exercise 3: Generate a Commit Message
Problem
You refactor the following function:

Before:

python
```
def get_data():
    data = open("file.txt").read()
    return data
```
After:

python
```
def get_data():
    with open("file.txt") as file:
        return file.read()
```
Generate a commit message that an AI tool might produce.

Solution
**Commit Message:**

rust
```
Refactor file reading in get_data to use 'with' statement for better resource management
```
Explanation: The AI recognizes the improved pattern using a context manager (with) to safely handle file operations.

Exercise 4: Language Clarity
Problem
Which of the following commit messages is clearer for a team?

A. fix bug

B. Fix IndexError in data processing when input list is empty

Solution
Answer: B

Explanation: AI-assisted tools are trained to prefer clear, descriptive commit messages (like B) that convey what was fixed and under what condition.

Exercise 5: Style Enforcement
Problem
The following code is flagged by the AI model. What's the issue?

python
```
def myFunction():
  print("Hello World")
```
Solution
Issue: Style violation – inconsistent indentation and function naming.

Fixed Version:

python
```
def my_function():
    print("Hello World")
```
Explanation: AI models often enforce PEP8 style guidelines: snake_case for function names and 4-space indentation.

Exercise 6: AI Commit Suggestion
Problem
You add error handling to an API call. Write an AI-suggested commit message.

Code Change:

python
```
try:
    response = requests.get(url)
    data = response.json()
except requests.exceptions.RequestException as e:
    log.error(f"API request failed: {e}")
```
Solution
Commit Message:

vbnet
```
Add error handling for API requests to prevent crashes on network failure
```
Explanation: The AI captures the high-level intent of making the code more robust.

Exercise 7: Detect Dead Code
Problem
An AI tool suggests removing the following function. Why?

python
```
def unused_helper():
    pass
```
Solution
Reason: Dead code – the function is never used or called.

Explanation: AI code reviewers can analyze the codebase for unused or redundant code and suggest cleanup to reduce clutter.

Exercise 8: Overly Generic Commit Message
Problem
Why might an AI reject the commit message: update code?

Solution
Reason: Too vague.

Explanation: AI tools aim for specificity and clarity. A better message would be something like:
Update login logic to support token expiration

Exercise 9: AI Suggests Test Coverage
Problem
You add a new function:

python
```
def calculate_tax(amount, rate):
    return amount * rate
```
The AI tool suggests you add something. What is it?

Solution
Suggestion: Add unit tests for calculate_tax.

Explanation: AI code review tools often detect new or changed functions and recommend writing tests to ensure correctness and maintainability.

Exercise 10: Poor vs Good Commit Messages
Problem
Which commit message is more appropriate?

``A. Changed stuff``

``B. Fix bug in email parser causing incorrect domain extraction``

Solution
Answer: B

Explanation: AI-generated commit messages focus on clarity, context, and specificity, which helps in future debugging and collaboration.

***

Summary
AI-assisted tools can significantly improve the quality of code reviews and commit messages by:

* Detecting bugs and style violations
* Encouraging best practices
* Generating meaningful and context-aware commit messages
* Promoting test coverage and documentation
* These exercises provide foundational practice for integrating AI feedback into your development workflow.