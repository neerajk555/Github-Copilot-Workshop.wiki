# GitHub Copilot Semantic Indexing & Conceptual Coding Exercises

These exercises are designed to reinforce your understanding of **semantic indexing** and **conceptual coding** with GitHub Copilot. For each question, try to **describe your goal in natural language** or **use synonyms** rather than relying on exact function names.

Each solution includes an explanation of **how semantic search helps** and what Copilot likely used under the hood.

---

## ✅ Exercise 1: Finding Average in a Dataset

**Goal:** Calculate the average of a list of numbers.

### 🐍 Python
```python
# You define:
def calculate_mean(numbers):
    return sum(numbers) / len(numbers)

# Try calling using:
result = get_average([10, 20, 30])
```

### ☕ Java
```java
// Defined:
public double calculateMean(List<Integer> numbers) {
    return numbers.stream().mapToInt(i -> i).average().orElse(0);
}

// Try calling:
double average = stats.getAverage(numbers);
```

**💡 Copilot Insight:**
Even though `get_average` isn't defined, Copilot links it to `calculate_mean`. It semantically maps "average" to "mean".

---

## ✅ Exercise 2: Identifying High-Risk Portfolios

**Goal:** Use standard deviation to identify risk.

### 🐍 Python
```python
# Defined:
def compute_standard_deviation(values):
    # ... implementation

# Try calling:
risk_level = calculate_volatility(values)
```

### ☕ Java
```java
// Defined:
public double computeStandardDeviation(List<Double> data) {
    // ... implementation
}

// Try:
double risk = getVolatility(data);
```

**💡 Copilot Insight:**
"Volatility" and "standard deviation" are conceptually related in finance/statistics. Copilot maps the terminology semantically.

---

## ✅ Exercise 3: Generating Reports

**Goal:** Generate a report from processed data.

### 🐍 Python
```python
# Defined:
def format_report(data):
    # ... implementation

# Try:
word_doc = create_summary_doc(data)
```

### ☕ Java
```java
// Defined:
public String formatReport(DataModel data) {
    // ... implementation
}

// Try:
String document = generateWordDocument(data);
```

**💡 Copilot Insight:**
Copilot recognizes synonyms like "create", "generate", "document" and suggests the correct report formatting method.

---

## ✅ Exercise 4: Copilot Chat Retrieval – Statistical Calculation

**Goal:** Use Copilot Chat to find where the average is calculated.

**Prompt:** "Where is the average of the data calculated?"

**💡 Expected Copilot Response:**
Highlights a method like `calculate_mean()` or `calculateAverage()`.

**💡 Copilot Insight:**
You don't need to remember exact method names. Copilot understands what "average" means and finds it via semantic indexing.

---

## ✅ Exercise 5: Summarizing Logs

**Goal:** Get the summary of system logs.

### 🐍 Python
```python
# Defined:
def summarize_logs(log_list):
    # ... implementation

# Try:
report = get_log_summary(log_list)
```

### ☕ Java
```java
// Defined:
public String summarizeLogs(List<String> logs) {
    // ... implementation
}

// Try:
String output = createLogSummary(logs);
```

**💡 Copilot Insight:**
"Summarize" and "get summary" are treated semantically the same. Copilot intelligently links them.

---

## ✅ Exercise 6: Search for Initialization Logic

**Goal:** Find where the app is initialized.

**Prompt to Copilot Chat:** "Where is the application initialized?"

**💡 Expected Copilot Response:**
Highlights code like `initApp()` or `initializeApp()` even if you didn't use "init" in your question.

---

## ✅ Exercise 7: Retrieve Data Loading Function

**Goal:** Load data from a CSV file.

### 🐍 Python
```python
# Defined:
def read_csv_data(filepath):
    # ... implementation

# Try:
data = load_csv(filepath)
```

### ☕ Java
```java
// Defined:
public List<Data> readCsvFile(String path) {
    // ... implementation
}

// Try:
List<Data> dataset = loadDataFromCsv(path);
```

**💡 Copilot Insight:**
Copilot identifies "read" and "load" as conceptually equivalent, and links your usage to the right function.

---

## ✅ Exercise 8: Find Where Users Are Authenticated

**Goal:** Discover the login function.

**Prompt:** "Where is the user login handled?"

### 🐍 Python
```python
# Defined:
def authenticate_user(credentials):
    # ... implementation
```

### ☕ Java
```java
// Defined:
public boolean validateLogin(UserCredentials creds) {
    // ... implementation
}
```

**💡 Copilot Insight:**
Copilot links terms like "login", "authenticate", and "validate" through semantic indexing.

---

## ✅ Exercise 9: Get Configuration Settings

**Goal:** Access the app's configuration.

### 🐍 Python
```python
# Defined:
def load_config():
    # ... implementation

# Try:
settings = get_application_settings()
```

### ☕ Java
```java
// Defined:
public Config loadConfiguration() {
    // ... implementation
}

// Try:
Config cfg = App.getSettings();
```

**💡 Copilot Insight:**
"Load config", "get settings", and "retrieve preferences" are all semantically similar for Copilot.

---

## ✅ Exercise 10: Detecting Anomalies

**Goal:** Identify unusual values in data.

### 🐍 Python
```python
# Defined:
def detect_anomalies(dataset):
    # ... implementation

# Try:
outliers = find_unusual_entries(dataset)
```

### ☕ Java
```java
// Defined:
public List<Double> detectAnomalies(List<Double> data) {
    // ... implementation
}

// Try:
List<Double> outliers = getOutlierData(data);
```

**💡 Copilot Insight:**
Copilot understands "anomalies", "outliers", and "unusual entries" to refer to the same domain concept.

---

## 🏁 Final Tips

For all exercises:

- ✅ Use natural language prompts
- ✅ Test different synonyms
- ✅ Let Copilot help you discover functions based on meaning
- ✅ Ask Copilot Chat vague questions and see how well it performs

Practicing these patterns will solidify your understanding of semantic code search and dramatically improve your coding efficiency with GitHub Copilot.