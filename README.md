# Scientific Calculator in C++

A console-based **Scientific Calculator** developed in **C++** that performs a variety of mathematical operations, including arithmetic calculations, trigonometric functions, exponentiation, square roots, logarithms, and solving linear and quadratic equations.

---

## Features

### Basic Arithmetic Operations

* Addition
* Subtraction
* Multiplication
* Division

### Trigonometric Functions

* Sine (sin)
* Cosine (cos)
* Tangent (tan)
* Secant (sec)
* Cosecant (cosec)
* Cotangent (cot)

### Exponential Functions

* Calculate (e^x)
* Calculate (a^x) for user-defined base and exponent

### Other Mathematical Utilities

* Square Root Calculation
* Logarithm Calculation
* Linear Equation Solver (2 Variables)
* Quadratic Equation Solver

---

## Technologies Used

* C++
* Functions
* Loops
* Conditional Statements
* Mathematical Approximations
* Console-Based User Interface

---

## Project Structure

```text
Scientific Calculator
│
├── Basic Arithmetic Operations
├── Trigonometric Functions
├── Exponential Functions
├── Square Root Calculator
├── Linear Equation Solver
├── Quadratic Equation Solver
├── Logarithm Calculator
└── Interactive Menu System
```

---

## Supported Operations

| Option | Operation                 |
| ------ | ------------------------- |
| 1      | Algebraic Functions       |
| 2      | Trigonometric Functions   |
| 3      | Exponential Functions     |
| 4      | Square Root               |
| 5      | Linear Equation Solver    |
| 6      | Quadratic Equation Solver |
| 7      | Logarithm Calculator      |

---

## Compilation

```bash
g++ scientific_calculator.cpp -o calculator
```

---

## Execution

### Linux / macOS

```bash
./calculator
```

### Windows

```bash
calculator.exe
```

---

## Sample Usage

### Arithmetic Operations

```text
1 for addition
2 for subtraction
3 for multiplication
4 for division
```

### Linear Equation Solver

Example:

```text
x + 2y = 8
2x + y = 7
```

Input:

```text
1 2 8
2 1 7
```

Output:

```text
x = 2
y = 3
```

### Quadratic Equation Solver

Example:

```text
x² + 6x + 5 = 0
```

Input:

```text
1 6 5
```

Output:

```text
x = -1
x = -5
```

---

## Concepts Demonstrated

* Functions
* Loops
* Conditional Logic
* Mathematical Algorithms
* Numerical Approximation
* User Input Handling
* Modular Programming

---

## Limitations

* Uses manual approximations for trigonometric functions.
* Limited precision compared to standard math libraries.
* Uses `goto` statements for menu navigation.
* Does not utilize the built-in `<cmath>` library.
* Some calculations may have rounding errors for large inputs.

---

## Future Improvements

* Replace manual approximations with `<cmath>` functions.
* Improve logarithm accuracy.
* Support complex numbers.
* Add matrix operations.
* Add calculus utilities (differentiation and integration).
* Implement a graphical user interface (GUI).
* Refactor code using classes and OOP concepts.

---

## Learning Outcomes

This project helped in understanding:

* Function Design
* Mathematical Computations
* Numerical Methods
* Menu-Driven Programming
* Problem Solving using C++

---

## Author

**Sri Nikesh Ayinala**
Mathematics and Computing
Indian Institute of Technology Indore
