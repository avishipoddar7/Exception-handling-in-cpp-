# Exception-handling-in-cpp-

# C++ Exception Handling Examples  

This repository contains two simple C++ programs that demonstrate **exception handling** using `try`, `throw`, and `catch`.  

---

## What is Exception Handling?  
Exception handling in C++ is used to manage runtime errors in a controlled way, preventing the program from crashing.  
- **`try` block**: Code that might generate an exception.  
- **`throw` statement**: Raises an exception.  
- **`catch` block**: Handles the exception.  

---

## Programs Overview  

| File | Objective | Description |
|------|-----------|-------------|
| `division.cpp` | Division by Zero | Performs division of two numbers. Throws an exception if the divisor is zero. |
| `voting.cpp` | Voting Age Check | Checks if a person is eligible to vote (age ≥ 18). Throws an exception if age < 18. |

---

## Algorithms  

### 1. `division.cpp` – Division by Zero  
- **Step 1:** Take input `n1` and `n2` from user  
- **Step 2:** Use `try` block to check if `n2 == 0`  
  - If true, `throw n2`  
  - Else calculate `ans = n1 / n2` and print result  
- **Step 3:** Use `catch(float num)` to handle division by zero and print an error message  

---

### 2. `voting.cpp` – Voting Age Check  
- **Step 1:** Take input `age` from user  
- **Step 2:** Use `try` block to check if `age < 18`  
  - If true, `throw age`  
  - Else print that the user is eligible to vote  
- **Step 3:** Use `catch(float age)` to handle ineligible ages and print an error message  

---

## Concepts Demonstrated  
- Exception handling in C++  
- Use of `try`, `throw`, and `catch`  
- Basic input/output with `cin` and `cout`  
- Simple runtime error checking (division by zero, voting age)  
