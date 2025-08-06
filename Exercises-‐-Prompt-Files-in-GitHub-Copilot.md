Below are 10 practice examples (with questions and solutions) to help you practice using Prompt Files in GitHub Copilot, targeting Java, .NET (C#), and Python. Each example includes a use case and the structure of a .md prompt file you’d store in .github/prompts.

✅ Format
Each practice includes:

Title: Name of the prompt file (e.g., java_rest_api.md)
Question/Task: What you're trying to achieve
Solution (Prompt File Content): What should go inside the .md file
***

🔟 Practice Examples
1. Java REST API Endpoint
Task: Create a prompt that generates a basic Java REST API endpoint using Spring Boot.

Filename: java_rest_api.md

md
```
# Java REST API Endpoint

Create a Java REST API using Spring Boot. Requirements:
- A GET endpoint at `/hello` that returns "Hello, World!"
- Include necessary annotations (@RestController, @GetMapping)
- Include proper import statements
```

2. C# .NET Web API Controller
Task: Write a prompt to generate a simple C# Web API controller.

Filename: dotnet_webapi_controller.md

md
```
# C# .NET Web API Controller

Create a C# ASP.NET Core Web API controller named `ProductsController`. Requirements:
- A GET method called `GetAllProducts` that returns a list of sample products
- Use `[ApiController]` and `[Route("api/[controller]")]`
- Include using statements and a sample Product class
```

3. Python Flask Auth API
Task: Prompt for a Flask app with basic user authentication.

Filename: python_flask_auth.md

md
```
# Python Flask Auth API

Create a Flask REST API for user authentication. Include:
- `/login` route for POST
- Accepts `username` and `password`
- Returns success message and dummy token
- Include Flask-JWT-Extended or mock token logic
```

4. Java Unit Tests with JUnit
Task: Prompt to create unit tests for a given Java class using JUnit 5.

Filename: java_unit_tests.md

md
```
# Java Unit Tests with JUnit

Write JUnit 5 unit tests for a Java class named `Calculator` that includes:
- add(int a, int b)
- subtract(int a, int b)

Tests must:
- Use assertions
- Cover normal and edge cases
```

5. C# Model Validation with Data Annotations
Task: Prompt for creating a model with data validation.

Filename: dotnet_model_validation.md

md
```
# C# Model with Data Annotations

Create a C# model class `User` with the following properties:
- `Email` (required, must be a valid email)
- `Password` (required, min length 6)
- `Age` (optional, must be >= 18 if provided)

Use System.ComponentModel.DataAnnotations
```

6. Python PyTest for Edge Cases
Task: Create a prompt to generate PyTest unit tests that handle edge cases.

Filename: python_pytest_edgecases.md

md
```
# Python PyTest Unit Tests

Generate unit tests using PyTest for a function `divide(a, b)` that returns `a / b`. Requirements:
- Cover zero division
- Cover negative inputs
- Test with floats and integers
- Test names must begin with `test_`
```

7. Java Spring Security Config
Task: Create a prompt for configuring Spring Security.

Filename: java_spring_security_config.md

md
```
# Java Spring Security Config

Create a Spring Security configuration class:
- Permit `/login` and `/register` endpoints
- Protect all other endpoints
- Use in-memory authentication with one user
- Extend `WebSecurityConfigurerAdapter` (or use SecurityFilterChain for Spring Boot 3)
```

8. .NET API Logging Middleware
Task: Prompt to implement middleware for logging in .NET.

Filename: dotnet_logging_middleware.md

md
```
# .NET API Logging Middleware

Create ASP.NET Core middleware that logs:
- Request path and method
- Response status code
- Execution time in ms

Use `RequestDelegate`, `ILogger`, and `Stopwatch`
```

9. Python FastAPI Input Validation
Task: Generate a FastAPI app that uses Pydantic for input validation.

Filename: python_fastapi_validation.md

md
```
# FastAPI Input Validation

Create a FastAPI endpoint `/create-user` that:
- Accepts a POST request with a JSON body
- Validates `username` (min 3 chars), `email` (valid email), `age` (optional int >= 18)
- Returns the same data back as a response

Use Pydantic models for validation
```

10. Cross-Language Prompt: CRUD in Java, C#, and Python
Task: Create a single prompt file that gives developers the option to generate CRUD endpoints in their language of choice.

Filename: multi_language_crud.md

md
```
# Multi-Language CRUD API

Create a basic CRUD API for a `Book` object in one of the following languages:
- Java (Spring Boot)
- C# (.NET Web API)
- Python (FastAPI or Flask)

The `Book` should include `id`, `title`, and `author`.

Include endpoints for:
- GET all books
- GET book by ID
- POST to create
- PUT to update
- DELETE to remove
```

***

🧠 Tip for Using These in Projects
Place each .md file in your project’s .github/prompts directory. Then use:

bash
```
Ctrl + Shift + P → Chat: Use Prompt → [Select your prompt]
```