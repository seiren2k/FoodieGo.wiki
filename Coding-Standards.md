# PSR (PHP Standard Recommendations)

## Overview
The **PHP Standard Recommendations (PSR)**, developed by the **PHP-FIG (Framework Interoperability Group)**, aim to standardize coding practices across PHP projects. They focus on maintaining consistency in code formatting, structure, and interoperability between libraries and frameworks.

## Key PSR Standards

- **PSR-1**: Defines basic coding guidelines, including file structure and naming conventions.
- **PSR-12**: Extends PSR-1 with more specific coding styles, such as 4-space indentation, visibility declarations (`public`, `private`, `protected`), and consistent formatting practices.
- **PSR-4**: Autoloading standard that organizes classes based on namespaces and file paths, simplifying the inclusion of external files.
- **PSR-3**: Provides a logger interface for standardized logging practices across different PHP libraries and frameworks.

## Advantages

- **Consistency**: Promotes uniform code formatting and structure across the project, making the codebase easier to read and maintain.
- **Interoperability**: Adhering to industry standards allows easier integration with third-party libraries and frameworks.
- **Ease of Enforcement**: Tools like **PHP_CodeSniffer** automate the enforcement of PSR standards, ensuring the codebase remains consistent.

## Disadvantages

- **Limited Scope**: PSR focuses on code style and structure but does not address design or architectural considerations.

---

# SOLID Principles

## Overview
The **SOLID Principles** are object-oriented design guidelines that ensure code is modular, maintainable, and scalable. These principles promote good software design practices, making the code flexible and easier to extend over time.

## SOLID Principles

- **Single Responsibility Principle (SRP)**: Each class should have only one responsibility, making the code easier to update and maintain.
- **Open/Closed Principle (OCP)**: Classes should be open for extension but closed for modification, allowing adding features without altering existing code.
- **Liskov Substitution Principle (LSP)**: Subclasses should be interchangeable with their base classes without affecting the correctness of the program.
- **Interface Segregation Principle (ISP)**: It is better to have smaller, specific interfaces than large, general-purpose ones, ensuring that classes depend only on the methods they use.
- **Dependency Inversion Principle (DIP)**: High-level modules should depend on abstractions, not on concrete implementations, enhancing code flexibility and reducing coupling.

## Advantages

- **Modular Design**: Ensures that each part of the system is loosely coupled, making the system easier to maintain and evolve.
- **Extensibility**: New features can be added without modifying existing code, minimizing the risk of introducing bugs and ensuring smoother scaling.

## Disadvantages

- **Initial Complexity**: Following SOLID principles can add complexity, especially for small projects, and requires more upfront design effort.
