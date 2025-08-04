GitHub Copilot Ask Mode: Deep Dive Guide

## 📘 Overview

This lesson explores **GitHub Copilot's Ask Mode**, a powerful feature that allows developers to interact with Copilot in a conversational and context-aware manner. We focus on how it streamlines three key coding tasks:

1. **Generating Unit Tests**
2. **Creating Code Documentation**
3. **Modifying and Creating Code via Ask Mode**

Copilot transforms these traditionally manual tasks into automated workflows, improving productivity and enabling developers to concentrate on core logic and problem-solving.

---

## 🧪 Generating Unit Tests

Unit testing is essential for ensuring code behaves as expected. However, writing these tests manually is time-consuming. With GitHub Copilot, you can auto-generate unit tests using contextual awareness of your functions or classes.

### 🧾 Steps (Python and Java Supported)

1. **Right-click** the function or class you want to test.
2. Select **Copilot > Generate Tests**.
3. On first use, choose a framework:
   - **Python**: `pytest`, `unittest`
   - **Java**: `JUnit`, `TestNG`
4. Copilot creates a test file prefixed with `test_` (Python) or named with `Test` suffix (Java), and inserts relevant test cases.

### 🐍 Python Example

```python
def convert_temperature(fahrenheit):
    """Converts Fahrenheit to Celsius."""
    return (fahrenheit - 32) * 5.0 / 9.0
```
Generated Test: test_temperature.py

python
```
from your_module import convert_temperature

def test_convert_temperature():
    assert convert_temperature(32) == 0
    assert convert_temperature(212) == 100
    assert convert_temperature(-40) == -40
```
☕ Java Example
java
```
public class TemperatureConverter {
    public static double convertToCelsius(double fahrenheit) {
        return (fahrenheit - 32) * 5.0 / 9.0;
    }
}
```
Generated Test: TemperatureConverterTest.java

java
```
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

public class TemperatureConverterTest {

    @Test
    public void testConvertToCelsius() {
        assertEquals(0, TemperatureConverter.convertToCelsius(32), 0.001);
        assertEquals(100, TemperatureConverter.convertToCelsius(212), 0.001);
        assertEquals(-40, TemperatureConverter.convertToCelsius(-40), 0.001);
    }
}
```
📚 Generating Documentation
Well-documented code improves maintainability and team collaboration. Copilot can generate docstrings and inline comments that follow standard documentation formats.

🧾 Steps
Highlight the method, class, or file you want documented.

Open the Copilot menu and select Generate Docs.

Copilot inserts formatted docstrings or inline comments.

🐍 Python Example
python
```
def complex_business_logic(age):
    """
    Determines the category based on age.

    :param age: Age of the individual
    :return: Category string - 'Youth', 'Adult', or 'Senior'
    """
    if age < 25:
        return "Youth"
    elif 25 <= age < 40:
        return "Adult"
    else:
        return "Senior"
```
☕ Java Example
java
```
/**
 * Categorizes an individual based on age.
 *
 * @param age Age of the individual
 * @return Category string: "Youth", "Adult", or "Senior"
 */
public String categorizeByAge(int age) {
    if (age < 25) return "Youth";
    else if (age < 40) return "Adult";
    else return "Senior";
}
```
💬 Ask Mode (Interactive Code Assistance)
Ask Mode allows you to converse with GitHub Copilot using natural language to perform tasks such as:

Fixing errors

Refactoring code

Adding new features

Writing entire scripts

You can activate Ask Mode by highlighting a section of code and pressing Control + I or using the Inline Chat option.

🧾 Common Use Cases
Fix Errors

Highlight the error.

Press Control + I, then ask Copilot:
"Fix this IndexError."

Modify Code

Highlight a function and ask:
"Add input validation for null values."

Create Scripts

Ask Copilot:
"Create a Python script to fetch the current price of Bitcoin."

⚡ Script Creation Example
🐍 Python
Prompt:
"Create a script that fetches the latest price of Bitcoin"

python
```

def fetch_bitcoin_price():
    """
    Fetches the latest Bitcoin price from CoinDesk API.
    
    :return: Current Bitcoin price in USD
    """
    response = requests.get('https://api.coindesk.com/v1/bpi/currentprice.json')
    data = response.json()
    return data['bpi']['USD']['rate_float']

print(fetch_bitcoin_price())
```

☕ Java (Using HttpClient in Java 11+)
java
```
import java.io.IOException;
import java.net.http.*;
import java.net.URI;
import org.json.JSONObject;

public class BitcoinPriceFetcher {

    public static double fetchBitcoinPrice() throws IOException, InterruptedException {
        HttpClient client = HttpClient.newHttpClient();
        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create("https://api.coindesk.com/v1/bpi/currentprice.json"))
            .build();

        HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
        JSONObject json = new JSONObject(response.body());
        return json.getJSONObject("bpi").getJSONObject("USD").getDouble("rate_float");
    }

    public static void main(String[] args) throws Exception {
        System.out.println(fetchBitcoinPrice());
    }
}
```
✅ What We Learned
Unit Test Generation: Copilot automates repetitive test case writing in both Python and Java.

Documentation Creation: Generate docstrings or Javadoc with accurate descriptions.

Ask Mode: Use natural language to instruct Copilot to debug, refactor, or create code.

🚀 How to Apply This Knowledge
Use Case	Benefit
Unit Test Automation	Saves time, ensures test coverage with minimal effort
Auto-Documentation	Makes codebase readable, especially for teams
Ask Mode for Fixes & Refactors	Speeds up debugging, reduces manual effort
Rapid Scripting	Enables fast prototyping and automation of common tasks

💡 Tips and Tricks
Comment Clearly: Copilot understands well-structured logic better with comments.

Use Shortcuts: Control + I is your friend for interactive commands.

Review Output: Always review and edit Copilot’s code to ensure correctness and alignment with business logic.

Iterate with Prompts: You can refine the results by rephrasing or clarifying your Ask Mode inputs.

📎 Summary
GitHub Copilot with Ask Mode is more than an autocomplete tool — it’s a collaborative AI pair programmer. By leveraging its capabilities for testing, documentation, and live coding help, you can significantly improve the quality, speed, and maintainability of your code in both Python and Java environments.

“Let Copilot handle the boilerplate — you focus on the innovation.”