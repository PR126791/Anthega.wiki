<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Home</h1>
<p>Welcome to the UFT One Test Automation Framework wiki! This documentation provides comprehensive guidance on using our test automation framework developed for insurance applications.</p>
<h2>About This Framework</h2>
<p>This framework was designed to automate testing for insurance applications, initially tailored for the CLS application but extensible to other applications. It follows a hybrid approach combining data-driven and keyword-driven methodologies to maximize reusability and maintainability.</p>
<h2>Quick Navigation</h2>
<ul>
<li><a href="https://claude.ai/chat/Framework-Overview">Framework Overview</a></li>
<li><a href="https://claude.ai/chat/Directory-Structure">Directory Structure</a></li>
<li><a href="https://claude.ai/chat/Getting-Started">Getting Started</a></li>
<li><a href="https://claude.ai/chat/Creating-Test-Scripts">Creating Test Scripts</a></li>
<li><a href="https://claude.ai/chat/Working-with-Test-Data">Working with Test Data</a></li>
<li><a href="https://claude.ai/chat/Function-Libraries">Function Libraries</a></li>
<li><a href="https://claude.ai/chat/Object-Repositories">Object Repositories</a></li>
<li><a href="https://claude.ai/chat/Batch-Execution">Batch Execution</a></li>
<li><a href="https://claude.ai/chat/Test-Reporting">Test Reporting</a></li>
<li><a href="https://claude.ai/chat/Example-Test-Cases">Example Test Cases</a></li>
<li><a href="https://claude.ai/chat/Troubleshooting">Troubleshooting</a></li>
<li><a href="https://claude.ai/chat/FAQ">FAQ</a></li>
</ul>
<h2>For New Users</h2>
<p>If you're new to this framework, we recommend starting with the <a href="https://claude.ai/chat/Framework-Overview">Framework Overview</a> and then proceeding to the <a href="https://claude.ai/chat/Getting-Started">Getting Started</a> guide.</p>
<hr>
<h1>Framework Overview</h1>
<h2>Architecture</h2>
<p>Our UFT One Test Automation Framework follows a modular architecture that separates test scripts, test data, function libraries, and object repositories. This separation enables better maintainability and reusability of components.</p>
<pre><code class="language-mermaid">graph TD
    A[Test Controller] --&gt; B[Test Scripts]
    B --&gt; C[Function Libraries]
    B --&gt; D[Test Data]
    C --&gt; E[Object Repositories]
    B --&gt; F[Test Reports]
    subgraph "Execution Flow"
    A --&gt; G[Batch Execution]
    G --&gt; H[CI/CT Integration]
    end
</code></pre>
<h2>Key Features</h2>
<ul>
<li><strong>Modular Design</strong>: Clear separation of test scripts, test data, and function libraries</li>
<li><strong>Reusable Components</strong>: Functions organized by business functionality</li>
<li><strong>Flexible Data Management</strong>: Support for both generic and application-specific test data</li>
<li><strong>Comprehensive Reporting</strong>: Technical reports, business-friendly evidence, and verification details</li>
<li><strong>Batch Execution</strong>: Capability to run multiple test cases in sequence</li>
<li><strong>CI/CT Integration</strong>: Support for automated execution in CI/CT pipelines</li>
<li><strong>Error Handling</strong>: Detailed error reporting with screenshots for troubleshooting</li>
</ul>
<h2>Design Principles</h2>
<ol>
<li><strong>Separation of Concerns</strong>: Keep test data, test logic, and object identification separate</li>
<li><strong>Reusability</strong>: Create modular functions that can be reused across test cases</li>
<li><strong>Maintainability</strong>: Minimize the impact of UI changes on test scripts</li>
<li><strong>Readability</strong>: Write clear, self-documenting code with proper naming conventions</li>
<li><strong>Extensibility</strong>: Design to accommodate new applications and features easily</li>
</ol>
<hr>
<h1>Directory Structure</h1>
<p>The framework follows a well-organized directory structure that helps maintain clarity and separation of components:</p>
<pre><code>eTiQa_Test_Automation/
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
</code></pre>
<h2>Folder Descriptions</h2>
<h3>Test_Scripts</h3>
<p>Contains test scripts organized by application. Each script represents a specific test case or business scenario and leverages function libraries for implementation details.</p>
<h3>Test_Data</h3>
<p>Stores all test data files including:</p>
<ul>
<li>Controller files for batch execution</li>
<li>Generic test data usable across applications</li>
<li>Application-specific test data</li>
</ul>
<h3>Test_Reports</h3>
<p>Houses different types of reports generated after test execution:</p>
<ul>
<li>UFT One technical reports for QA engineers</li>
<li>Word documents as formal test evidence</li>
<li>Excel reports with verification details</li>
</ul>
<h3>Function_Libraries</h3>
<p>Contains reusable functions organized into:</p>
<ul>
<li>Generic libraries with common utilities</li>
<li>Application-specific libraries with business functions</li>
</ul>
<h3>Object_Repositories</h3>
<p>Stores application-specific object repositories that define UI element properties for UFT One to recognize.</p>
<h3>Batch_Files</h3>
<p>Contains configuration files for:</p>
<ul>
<li>Batch execution of test scripts</li>
<li>CI/CT integration settings</li>
</ul>
<hr>
<h1>Getting Started</h1>
<h2>Prerequisites</h2>
<p>Before using the framework, ensure you have:</p>
<ul>
<li>UFT One installed (version 14.0 or higher recommended)</li>
<li>Basic understanding of VBScript</li>
<li>Access credentials for the application under test</li>
<li>Clear understanding of the business functionality to be automated</li>
</ul>
<h2>Setup Instructions</h2>
<ol>
<li><strong>Clone Repository</strong>: Get the framework from the source repository</li>
<li><strong>Configure Environment</strong>: Set up any necessary environment variables</li>
<li><strong>Update Paths</strong>: Modify file paths in scripts if needed</li>
<li><strong>Review Test Data</strong>: Understand the test data structure and samples</li>
</ol>
<h2>Your First Test Case</h2>
<p>Follow these steps to create your first test case:</p>
<ol>
<li>Understand the business functionality to be automated</li>
<li>Identify reusable components and functions</li>
<li>Create necessary function libraries for the application</li>
<li>Set up object repositories for the application's UI elements</li>
<li>Prepare test data in the appropriate format</li>
<li>Create the test script using existing function libraries</li>
<li>Add the test case to the controller file</li>
<li>Execute and verify results</li>
</ol>
<pre><code class="language-mermaid">graph TD
    A[Understand Business Requirements] --&gt; B[Identify Reusable Components]
    B --&gt; C[Create Function Libraries]
    B --&gt; D[Set Up Object Repositories]
    B --&gt; E[Prepare Test Data]
    C --&gt; F[Create Test Script]
    D --&gt; F
    E --&gt; F
    F --&gt; G[Add to Controller File]
    G --&gt; H[Execute and Verify]
</code></pre>
<hr>
<h1>Creating Test Scripts</h1>
<p>Test scripts are the entry point for test execution. They coordinate the use of function libraries, test data, and object repositories to implement specific test scenarios.</p>
<h2>Best Practices</h2>
<ol>
<li><strong>One script per business scenario</strong>: Each test script should focus on a single business scenario</li>
<li><strong>Minimal code in test scripts</strong>: Use function libraries for implementation details</li>
<li><strong>Clear naming convention</strong>: Use descriptive names that reflect the business scenario</li>
<li><strong>Error handling</strong>: Implement proper error handling for graceful failures</li>
</ol>
<h2>Script Structure</h2>
<pre><code class="language-vbscript">' Test Script: CreateNewPolicy.vbs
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
If Err.Number &lt;&gt; 0 Then
    ReportFailure "Test failed with error: " &amp; Err.Description
Else
    ReportSuccess "Test completed successfully"
End If

' End test
EndTest
</code></pre>
<h2>Naming Conventions</h2>
<ul>
<li><strong>Test Scripts</strong>: <code>[Functionality]_[Scenario].vbs</code> (e.g., <code>Policy_Creation.vbs</code>)</li>
<li><strong>Function Libraries</strong>: <code>[Module]Functions.vbs</code> (e.g., <code>PolicyFunctions.vbs</code>)</li>
<li><strong>Object Repositories</strong>: <code>[Module].tsr</code> (e.g., <code>PolicyCreation.tsr</code>)</li>
</ul>
<hr>
<h1>Working with Test Data</h1>
<p>Our framework uses a data-driven approach to separate test data from test logic. Test data is primarily stored in Excel files, making it easy for both technical and non-technical users to update.</p>
<h2>Controller File</h2>
<p>The controller file determines which test cases to run during batch execution.</p>
<h3>Structure</h3>

Test Case ID | Test Case Description | Execute (Y/N) | Test Data Sheet | Status | Execution Time | Error Details
-- | -- | -- | -- | -- | -- | --
TC001 | Create New Policy | Y | PolicyData |   |   |  
TC002 | Policy Endorsement | N | EndorsementData |   |   |  


<h2>Test Data Organization</h2>
<p>There are two types of test data files:</p>
<ol>
<li><strong>Generic Test Data</strong>: Reusable across applications (e.g., customer profiles, common configuration)</li>
<li><strong>Application-Specific Test Data</strong>: Tailored for specific applications (e.g., policy details)</li>
</ol>
<h3>Sample Test Data Format</h3>
<pre><code class="language-mermaid">graph TD
    A[Test Data Excel File] --&gt; B[Sheet 1: New Policy]
    A --&gt; C[Sheet 2: Policy Renewal]
    A --&gt; D[Sheet 3: Endorsement]
    B --&gt; E[Multiple Test Cases with Different Data Sets]
</code></pre>
<h2>Data Considerations</h2>
<ul>
<li>Keep sensitive data secured or parameterized</li>
<li>Use descriptive column names</li>
<li>Add comments for complex data fields</li>
<li>Consider data dependencies between test cases</li>
</ul>
<hr>
<h1>Function Libraries</h1>
<p>Function libraries contain reusable code organized by business functionality. Each business module typically has its own function library class.</p>
<h2>Creating Function Libraries</h2>
<ol>
<li>Create one VBScript class per functionality</li>
<li>Implement functions for each page or logical section</li>
<li>Create an end-to-end function that orchestrates the flow</li>
</ol>
<h2>Sample Function Library</h2>
<pre><code class="language-vbscript">' Function Library: PolicyFunctions.vbs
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
</code></pre>
<h2>Function Library Organization</h2>
<pre><code class="language-mermaid">graph TD
    A[Function Libraries] --&gt; B[Generic Libraries]
    A --&gt; C[Application-Specific Libraries]
    B --&gt; D[Common Utilities]
    B --&gt; E[Reporting Functions]
    B --&gt; F[Data Handling Functions]
    C --&gt; G[Login Functions]
    C --&gt; H[Policy Functions]
    C --&gt; I[Claims Functions]
</code></pre>
<hr>
<h1>Object Repositories</h1>
<p>Object repositories store the UI element definitions for the application under test, making it easier to maintain scripts when the UI changes.</p>
<h2>Creating Object Repositories</h2>
<ol>
<li>Use UFT One's Object Repository Manager to capture application objects</li>
<li>Organize objects by page or functional area</li>
<li>Use descriptive names that reflect the purpose of each object</li>
</ol>
<h2>Best Practices</h2>
<ol>
<li><strong>Naming Convention</strong>: Use descriptive names (e.g., <code>btn_CreatePolicy</code>, <code>txt_PolicyNumber</code>)</li>
<li><strong>Smart Identification</strong>: Configure smart identification properties for dynamic objects</li>
<li><strong>Maintenance</strong>: Regularly update repositories as the application changes</li>
<li><strong>Reusability</strong>: Share common objects across repositories when appropriate</li>
</ol>
<h2>Sample Object Structure</h2>
<pre><code class="language-mermaid">graph TD
    A[Object Repository] --&gt; B[Login Page]
    A --&gt; C[Policy Creation Page]
    A --&gt; D[Customer Details Page]
    B --&gt; E[txt_Username]
    B --&gt; F[txt_Password]
    B --&gt; G[btn_Login]
    C --&gt; H[btn_NewPolicy]
    C --&gt; I[dropdown_PolicyType]
    C --&gt; J[btn_Submit]
</code></pre>
<hr>
<h1>Batch Execution</h1>
<p>The framework supports batch execution of test cases using controller files that specify which test cases to run.</p>
<h2>Controller File Setup</h2>
<ol>
<li>Create or update the controller Excel file</li>
<li>Mark test cases to execute with "Y" in the Execute column</li>
<li>Specify the relevant test data sheet for each test case</li>
</ol>
<h2>Running a Batch</h2>
<pre><code class="language-vbscript">' Batch Execution Script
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
</code></pre>
<h2>CI/CT Integration</h2>
<p>For continuous integration/continuous testing:</p>
<ol>
<li>Configure batch files with appropriate parameters</li>
<li>Set up the CI/CT tool to trigger the batch execution</li>
<li>Configure report paths for result collection</li>
<li>Set up notification mechanisms for test results</li>
</ol>
<hr>
<h1>Test Reporting</h1>
<p>The framework generates comprehensive reports in multiple formats to cater to different stakeholders.</p>
<h2>Report Types</h2>
<ol>
<li><strong>UFT One Reports</strong>: Technical reports with detailed test steps and outcomes</li>
<li><strong>Word Evidence Reports</strong>: Formal test evidence with screenshots for business users</li>
<li><strong>Excel Verification Reports</strong>: Detailed verification records for specific test points</li>
</ol>
<h2>Report Generation</h2>
<p>Reports are automatically generated during test execution and stored in the appropriate folders under <code>Test_Reports</code>.</p>
<pre><code class="language-mermaid">graph TD
    A[Test Execution] --&gt; B[UFT One Technical Reports]
    A --&gt; C[Word Evidence Reports]
    A --&gt; D[Excel Verification Reports]
    B --&gt; E[For QA Engineers]
    C --&gt; F[For Business Users &amp; Audit]
    D --&gt; G[For Detailed Analysis]
</code></pre>
<h2>Report Features</h2>
<ul>
<li>Timestamp for execution</li>
<li>Pass/Fail status</li>
<li>Error details when applicable</li>
<li>Screenshots for critical steps</li>
<li>Summary statistics for batch runs</li>
</ul>
<hr>
<h1>Example Test Cases</h1>
<p>To help you understand how to use the framework effectively, we've included two example test cases:</p>
<h2>Example 1: Creating a New Policy</h2>
<p>This example demonstrates how to create a new insurance policy using the framework.</p>
<h3>Test Data</h3>
<p>The test data for this example is located in <code>Test_Data\App_Specific\PolicyData.xlsx</code> and includes:</p>
<ul>
<li>Customer details</li>
<li>Policy type</li>
<li>Coverage options</li>
<li>Payment information</li>
</ul>
<h3>Test Script</h3>
<pre><code class="language-vbscript">' Example Test Script: Policy_Creation.vbs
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
</code></pre>
<h2>Example 2: Policy Endorsement</h2>
<p>This example shows how to process a policy endorsement for an existing policy.</p>
<h3>Test Data</h3>
<p>The test data for this example is located in <code>Test_Data\App_Specific\EndorsementData.xlsx</code> and includes:</p>
<ul>
<li>Existing policy number</li>
<li>Endorsement type</li>
<li>Change details</li>
<li>Effective date</li>
</ul>
<h3>Test Script</h3>
<pre><code class="language-vbscript">' Example Test Script: Policy_Endorsement.vbs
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
</code></pre>
<hr>
<h1>Troubleshooting</h1>
<h2>Common Issues and Solutions</h2>
<h3>Object Not Recognized</h3>
<p><strong>Problem</strong>: UFT One cannot find an object in the application.</p>
<p><strong>Solution</strong>:</p>
<ol>
<li>Update the object repository with the current properties</li>
<li>Check if the application has changed</li>
<li>Use smart identification or descriptive programming as alternatives</li>
</ol>
<h3>Test Data Issues</h3>
<p><strong>Problem</strong>: Test fails due to invalid or missing test data.</p>
<p><strong>Solution</strong>:</p>
<ol>
<li>Verify test data file existence and format</li>
<li>Check for missing required fields</li>
<li>Ensure data is appropriate for the test scenario</li>
</ol>
<h3>Synchronization Issues</h3>
<p><strong>Problem</strong>: Test fails because it proceeds before the application is ready.</p>
<p><strong>Solution</strong>:</p>
<ol>
<li>Add appropriate wait statements</li>
<li>Use synchronization functions in the common library</li>
<li>Check application performance issues</li>
</ol>
<h2>Reporting Issues</h2>
<p>If you encounter issues:</p>
<ol>
<li>Check error logs in the <code>Test_Reports</code> folder</li>
<li>Review screenshots captured during failure</li>
<li>Consult the framework support team</li>
</ol>
<hr>
<h1>FAQ</h1>
<h2>General Questions</h2>
<p><strong>Q: Can I use this framework for non-insurance applications?</strong></p>
<p>A: Yes, while initially designed for insurance applications, the framework is flexible enough to be used for any application that can be automated with UFT One.</p>
<p><strong>Q: How do I add a new application to the framework?</strong></p>
<p>A: Create application-specific folders in Object_Repositories, Function_Libraries, and Test_Data, then develop reusable functions and object repositories for the new application.</p>
<h2>Technical Questions</h2>
<p><strong>Q: How do I handle dynamic objects that change properties?</strong></p>
<p>A: Use smart identification in UFT One or implement descriptive programming techniques in your function libraries.</p>
<p><strong>Q: Can I run tests in parallel?</strong></p>
<p>A: Yes, with some configuration. Modify the batch execution mechanism to launch multiple UFT One instances with different test cases.</p>
<p><strong>Q: How do I integrate with our CI/CT pipeline?</strong></p>
<p>A: Use the batch files in the Batch_Files folder, which are designed to be triggered by CI/CT tools. Configure the tool to execute these batch files and collect the reports.</p>
<h2>Support</h2>
<p>For additional questions or support, please contact:</p>
<ul>
<li>Framework Support Team: [Your Support Email]</li>
<li>Internal Wiki: [Your Wiki URL]</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Home

Welcome to the UFT One Test Automation Framework wiki! This documentation provides comprehensive guidance on using our test automation framework developed for insurance applications.

## About This Framework

This framework was designed to automate testing for insurance applications, initially tailored for the CLS application but extensible to other applications. It follows a hybrid approach combining data-driven and keyword-driven methodologies to maximize reusability and maintainability.

## Quick Navigation

* [[Framework Overview](https://claude.ai/chat/Framework-Overview)](Framework-Overview)
* [[Directory Structure](https://claude.ai/chat/Directory-Structure)](Directory-Structure)
* [[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started)
* [[Creating Test Scripts](https://claude.ai/chat/Creating-Test-Scripts)](Creating-Test-Scripts)
* [[Working with Test Data](https://claude.ai/chat/Working-with-Test-Data)](Working-with-Test-Data)
* [[Function Libraries](https://claude.ai/chat/Function-Libraries)](Function-Libraries)
* [[Object Repositories](https://claude.ai/chat/Object-Repositories)](Object-Repositories)
* [[Batch Execution](https://claude.ai/chat/Batch-Execution)](Batch-Execution)
* [[Test Reporting](https://claude.ai/chat/Test-Reporting)](Test-Reporting)
* [[Example Test Cases](https://claude.ai/chat/Example-Test-Cases)](Example-Test-Cases)
* [[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting)
* [[FAQ](https://claude.ai/chat/FAQ)](FAQ)

## For New Users

If you're new to this framework, we recommend starting with the [[Framework Overview](https://claude.ai/chat/Framework-Overview)](Framework-Overview) and then proceeding to the [[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started) guide.

---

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

---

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