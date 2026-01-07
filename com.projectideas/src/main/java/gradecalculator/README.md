# Grade Calculator

## 📌 Project Overview
Grade Calculator is a simple Java application designed to calculate a student's final grade based on numeric inputs.  
Although small in scope, the project is intentionally structured to apply **software engineering fundamentals**, clean architecture, and testable design.

This project acts as a **foundational building block** for more complex Java applications.

---

## 🎯 Project Objective

The goal of this project is to **design and implement a simple Java application** that calculates final grades based on user input, applying **core object-oriented programming principles**, **clear separation of responsibilities**, and **clean code practices**.

Through this project, the following objectives are pursued:
- Reinforce proper use of classes, methods, and packages.
- Introduce a service layer to encapsulate business logic.
- Perform explicit and controlled input validation.
- Establish a minimal set of unit tests to verify system behavior.

The project prioritizes clarity, maintainability, and design discipline over unnecessary complexity.

---

## 📋 Functional Requirements

### FR-01 — Input of Grades
The system shall allow the user to input one or more numeric grades.
- Grades must be numeric and may include decimals.
- The number of grades shall not be fixed.

### FR-02 — Grade Validation
The system shall validate all grade inputs before processing.
- Values must be between **0 and 100**.
- Invalid inputs shall be rejected with clear feedback.

### FR-03 — Grade Calculation
The system shall calculate the final grade based on the provided inputs.
- The final grade shall be computed as an arithmetic average.
- Calculation logic shall reside in a dedicated service layer.

### FR-04 — Grade Classification
The system shall assign a classification based on the final grade.
- Classification rules shall be centrally defined and configurable.

### FR-05 — Pass / Fail Determination
The system shall determine whether the student has passed or failed.
- The passing threshold shall be configurable.

### FR-06 — Result Presentation
The system shall present the calculation results to the user.
- Final numeric grade
- Classification
- Pass/Fail status

### FR-07 — Error Handling
The system shall handle invalid operations gracefully.
- The application shall not terminate unexpectedly.
- User-friendly error messages shall be displayed.

---

## 📐 Non-Functional Requirements

### NFR-01 — Maintainability
The system shall be easy to maintain and modify.
- Clear package structure.
- Business logic isolated from UI concerns.

### NFR-02 — Readability & Code Quality
The codebase shall be readable and self-explanatory.
- Clear naming conventions.
- Minimal complexity and nesting.

### NFR-03 — Testability
The system shall support unit testing.
- Core logic testable in isolation.
- Coverage of main calculation scenarios.

### NFR-04 — Reliability
The application shall behave predictably under normal usage.
- No crashes due to invalid input.
- Controlled error handling.

### NFR-05 — Performance
The system shall provide immediate feedback.
- Calculations shall execute in negligible time.

### NFR-06 — Portability
The application shall be platform-independent.
- Compatible with any Java SE environment.

### NFR-07 — Extensibility
The system shall allow future enhancements with minimal refactoring.
- Support for new grading rules.
- Optional GUI or persistence integration.

### NFR-08 — Simplicity
The system shall remain simple and focused.
- No unnecessary frameworks.
- Design favors clarity over premature abstraction.

---

## 🏗️ Project Structure

```
grade-calculator/
├─ README.md
├─ src/
│   ├─ main/
│   │   └─ java/
│   │       └─ com/ismael/gradecalculator/
│   │           ├─ App.java
│   │           ├─ domain/
│   │           ├─ service/
│   │           └─ util/
│   └─ test/
│       └─ java/
│           └─ com/ismael/gradecalculator/
```

---

## 🧠 Architectural Notes

This project enforces:
- Separation of concerns.
- Centralized business rules.
- Test-first thinking at a foundational level.

Despite its simplicity, the project reflects **production-oriented design decisions**.

---

## ▶️ How to Run

Compile and execute using Java SE:

```
javac App.java
java App
```

---

## 📚 Technologies Used
- Java SE
- JUnit (for unit testing)
