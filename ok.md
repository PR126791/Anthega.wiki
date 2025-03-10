# 📌 eTiQa Test Automation Framework

## 🏗️ Overview

This framework is designed to be tool-agnostic, meaning it can be implemented in any test automation tool, including UFT One, Katalon, or Selenium. It provides a structured approach to test automation by separating key components such as test scripts, function libraries, test data, and reports.

## 🏛️ Architecture

The framework follows a modular architecture that separates test scripts, test data, function libraries, and object repositories. This ensures better maintainability and reusability.

```mermaid
sequenceDiagram
    participant User
    participant Framework
    participant Test_Tool
    participant Test_Data
    participant Reports
    participant CI/CT_Pipeline

    User->>Framework: Selects Test Cases from Controller
    Framework->>Test_Tool: Load Function/Keyword Libraries
    Test_Tool->>Test_Data: Fetches Required Test Data
    Test_Tool->>Framework: Executes Test Steps
    Framework->>Reports: Captures Results & Screenshots
    Reports->>User: Provides Execution Summary

    CI/CT_Pipeline->>Framework: Trigger Execution via Pipeline
    Framework->>Test_Tool: Execute Tests in Batch Mode
    Reports->>CI/CT_Pipeline: Publish Execution Reports
```

### 🔄 Execution Flow

 🧑‍💻 User → 🏗️ Framework: Selects Test Cases from Controller  
- The process begins with the user selecting which test cases to run from a controller file or interface.  
- This controller typically contains information about:  
  - ✅ Which test scenarios to execute  
  - 🔢 Execution order  
  - 📊 Associated test data files 

---

 🏗️ Framework → 🛠️ Test_Tool: Create Function/Keyword Libraries  
- The framework loads or creates the necessary function libraries and keywords.  
- These libraries contain reusable code components that implement business functions.  
- The implementation depends on the test tool being used:  
  - 🎭 UFT One  
  - 🌐 Katalon 
  - ... and others  

---

 🛠️ Test_Tool → 📊 Test_Data: Fetches Required Test Data  
- The test tool retrieves the test data needed for execution.  
- Sources of test data may include:  for now it supports excel but can be extended below data sources
  - 📑 Excel sheets  
  - 📄 CSV files  
  - 🗄️ Databases  
  - 🔗 Other external sources  
- Data includes test inputs, expected results, and configuration parameters.  

---

 🛠️ Test_Tool → 🏗️ Framework: Executes Test Steps  
- The actual test execution occurs as the tool runs through the test steps.  
- It uses:  
  - 🔄 Function libraries/keyword files  
  - 📊 Test data  
  - 🎯 Application interactions  
- Test steps are executed in sequence as per test case design.  

---

 🏗️ Framework → 📑 Reports: Captures Results & Screenshots  
- The framework captures the results of each test step: ✅ Pass / ❌ Fail  
- 📸 Screenshots are taken at key points or when failures occur.  
- 📜 Logs are generated with detailed execution information.  
- All data is structured into organized reports.  

---

 📑 Reports → 🧑‍💻 User: Provides Execution Summary  
- The framework generates and delivers execution reports to the user.  
- Reports include:  
  - 📊 Test results  
  - 📎 Evidence (screenshots, logs)  
- Helps users understand what passed, what failed, and why.  

---


 🔄 CI/CT_Pipeline → 🏗️ Framework: Triggers Execution
- Batch execution mode runs test cases in CI/CD pipelines.
- Can be integrated with:
  - 🏗️ Azure DevOps
  - 🔁 Jenkins
  -  🏢 GitHub Actions

 🏗️ Framework → 📑 Reports: Publishes Execution Reports
 - Uploads test reports to CI/CT dashboards.
 - Provides logs, screenshots, and execution history.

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


## 📝 Steps to Use the Framework

* 1️⃣ Understand Business Requirements: Identify functionalities to be automated.
* 2️⃣ Create Function/keyword Libraries: Implement reusable functions/methods
* 3️⃣ Define Test Data: Structure test data in a way that suits the application requirements / test cases.
* 4️⃣ Setup Test Controller: Manage test case execution via a controller file.
* 5️⃣ Execute and Analyze Reports: Run tests and review detailed execution reports.

This structured approach ensures better maintainability, scalability, and usability of the framework. 🚀