# 📌 eTiQa Test Automation Framework

## 🏗️ Overview

This framework is designed to be tool-agnostic, meaning it can be implemented in any test automation tool, including UFT One, Katalon, or Selenium. It provides a structured approach to test automation by separating key components such as test scripts, function libraries, test data, and reports.

## 🏛️ Architecture

The framework follows a modular architecture that separates test scripts, test data, function libraries, and object repositories. This ensures better maintainability and reusability.
```mermaid
graph TD
    A[Test Controller] --> B[Test Scripts]
    B --> C[Function Libraries]
    B --> D[Test Data]
    C --> E[Object Repositories]
    B --> F[Test Reports]
    subgraph "Execution Flow"
    A --> G[Batch Execution]
    G --> H[CI/CT Integration]
    end
```

## Key Features

* **Modular Design**: Clear separation of test scripts, test data, and function libraries
* **Reusable Components**: Functions/keywords/methods organized by business functionality/as per requirements
* **Flexible Data Management**: Support for both generic and application-specific test data
* **Comprehensive Reporting**: Technical reports, business-friendly evidence, and verification details
* **Batch Execution**: Capability to run multiple test cases in sequence
* **CI/CT Integration**: Support for automated execution in CI/CT pipelines
* **Error Handling**: Detailed error reporting with screenshots for troubleshooting

## Design Principles

1. **Separation of Concerns**: Keep test data, test logic, and object identification separate
2. **Reusability**: Create modular functions/keywords/methods that can be reused across test cases
3. **Maintainability**: Minimize the impact of UI changes on test scripts
4. **Readability**: Write clear, self-documenting code with proper naming conventions
5. **Extensibility**: Design to accommodate new applications and features easily

## 📂 Explanation of Components

### 📌 Test Controller

Centralized file where users select test cases for execution.

Controls batch execution and manages execution results.

### 📜 Test Scripts

Contains automation scripts for different applications.

Uses function libraries for implementation.

### 🛠️ Function Libraries/Keywords/methods

Stores reusable functions/keywords/methods categorized as generic or application-specific.

Functions are created based on business functionality.

### 📊 Test Data

Contains controller files for batch execution.

Stores both generic and application-specific test data.

### 🗂️ Object Repositories

Stores UI element properties for automation tools that require object identification.

In some cases, this may not be used depending on the framework design.

### 📑 Test Reports

Generates reports in multiple formats, such as:

Technical reports for automation engineers.

Word documents for test evidence.

Excel reports for verification details.

### 🔄 Execution Flow

The test controller manages batch execution.

CI/CT integration ensures automated execution in pipelines.
```mermaid
sequenceDiagram
    participant User
    participant Framework
    participant Test_Tool
    participant Test_Data
    participant Reports

    User->>Framework: Selects Test Cases from Controller
    Framework->>Test_Tool: create Function/keyword Libraries
    Test_Tool->>Test_Data: Fetches Required Test Data
    Test_Tool->>Framework: Executes Test Steps
    Framework->>Reports: Captures Results & Screenshots
    Reports->>User: Provides Execution Summary
```
### 📝 Steps to Use the Framework

* 1️⃣ Understand Business Requirements: Identify functionalities to be automated.
* 2️⃣ Create Function/keyword Libraries: Implement reusable functions/methods
* 3️⃣ Define Test Data: Structure test data in a way that suits the application requirements / test cases.
* 4️⃣ Setup Test Controller: Manage test case execution via a controller file.
* 5️⃣ Execute and Analyze Reports: Run tests and review detailed execution reports.

This structured approach ensures better maintainability, scalability, and usability of the framework. 🚀