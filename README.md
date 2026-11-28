# Simple Calculator & Number Converter

A lightweight project featuring a basic arithmetic calculator and a decimal-to-base number converter (**Binary**, **Octal**, and **Hexadecimal**), implemented in both **Java** and **HTML/CSS/JavaScript**.

---

## Features

### 1. Web Application (`index.html`)
* **Arithmetic Calculator:** Supports addition, subtraction, multiplication, and division with decimal inputs.
* **Input Validation:** Handles blank fields and prevents division by zero with clear error messages.
* **Decimal Number Converter:** Converts whole decimal integers into Binary, Octal, and Hexadecimal.

### 2. Console Application (`Calculator.java`)
* **Interactive CLI:** Prompts the user for two numbers and an arithmetic operator via `Scanner`.
* **Integrated Base Conversion:** Calculates the arithmetic result and automatically converts the integer portion into Binary, Octal, and Hexadecimal(using Java's `Integer` wrapper methods).
* **Error Handling:** Safely catches invalid operators and division-by-zero attempts.

---

## Project Structure

```text
simple-calc/
├── Calculator.java   # Java console-based calculator & converter
├── index.html        # Single-file web application (HTML, CSS, JS)
└── README.md         # Project documentation
```

---

## How to Run

### Running the Web App (HTML/JS)
1. Clone or download this repository:
   ```bash
   git clone https://github.com/its-arsha/simple-calc.git
   ```
2. Open `index.html` directly in any web browser (no server setup required).

### Running the Java Program
1. Ensure you have the **Java Development Kit (JDK)** installed (`javac -version`).
2. Navigate to the project directory in your terminal:
   ```bash
   cd simple-calc
   ```
3. Compile and run the program:
   ```bash
   javac Calculator.java
   java Calculator
   ```

---

## Features that could be added :
* Add reverse conversions (Binary, Octal, and Hexadecimal back to Decimal).
* Add a keypad-style UI layout and dark mode to the web version.
* Add a continuous loop and `try-catch` input validation to the Java CLI.

