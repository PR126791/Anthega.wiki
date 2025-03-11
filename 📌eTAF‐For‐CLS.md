<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Home</h1>
<p>Welcome to the UFT One Test Automation Framework wiki! This documentation provides comprehensive guidance on using our test automation framework developed for insurance applications.</p>
<h2>About This Framework</h2>
<p>This framework was designed to automate testing for insurance applications, initially tailored for the CLS application but extensible to other applications. It follows a hybrid approach combining data-driven and keyword-driven methodologies to maximize reusability and maintainability.</p>


# eTiQa Test Automation Framework


The **eTiQa Test Automation Framework** is designed specifically for automating the **CLS Application** but can be extended for other applications. It provides a structured approach to test automation using **UFT One**.

# Framework Overview

---

# Directory Structure

The framework follows a well-organized directory structure that helps maintain clarity and separation of components:

```
eTiQa_Test_Automation/
├── Test_Scripts/             # Application-specific test scripts
├── Test_Data/                # Test data files and controller sheets
│   ├── Generic/              # Reusable test data across applications
│   └── App_Specific/         # Application-specific test data
├── Test_Reports/             # Test execution reports
│   ├── UFT_Reports/          # Technical reports from UFT One
│   ├── Evidence_Reports/     # Word documents with test evidence
│   └── Verification_Reports/ # Excel sheets with verification details
├── Function_Libraries/       # Reusable functions
│   ├── Generic/              # Common functions across applications
│   └── App_Specific/         # Application-specific functions
├── Object_Repositories/      # Application-specific object repositories
└── Batch_Files/              # Configuration for batch execution and CI/CT
```

## Folder Descriptions

### Test_Scripts

Contains test scripts organized by application. Each script represents a specific test case or business scenario and leverages function libraries for implementation details.

### Test_Data

Stores all test data files including:
- Controller files for batch execution
- Generic test data usable across applications
- Application-specific test data

### Test_Reports

Houses different types of reports generated after test execution:
- UFT One technical reports for QA engineers
- Word documents as formal test evidence
- Excel reports with verification details

### Function_Libraries

Contains reusable functions organized into:
- Generic libraries with common utilities
- Application-specific libraries with business functions

### Object_Repositories

Stores application-specific object repositories that define UI element properties for UFT One to recognize. In CLS, we are not using OR but it can be uased depends on the requirement

### Batch_Files

Contains configuration files for:
- Batch execution of test scripts
- CI/CT integration settings

### How It works

```mermaid
sequenceDiagram
    participant User
    participant Framework
    participant UFT_One
    participant Test_Data
    participant Reports

    User->>Framework: Selects Test Cases from Controller
    Framework->>UFT_One: Loads Function Libraries
    UFT_One->>Test_Data: Fetches Required Test Data
    UFT_One->>Framework: Executes Test Steps
    Framework->>Reports: Captures Results & Screenshots
    Reports->>User: Provides Execution Summary
```
Users need a **clear business understanding** before automating functionalities. The framework follows a structured approach:  

* 1️⃣ **Create Function Libraries** for functionalities  
* 2️⃣ **Write Reusable Functions** inside VBScript classes  
* 3️⃣ **Define Test Data** (single sheet or per functionality)  
* 4️⃣ **Set Up Controller File** to manage test execution  
* 5️⃣ **Run Tests and Review Reports**  
---

# Getting Started

## Prerequisites

Before using the framework, ensure you have:

* UFT One installed (version 15.0 or higher recommended)
* Basic understanding of VBScript
* Access credentials for the application under test
* Clear understanding of the business functionality to be automated

## Setup Instructions

1. **Clone Repository**: Get the framework from the source repository
2. **Update Paths**: Modify file paths in scripts if needed


## Your First Test Case

Follow these steps to create your first test case:

1. Understand the business functionality to be automated
2. Identify reusable components and functions
3. Create necessary function libraries for the application
4. Prepare test data in the appropriate format
5. Create the test script using existing function libraries
7. Add the test case to the controller file
8. Execute and verify results

```mermaid
graph TD
    A[Understand Business Requirements] --> B[Identify Reusable Components]
    B --> C[Create Function Libraries]
    B --> E[Prepare Test Data]
    C --> F[Create Test Script]
    E --> F
    F --> G[Add to Controller File]
    G --> H[Execute and Verify]
```

# Creating Test Scripts

Test scripts are the entry point for test execution. They coordinate the use of function libraries, test data to implement specific test scenarios.

## Best Practices

1. **One script per business scenario/Product**: Each test script should focus on a single business scenario/Product
2. **Minimal code in test scripts**: Use function libraries for implementation details
3. **Clear naming convention**: Use descriptive names that reflect the business scenario
4. **Error handling**: Implement proper error handling for graceful failures

## Driver Script Structure


The driver script is responsible for:

 * Defining the possible test execution flows.
 * Setting up test data mappings.
 * Establishing database connections to fetch execution records.
 * Iterating through test cases and executing corresponding functionalities.
 * Handling dependencies and failure scenarios.
 * Generating reports (Excel & Word documents).

### Script Components

#### Flow Definition
- Maintains different test execution flows with corresponding functionalities.  
- Uses a dictionary (`Scripting.Dictionary`) to store flows.  

#### Test Data Mapping
- Maps functionalities to specific test data sheets.  

#### Environment Setup
- Configures file paths for the **Controller Excel** and **Reports Folder**.  

#### Database Connection
- Establishes an **ADODB Connection** to read data from Excel.  
- Retrieves execution records from the **Controller Sheet**.  

#### Execution Controller
- Iterates through the recordset to execute functionalities.  
- Stores execution metadata in environment variables.  
- Calls specific functions like `ExecuteAction()`, `CreateVerificationExcel()`, etc.  

#### Dependency Handling
- Checks for dependent test cases and retrieves required field values from previous runs.  

#### Report Generation
- Creates **Excel** verification files for test execution logs.  
- Creates **Word** documents for execution reports with screenshots.  

---

Below is the flowchart representation of how the Driver Script operates:

```mermaid
graph TD
    A[Start] --> B[Initialize Flow Dictionary]
    B --> C[Initialize Test Data Sheets]
    C --> D[Set File Paths for Test Data & Reports]
    D --> E[Open Database Connection]
    E --> F[Get Execution Records from Controller Excel]
    F --> G{Records Found?}
    G -- Yes --> H[Loop Through Records]
    H --> I[Extract Functionality & Dependencies]
    I --> J[Setup Report Folder Structure]
    J --> K[Process Dependency References]
    K --> L[Execute Functionality]
    L --> M{Execution Failed?}
    M -- Yes --> N[Handle Failure Scenario]
    M -- No --> O[Generate Verification Excel]
    O --> P[Generate Word Report]
    P --> Q[Move to Next Record]
    Q --> H
    G -- No --> R[Close Database Connection]
    R --> S[End]
```
### Key Functions Explained

#### GetRecordset()
- Fetches records from the **Excel Controller** based on filtering criteria (`Execute (Y/N)`).  

#### ProcessRecords()
- Iterates through the recordset and executes functionalities.  

#### ExecuteAction()
- Calls the specific function corresponding to the **Functionality** being executed.  

#### CreateVerificationExcel()
- Creates and saves an **Excel file** for logging execution results.  

#### CreateDocument()
- Generates a **Word report** with execution details and screenshots.  

#### ProcessDependencyReference()
- Handles dependencies by fetching required data from previous executions.  


## Naming Conventions

### Test Scripts
- `Productwise or generic name`  
  - **Example:** `EPTL`  

### Function Libraries

### Application-Specific Function Libraries
- **Format:** `CLS.Functionality.<FunctionalityName>`  
  - **Example:** `CLS.Functionality.Alteration`  

### Generic Function Libraries
- **Format:** `Global.Lib.<LibraryName>`  
  - **Example:** `Global.Lib.DateTime`  


---

# Working with Test Data

Our framework uses a data-driven approach to separate test data from test logic. Test data is primarily stored in Excel files, making it easy for both technical and non-technical users to update.

## Controller File

The controller file determines which test cases to run during batch execution.

### Structure

| Test Case Name  | Platform | OS   | Environment | Requestor/Assigned To | TCID  | App Name | Functionality    | Product                 | Dependent Test Case Reference | Test Data Sheet Reference | Execute (Y/N) | ON_FAILURE | Defect (Y/N) | Defect ID | Duration (in sec) | Execution Status | Error Message if any | Comments/Remarks |
|----------------|---------|------|-------------|-----------------------|------|----------|-----------------|-------------------------|----------------------------|--------------------------|--------------|-----------|-------------|----------|-----------------|----------------|------------------|-----------------|
| Proposal creator | Web| window  | UAT         | Krishna                 | TC001 | CLS     | UnderWriting | Elite Plus Takaful Link | N/A                        | New Application         | N            |           |             |          |                 |                |                  |                 |

### Key Columns:
- **Test Case Name**: Name of the test case to be executed.
- **Platform**: Indicates whether the test is for Mobile, Web, or Desktop.
- **OS**: Operating system on which the test will be executed.
- **Environment**: Defines the execution environment (UAT, Production, etc.).
- **Requestor/Assigned To**: Person responsible for the test case.
- **TCID**: Unique test case identifier.
- **App Name**: Application under test.
- **Functionality**: The business functionality being validated.
- **Product**: The specific product under test.
- **Dependent Test Case Reference**: References any test cases that must be executed before this one.
- **Test Data Sheet Reference**: Specifies the test data file required for execution.
- **Execute (Y/N)**: Determines if the test case should be executed.
- **ON_FAILURE**: Defines the action to be taken on failure.
- **Defect (Y/N)**: Specifies if a defect is logged.
- **Defect ID**: Stores the defect ID if applicable.
- **Duration (in sec)**: Execution time of the test case.
- **Execution Status**: Final result of the test case execution.
- **Error Message if any**: Captures error details.
- **Comments/Remarks**: Any additional notes related to execution.

### Purpose
The controller file is used to manage and control test executions, ensuring dependencies, execution conditions, and reporting are properly handled.


## Test Data Organization

1. **Application/Functionality-Specific Test Data**: Tailored for specific applications (e.g., CLS)

### Sample Test Data Format

```mermaid
graph TD
    A[Test Data Excel File] --> B[Sheet 1: ProposalVerification]
    A --> C[Sheet 2: UnderWriting]
    A --> D[Sheet 3: PolicyVerification]
    B --> E[Multiple Test Cases with Different Data Sets]
```

## Data Considerations

* Keep sensitive data secured or parameterized
* Use descriptive column names
* Add comments for complex data fields
* Consider data dependencies between test cases

---

# Function Libraries

Function libraries contain reusable code organized by business functionality. Each business module typically has its own function library class.

## Creating Function Libraries

1. Create one VBScript class per functionality
2. Implement functions for each page or logical section
3. Create an end-to-end function that orchestrates the flow

## Sample Function Library

```vbscript
' Function Library: PolicyFunctions.vbs
Class PolicyFunctions

    ' Login to the application
    Public Function Login(username, password)
        ' Implementation details
        ' ...
    End Function

    ' Navigate to Policy Creation
    Public Function NavigateToPolicyCreation()
        ' Implementation details
        ' ...
    End Function

    ' Create a new policy with the provided data
    Public Function CreateNewPolicy(policyData)
        ' Implementation details for policy creation
        ' ...
    End Function

    ' Verify that a policy was created successfully
    Public Function VerifyPolicyCreated(policyNumber)
        ' Verification logic
        ' ...
    End Function

    ' Log out from the application
    Public Function Logout()
        ' Implementation details
        ' ...
    End Function

End Class

' Create an instance of the class
Set PolicyFunctions = New PolicyFunctions
```

## Function Library Organization

```mermaid
graph TD
    A[Function Libraries] --> B[Generic Libraries]
    A --> C[Application-Specific Libraries]
    B --> D[Common Utilities]
    B --> E[Reporting Functions]
    B --> F[Data Handling Functions]
    C --> G[Login Functions]
    C --> H[Policy Functions]
    C --> I[Claims Functions]
```

---

# Batch Execution

The framework supports batch execution of test cases using controller files that specify which test cases to run.

## Controller File Setup

1. Create or update the controller Excel file
2. Mark test cases to execute with "Y" in the Execute column
3. Specify the relevant test data sheet for each test case

## Running a Batch

```vbscript
' Batch Execution Script
Option Explicit

' Load controller
Dim controller
Set controller = LoadTestData("..\\Test_Data\\Controller.xlsx", "TestCases")

' Iterate through test cases
For Each testCase In controller.Rows
    If testCase("Execute") = "Y" Then
        ExecuteTestCase testCase("TestCaseID"), testCase("TestDataSheet")
        UpdateControllerStatus testCase("TestCaseID"), GetTestStatus()
    End If
Next

' Generate summary report
GenerateSummaryReport
```

## CI/CT Integration

For continuous integration/continuous testing:

1. Configure batch files with appropriate parameters
2. Set up the CI/CT tool to trigger the batch execution
3. Configure report paths for result collection
4. Set up notification mechanisms for test results

---

# Test Reporting

The framework generates comprehensive reports in multiple formats to cater to different stakeholders.

## Report Types

1. **UFT One Reports**: Technical reports with detailed test steps and outcomes
2. **Word Evidence Reports**: Formal test evidence with screenshots for business users
3. **Excel Verification Reports**: Detailed verification records for specific test points

## Report Generation

Reports are automatically generated during test execution and stored in the appropriate folders under `Test_Reports`.

```mermaid
graph TD
    A[Test Execution] --> B[UFT One Technical Reports]
    A --> C[Word Evidence Reports]
    A --> D[Excel Verification Reports]
    B --> E[For QA Engineers]
    C --> F[For Business Users & Audit]
    D --> G[For Detailed Analysis]
```

## Report Features

* Timestamp for execution
* Pass/Fail status
* Error details when applicable
* Screenshots for critical steps
* Summary statistics for batch runs

---

# Example Test Cases

To help you understand how to use the framework effectively, we've included two example test cases:

## Example 1: Creating a New Policy

This example demonstrates how to create a new insurance policy using the framework.

### Test Data

The test data for this example is located in `Test_Data\App_Specific\PolicyData.xlsx` and includes:

- Customer details
- Policy type
- Coverage options
- Payment information

### Test Script

```vbscript
' Example Test Script: Policy_Creation.vbs
Option Explicit

' Load required libraries and repositories
LoadFunctionLibrary "..\\Function_Libraries\\Generic\\CommonFunctions.vbs"
LoadFunctionLibrary "..\\Function_Libraries\\App_Specific\\PolicyFunctions.vbs"
LoadObjectRepository "..\\Object_Repositories\\PolicyCreation.tsr"

' Initialize test
InitializeTest "Create New Policy"

' Load test data
Dim testData
Set testData = LoadTestData("..\\Test_Data\\App_Specific\\PolicyData.xlsx", "NewPolicy")

' Execute test steps
PolicyFunctions.Login testData("Username"), testData("Password")
PolicyFunctions.NavigateToPolicyCreation
PolicyFunctions.CreateNewPolicy testData
PolicyFunctions.VerifyPolicyCreated testData("PolicyNumber")
PolicyFunctions.Logout

' End test
EndTest
```

## Example 2: Policy Endorsement

This example shows how to process a policy endorsement for an existing policy.

### Test Data

The test data for this example is located in `Test_Data\App_Specific\EndorsementData.xlsx` and includes:

- Existing policy number
- Endorsement type
- Change details
- Effective date

### Test Script

```vbscript
' Example Test Script: Policy_Endorsement.vbs
Option Explicit

' Load required libraries and repositories
LoadFunctionLibrary "..\\Function_Libraries\\Generic\\CommonFunctions.vbs"
LoadFunctionLibrary "..\\Function_Libraries\\App_Specific\\EndorsementFunctions.vbs"
LoadObjectRepository "..\\Object_Repositories\\PolicyEndorsement.tsr"

' Initialize test
InitializeTest "Process Policy Endorsement"

' Load test data
Dim testData
Set testData = LoadTestData("..\\Test_Data\\App_Specific\\EndorsementData.xlsx", "StandardEndorsement")

' Execute test steps
EndorsementFunctions.Login testData("Username"), testData("Password")
EndorsementFunctions.SearchPolicy testData("PolicyNumber")
EndorsementFunctions.ProcessEndorsement testData
EndorsementFunctions.VerifyEndorsement testData("EndorsementNumber")
EndorsementFunctions.Logout

' End test
EndTest
```

---

# Troubleshooting

## Common Issues and Solutions

### Object Not Recognized

**Problem**: UFT One cannot find an object in the application.

**Solution**:
1. Check necessary add-ins are loaded
2. Update the Test objects with the unique properties
3. Check if the application has changed
4. if nothing works, pls raise a request to tool's vendor

### Test Data Issues

**Problem**: Test fails due to invalid or missing test data.

**Solution**:
1. Verify test data file existence and format
2. Check for missing required fields
3. Ensure data is appropriate for the test scenario

### Synchronization Issues

**Problem**: Test fails because it proceeds before the application is ready.

**Solution**:
1. Add appropriate wait statements
2. Use synchronization functions in the common library
3. Check application performance issues

## Reporting Issues

If you encounter issues:

1. Check error logs in the `Test_Reports` folder
2. Review screenshots captured during failure
3. Consult the framework support team

---

# FAQ

## General Questions

**Q: Can I use this framework for non-insurance applications?**

A: Yes, while initially designed for insurance applications, the framework is flexible enough to be used for any application that can be automated with UFT One.

**Q: How do I add a new application to the framework?**

A: Create application-specific folders in Object_Repositories, Function_Libraries, and Test_Data, then develop reusable functions and object repositories for the new application.


## Support

For additional questions or support, please contact:
- Framework Support Team: [Your Support Email]