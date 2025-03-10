<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Home</h1>
<p>Welcome to the UFT One Test Automation Framework wiki! This documentation provides comprehensive guidance on using our test automation framework developed for insurance applications.</p>
<h2>About This Framework</h2>
<p>This framework was designed to automate testing for insurance applications, initially tailored for the CLS application but extensible to other applications. It follows a hybrid approach combining data-driven and keyword-driven methodologies to maximize reusability and maintainability.</p>


# eTiQa Test Automation Framework

## Overview
The **eTiQa Test Automation Framework** is designed specifically for automating the **CLS Application** but can be extended for other applications. It provides a structured approach to test automation using **UFT One**.

## How It Works
Users need a **clear business understanding** before automating functionalities. The framework follows a structured approach:  

1️⃣ **Create Function Libraries** for functionalities  
2️⃣ **Write Reusable Functions** inside VBScript classes  
3️⃣ **Define Test Data** (single sheet or per functionality)  
4️⃣ **Set Up Controller File** to manage test execution  
5️⃣ **Run Tests and Review Reports**  

📌 Navigate through the sidebar to explore detailed documentation.


# Framework Overview

## Architecture

Our UFT One Test Automation Framework follows a modular architecture that separates test scripts, test data, function libraries, and object repositories. This separation enables better maintainability and reusability of components.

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
* **Reusable Components**: Functions organized by business functionality
* **Flexible Data Management**: Support for both generic and application-specific test data
* **Comprehensive Reporting**: Technical reports, business-friendly evidence, and verification details
* **Batch Execution**: Capability to run multiple test cases in sequence
* **CI/CT Integration**: Support for automated execution in CI/CT pipelines
* **Error Handling**: Detailed error reporting with screenshots for troubleshooting

## Design Principles

1. **Separation of Concerns**: Keep test data, test logic, and object identification separate
2. **Reusability**: Create modular functions that can be reused across test cases
3. **Maintainability**: Minimize the impact of UI changes on test scripts
4. **Readability**: Write clear, self-documenting code with proper naming conventions
5. **Extensibility**: Design to accommodate new applications and features easily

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

Stores application-specific object repositories that define UI element properties for UFT One to recognize.

### Batch_Files

Contains configuration files for:
- Batch execution of test scripts
- CI/CT integration settings

---

# Getting Started

## Prerequisites

Before using the framework, ensure you have:

* UFT One installed (version 14.0 or higher recommended)
* Basic understanding of VBScript
* Access credentials for the application under test
* Clear understanding of the business functionality to be automated

## Setup Instructions

1. **Clone Repository**: Get the framework from the source repository
2. **Configure Environment**: Set up any necessary environment variables
3. **Update Paths**: Modify file paths in scripts if needed
4. **Review Test Data**: Understand the test data structure and samples

## Your First Test Case

Follow these steps to create your first test case:

1. Understand the business functionality to be automated
2. Identify reusable components and functions
3. Create necessary function libraries for the application
4. Set up object repositories for the application's UI elements
5. Prepare test data in the appropriate format
6. Create the test script using existing function libraries
7. Add the test case to the controller file
8. Execute and verify results

```mermaid
graph TD
    A[Understand Business Requirements] --> B[Identify Reusable Components]
    B --> C[Create Function Libraries]
    B --> D[Set Up Object Repositories]
    B --> E[Prepare Test Data]
    C --> F[Create Test Script]
    D --> F
    E --> F
    F --> G[Add to Controller File]
    G --> H[Execute and Verify]
```

# Creating Test Scripts

Test scripts are the entry point for test execution. They coordinate the use of function libraries, test data, and object repositories to implement specific test scenarios.

## Best Practices

1. **One script per business scenario**: Each test script should focus on a single business scenario
2. **Minimal code in test scripts**: Use function libraries for implementation details
3. **Clear naming convention**: Use descriptive names that reflect the business scenario
4. **Error handling**: Implement proper error handling for graceful failures

## Script Structure

```vbscript
' Test Script: CreateNewPolicy.vbs
Option Explicit

' Load function libraries
LoadFunctionLibrary "..\\Function_Libraries\\Generic\\CommonFunctions.vbs"
LoadFunctionLibrary "..\\Function_Libraries\\App_Specific\\PolicyFunctions.vbs"

' Load object repositories
LoadObjectRepository "..\\Object_Repositories\\PolicyCreation.tsr"

' Initialize reporting
InitializeReport "Create New Policy Test"

' Error handling
On Error Resume Next

' Load test data
Dim testData
Set testData = LoadTestData("..\\Test_Data\\App_Specific\\PolicyData.xlsx", "NewPolicy")

' Execute test
PolicyFunctions.Login testData("Username"), testData("Password")
PolicyFunctions.NavigateToPolicyCreation
PolicyFunctions.CreateNewPolicy testData
PolicyFunctions.VerifyPolicyCreated testData("PolicyNumber")
PolicyFunctions.Logout

' Check for errors and report
If Err.Number <> 0 Then
    ReportFailure "Test failed with error: " & Err.Description
Else
    ReportSuccess "Test completed successfully"
End If

' End test
EndTest
```

## Naming Conventions

* **Test Scripts**: `[Functionality]_[Scenario].vbs` (e.g., `Policy_Creation.vbs`)
* **Function Libraries**: `[Module]Functions.vbs` (e.g., `PolicyFunctions.vbs`)
* **Object Repositories**: `[Module].tsr` (e.g., `PolicyCreation.tsr`)

---

# Working with Test Data

Our framework uses a data-driven approach to separate test data from test logic. Test data is primarily stored in Excel files, making it easy for both technical and non-technical users to update.

## Controller File

The controller file determines which test cases to run during batch execution.

### Structure

| Test Case ID | Test Case Description | Execute (Y/N) | Test Data Sheet | Status | Execution Time | Error Details |
|--------------|----------------------|--------------|----------------|--------|----------------|--------------|
| TC001        | Create New Policy    | Y            | PolicyData     |        |                |              |
| TC002        | Policy Endorsement   | N            | EndorsementData|        |                |              |

## Test Data Organization

There are two types of test data files:

1. **Generic Test Data**: Reusable across applications (e.g., customer profiles, common configuration)
2. **Application-Specific Test Data**: Tailored for specific applications (e.g., policy details)

### Sample Test Data Format

```mermaid
graph TD
    A[Test Data Excel File] --> B[Sheet 1: New Policy]
    A --> C[Sheet 2: Policy Renewal]
    A --> D[Sheet 3: Endorsement]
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

# Object Repositories

Object repositories store the UI element definitions for the application under test, making it easier to maintain scripts when the UI changes.

## Creating Object Repositories

1. Use UFT One's Object Repository Manager to capture application objects
2. Organize objects by page or functional area
3. Use descriptive names that reflect the purpose of each object

## Best Practices

1. **Naming Convention**: Use descriptive names (e.g., `btn_CreatePolicy`, `txt_PolicyNumber`)
2. **Smart Identification**: Configure smart identification properties for dynamic objects
3. **Maintenance**: Regularly update repositories as the application changes
4. **Reusability**: Share common objects across repositories when appropriate

## Sample Object Structure

```mermaid
graph TD
    A[Object Repository] --> B[Login Page]
    A --> C[Policy Creation Page]
    A --> D[Customer Details Page]
    B --> E[txt_Username]
    B --> F[txt_Password]
    B --> G[btn_Login]
    C --> H[btn_NewPolicy]
    C --> I[dropdown_PolicyType]
    C --> J[btn_Submit]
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
1. Update the object repository with the current properties
2. Check if the application has changed
3. Use smart identification or descriptive programming as alternatives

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

## Technical Questions

**Q: How do I handle dynamic objects that change properties?**

A: Use smart identification in UFT One or implement descriptive programming techniques in your function libraries.

**Q: Can I run tests in parallel?**

A: Yes, with some configuration. Modify the batch execution mechanism to launch multiple UFT One instances with different test cases.

**Q: How do I integrate with our CI/CT pipeline?**

A: Use the batch files in the Batch_Files folder, which are designed to be triggered by CI/CT tools. Configure the tool to execute these batch files and collect the reports.

## Support

For additional questions or support, please contact:
- Framework Support Team: [Your Support Email]
- Internal Wiki: [Your Wiki URL]