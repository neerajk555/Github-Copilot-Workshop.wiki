## 🚀 Overview

In this lesson, we explored **Prompt Files**, a powerful feature in **GitHub Copilot** that allows developers to define, store, and reuse prompts across different projects. These prompts are written in simple Markdown format and can automate repetitive tasks such as code generation, testing, and reviews. This enhances developer productivity and maintains consistency across a team’s workflow.

---

## 📘 Lesson Breakdown

### 1. What Are Prompt Files?

**Prompt Files** are Markdown files (`.md`) that contain structured instructions you can reuse within GitHub Copilot Chat. These prompts act like templates that guide Copilot to generate code or perform tasks based on your predefined logic. They help:

- Eliminate repetitive typing
- Automate common coding tasks
- Ensure consistency across your codebase or team

---

### 2. Enabling Prompt Files in VS Code

To start using Prompt Files, follow these steps:

#### 🔧 Step-by-Step Setup

1. **Open VS Code settings**
   - Press `Ctrl + Shift + P` to open the command palette
   - Type **"workspace settings"** and select it
   - Open `settings.json`

2. **Enable Prompt Files**
   - Add the following line to `settings.json`:
     ```json
     "chat.promptFiles": true
     ```

3. **Create Prompt Directory**
   - Inside your project, create the folder:
     ```
     .github/prompts
     ```

4. **Create a New Prompt**
   - Press `Ctrl + Shift + P` again
   - Search for and select **"Chat: Create Prompt"**
   - Fill in your prompt’s title and instructions

---

### 3. What We Learned

By the end of this lesson, you should be able to:

- Activate and configure Prompt Files in VS Code
- Create and store prompt templates for repeated use
- Apply prompts for consistent code practices
- Share prompts with your team to reduce redundant work

---

## 🔧 How to Apply This in Real Projects

### 💡 Use Cases

- **Server Setup**: Automate the creation of backend server structures with predefined requirements
- **Code Reviews**: Standardize reviews by enforcing naming and structure conventions
- **Unit Testing**: Generate structured tests for essential and edge cases
- **Security Checks**: Use prompts to check for compliance with security policies

---

## 🧠 Tips and Best Practices

- **Organize Clearly**  
  Use descriptive names for prompts like `server_setup.md`, `unit_tests.md` for clarity

- **Collaborate Through Sharing**  
  Keep prompt files under version control and share them across your team

- **Customize Smartly**  
  Adjust prompts to match the unique demands of your project or development style

- **Keep Prompts Updated**  
  Review and revise prompts as coding standards evolve

---

## 📂 Practical Examples

### 🖥️ Example 1: Simple Server Setup Prompt

# Simple Server
md
```
Create a Python server using Flask. Requirements:
- One "Hello World" GET endpoint
- A functional POST endpoint
- Basic logging included
- Use authentication via Bearer token
```
🔍 Example 2: Code Review Prompt
md
```
# Follow Conventions

Review all Python files in the repo. Make sure:
- All variables are CAPITALIZED
- Function names begin with "func"
- Servers must be built using Django, not Flask
```

🧪 Example 3: Unit Testing Prompt
md
```
# Unit Tests

Generate unit tests for each function in the codebase.
- Tests must cover edge cases (e.g., null or invalid input)
- Use the PyTest framework
- Each test function name should start with "test_case"
```

✅ Conclusion
Using Prompt Files with GitHub Copilot empowers you to:

* Save time
* Maintain consistency
* Collaborate effectively

_Whether you're a solo developer or working on a large team, Prompt Files help turn your workflows into reusable instructions that deliver results efficiently and reliably._

_Let your prompts do the heavy lifting – so you can focus on solving real problems._