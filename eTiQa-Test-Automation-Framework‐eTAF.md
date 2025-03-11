

## 🏗️ Overview

This framework is designed to be tool-agnostic, meaning it can be implemented in any test automation tool, including UFT One, Katalon, or Selenium. It provides a structured approach to test automation by separating key components such as test scripts, function libraries, test data, and reports.

## 🏛️ Architecture

The framework follows a modular architecture that separates test scripts, test data, function libraries, and object repositories. This ensures better maintainability and reusability.

### 🚀 End-to-End Test Execution with 🔄 CI/CT Integration

```mermaid
graph TD;
    A[🧑‍💻 User] -->|Selects Test Cases| B[📂 Test Controller];
    B -->|Triggers Execution| C[🏗️ Framework];
    
    subgraph "Test Execution Process"
        C -->|Loads Functions/Keywords| D[🛠️ Function/Keyword Libraries];
        C -->|Fetches Test Data| E[📊 Test Data];
        C -->|Executes Test Steps| F[🖥️ Test Tool -UFT One, Katalon, etc.];
        F -->|Interacts with Application| G[🎯 Application Under Test];
        F -->|Captures Results & Screenshots| H[📑 Test Reports];
    end

    H -->|Provides Execution Summary| I[🧑‍💻 User];
    C -->|Batch Execution| J[🔄 CI/CT Pipeline];
    J -->|Triggers Automated Execution| C;
    H -->|Publishes Reports| K[📡 CI/CT Dashboards];

    subgraph "CI/CT Integration"
        J -->|Runs Tests in Pipelines| C;
        K -->|Uploads Logs & Evidence| H;
    end
```
### 🔄 End to End Process Flow Diagram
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

## 🏗️ **Framework Components**  

### 📜 **Test_Scripts**  
- Contains **test scripts** organized by **application**  
- Each script represents a **specific test case** or **business scenario**  
- Leverages **function libraries** for implementation details  

---

### 📊 **Test_Data**  
Stores all **test data files**, including:  
✅ **📑 Controller files** for batch execution  
✅ **🔄 Generic test data** usable across applications  
✅ **🗂️ Application-specific test data**  

---

### 📑 **Test_Reports**  
Houses different types of **reports** generated after execution:  
✅ **📜 UFT One technical reports** for QA engineers  
✅ **📝 Word documents** as formal test evidence  
✅ **📊 Excel reports** with verification details  
✅ **📖 Logs** with detailed step-level information  

---

### 🔧 **Function_Libraries/Keyword Libraries**  
Contains **reusable functions/methods** organized into:  
✅ **♻️ Generic libraries** with common utilities  
✅ **🏢 Application-specific libraries** with business functions  

---

### 🎭 **Object_Repositories**  
- Stores **application-specific object repositories** for UI element recognition  

---

### ⚙️ **Batch_Files**  
Contains **configuration files** for:  
✅ **🔀 Batch execution** of test scripts  
✅ **⚡ CI/CT integration settings**  

---

✨ **Designed for Reusability, Maintainability & Continuous Testing!**  


## ✨ **Key Features**  

✅ **📦 Modular Design**: Clear separation of **test scripts, test data, and function libraries**  
✅ **🔄 Reusable Components**: Functions/keywords/methods **organized by business functionality**  
✅ **📊 Flexible Data Management**: Supports **both generic & application-specific test data**  
✅ **📜 Comprehensive Reporting**:  
   - 🛠️ **Technical reports**  
   - 📎 **Business-friendly evidence**  
   - ✅ **Verification details**  
✅ **🔀 Batch Execution**: Run **multiple test cases in sequence**  
✅ **⚡ CI/CT Integration**: Supports **automated execution in CI/CT pipelines**  
✅ **🛑 Error Handling**:  
   - 🔍 **Detailed error reporting**  
   - 📸 **Screenshots for troubleshooting**  

---

## 🎯 **Design Principles**  

1️⃣ **🛠️ Separation of Concerns**: Keep **test data, test logic, and object identification separate**  
2️⃣ **♻️ Reusability**: Create **modular functions/keywords/methods** that can be reused across test cases  
3️⃣ **🛡️ Maintainability**: Minimize the impact of **UI changes** on test scripts  
4️⃣ **📖 Readability**: Write **clear, self-documenting code** with proper naming conventions  
5️⃣ **🚀 Extensibility**: Design to **easily accommodate new applications and features**  

---

🌟 **Built for Scalability, Efficiency & Continuous Testing!**

## 📝 Steps to Use the Framework

* 1️⃣ Understand Business Requirements: Identify functionalities to be automated.
* 2️⃣ Create Function/keyword Libraries: Implement reusable functions/methods
* 3️⃣ Define Test Data: Structure test data in a way that suits the application requirements / test cases.
* 4️⃣ Setup Test Controller: Manage test case execution via a controller file.
* 5️⃣ Execute and Analyze Reports: Run tests and review detailed execution reports.

This structured approach ensures better maintainability, scalability, and usability of the framework. 🚀