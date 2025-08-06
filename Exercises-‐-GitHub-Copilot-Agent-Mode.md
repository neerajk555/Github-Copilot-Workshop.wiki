Here's a complete set of 10 practice examples for GitHub Copilot Agent Mode, covering Java, .NET (C#), and Python. Each includes:

* The task description (prompt)
* Expected behavior from the agent
* Code solution
* Steps to run it in Visual Studio Code (VS Code)

You can directly use these prompts in Copilot Agent Mode, and they'll guide you through automating and iterating your solutions.
***

✅ Instructions for GitHub Copilot Agent Mode in VS Code
1. Open VS Code and enable GitHub Copilot Agent Mode.
2. Use the prompt in the chat panel.
3. Let the agent generate and set up the code.
4. Follow the run steps above in the integrated terminal.
5. Iterate with the agent if needed: e.g., “Add validation” or “Fix the error”.

***

🐍 PYTHON

1. Create a Flask REST API for a Todo List

**Prompt:**  
Create a Flask REST API with CRUD endpoints to manage a todo list.

**Run Steps:**

bash
```
python -m venv env
source env/bin/activate  # Windows: .\env\Scripts\activate
pip install flask
python app.py
```

2. Build a Command-Line Calculator
Prompt:
Build a Python CLI calculator that supports +, -, *, and / operations.

Run Steps:

bash
```
python calculator.py
```

3. FastAPI Endpoint to Return Server Time
Prompt:
Create a FastAPI app with a /time endpoint returning current server time.

Run Steps:

bash
``
pip install fastapi uvicorn
uvicorn app:app --reload
```

4. Generate a PDF Report from JSON
Prompt:
Create a script that reads data from a JSON file and generates a formatted PDF.

Run Steps:

bash
```
pip install reportlab
python generate_pdf.py
```

☕ JAVA
5. Spring Boot API with a User Registration Endpoint
Prompt:
Create a Spring Boot app with a POST /register endpoint for user data.

Run Steps:

bash
```
./mvnw spring-boot:run
```

6. CLI App to Read and Print CSV Content
Prompt:
Create a Java CLI tool that reads and prints contents of a CSV file.

Run Steps:

bash
```
javac CSVReader.java
java CSVReader
```

7. Swing Login Form with Username and Password
Prompt:
Create a Swing UI for user login with username, password, and a login button.

Run Steps:

bash
```
javac LoginForm.java
java LoginForm
```

💠 .NET / C#
8. ASP.NET Core API with a Products Endpoint
Prompt:
Build a .NET Web API with a GET /products endpoint returning sample data.

Run Steps:

bash
```
dotnet new webapi -n ProductApi
cd ProductApi
dotnet run
```

9. Console App to Calculate Factorial
Prompt:
Create a .NET console app that calculates the factorial of a number.

Run Steps:

bash
```
dotnet new console -n FactorialApp
cd FactorialApp
dotnet run
```

10. WinForms Notepad with Save Button
Prompt:
Create a simple Notepad app in WinForms with a text box and save functionality.

Run Steps:

bash
```
dotnet new winforms -n NotepadApp
cd NotepadApp
dotnet run
```


