# 🧮 Calculator Program in C

A simple command-line calculator built in C that performs basic arithmetic operations — addition, subtraction, multiplication, and division — using a clean switch-case structure.

---

## 📁 Project Structure

```
calculator/
|__ main.c
├── main.ece       # Main source file
└── README.md          # Project documentation
```

---

## ⚙️ How It Works

1. The user enters the **first number**
2. Then selects an **operator** (`+`, `-`, `*`, `/`)
3. Then enters the **second number**
4. The program computes and displays the **result up to 4 decimal places**

Division by zero is handled with a friendly error message.

---

## 🚀 Getting Started

### Prerequisites

- GCC compiler installed
- A terminal / command prompt

### Compile & Run

```bash
gcc calculator.c -o calculator
./main.exe
```

---

## 🖥️ Sample Output

```
Enter the first number: 10
Enter the operator (+ - * /): /
Enter the second number: 4
result: 2.5000
```

```
Enter the first number: 5
Enter the operator (+ - * /): /
Enter the second number: 0
You can't divide by zero!
result: 0.0000
```

---

## 🔧 Features

- Supports `+`, `-`, `*`, `/` operations
- Handles **division by zero** gracefully
- Displays result formatted to **4 decimal places**
- Clean input using `scanf` with buffer flush for operator

---

## 📌 Concepts Used

| Concept | Usage |
|---|---|
| `switch-case` | Operator-based branching |
| `scanf` / `printf` | Input and output |
| `double` data type | Handles decimal numbers |
| Conditional check | Division by zero guard |

---

## 👩‍💻 Author

**Makkena Vennela**  
B.Tech — Artificial Intelligence & Data Science  
PACE Institute of Technology and Sciences  

---

## 📄 License

This project is open-source and free to use for learning purposes.
