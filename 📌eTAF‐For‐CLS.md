Welcome to the UFT One Test Automation Framework wiki! This documentation provides comprehensive guidance on using our test automation framework developed for insurance applications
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
' Create an instance of the class
'Dim UW
Set UW=Nothing
Set UW=New UnderWriting
Set ST=New StatusTrack



'*********************************************
' Class Name : StatusTrack
' Purpose    : Manages the navigation and operations related to the "Status Track" section in the application
' Author Information:
'   - Author          : Krishna
'   - Created On      : 01-Mar-2025
'   - Last Modified By: Krishna
'   - Last Modified On: 01-Mar-2025
' Change Log    :
'   | Version | Date       | Author        | Comments                             |
'   |---------|------------|---------------|--------------------------------------|
'   | 1.0     | 01-Mar-25  | Krishna       | Initial creation of the StatusTrack class |
'********************END*************************

Class StatusTrack
    '*********************************************
    ' Function Name : UWStatusTrack
    ' Purpose       : Navigates to the "Status Track" work area, performs search operations, and verifies the "Underwriting Status Track" functionality
    ' Parameters    : None
    ' Returns       : None
    ' Author Information:
    '   - Author          : Krishna
    '   - Created On      : 01-Mar-2025
    '   - Last Modified By: Krishna
    '   - Last Modified On: 01-Mar-2025
    ' Change Log    :
    '   | Version | Date       | Author        | Comments                             |
    '   |---------|------------|---------------|--------------------------------------|
    '   | 1.0     | 01-Mar-25  | Krishna       | Initial creation of the function     |
    ' Usage Example : 
    '   Dim obj
    '   Set obj = New StatusTrack
    '   obj.UWStatusTrack
    '********************END*************************

    public Default Function UWStatusTrack()
        ' Define the navigation path for the "Status Track" section
        navigationpath = "Common;Status Track"

        ' Navigate to the specified work area using the navigation path
        cls.NavigateToWorkArea navigationpath

        ' Select the proposal/policy from the dropdown using the provided data
        cls.GetPage.WebList("html id==strPropPolSelect").Select data.GetDataByField("Select Proposal/Policy")

        ' Click on the "Search Proposal" link
        cls.GetPage.Link("html id==searchProposal").Click

        ' Enter the proposal number in the text field
        cls.GetPage.WebEdit("html id==strPropNbr").Set data.GetDataByField("Proposal No")

        ' Click on the "Search" button to initiate the search
        cls.GetPage.Link("name==Search").Click
        wait 5
        ' Capture a status screenshot for the search operation
        report.StatusWithScreenShot "info", "search proposal"

        ' Create a description object to identify the proposal link in the search results
        Set odes = Description.Create
        odes.Add "micclass", "Link"
        odes.Add "xpath", "//TABLE[@id='results']/TBODY[1]/TR[2]/TD[1]/A[1]"

        ' Retrieve the proposal link object and perform actions on it
        Set oSelect = cls.GetPage().WebTable("html id==results").ChildObjects(odes)

        ' Highlight the proposal link
        oSelect(0).Highlight

        ' Click on the proposal link to open its details
        oSelect(0).Click

        ' Click on the second "Search" button to confirm navigation
        cls.GetPage.Link("name==Search", "index==1").Click

        ' Capture a status screenshot for the underwriting status track operation
        report.StatusWithScreenShot "info", "uw status track"
    End Function
End Class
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

## Example 1: Creating a  script to deal with underwriting

### Test Data

The test data for this example is located in `Test_Data\CLS\Controller.xlsx` and includes:

- Controller
- UW sheet to store data related to underwriting

### Driver Test Script

```vbscript
' Declare variables
Dim Flows, flowKey, flowArray, i
Set Flows = CreateObject("Scripting.Dictionary")
Set TestDataSheets = CreateObject("Scripting.Dictionary")

' Define the  possible flows
Flows.Add "flow1", Array("ProposalVerification", "Underwriting","Payment", "PolicyGeneration", "PolicyVerification")
Flows.Add "flow2", Array("Payment", "PolicyGeneration", "PolicyVerification")
Flows.Add "flow3", Array("Payment", "PolicyGeneration", "PolicyVerification", "Alterations")
Flows.Add "flow4", Array("Minor Alterations","Major Alterations")
Flows.Add "flow5", Array("ProposalVerification")

' Define test data sheets for each functionality
TestDataSheets.Add "ProposalVerification", "Proposal Verification"
TestDataSheets.Add "Underwriting", "UW"
TestDataSheets.Add "Payment", "RV"
TestDataSheets.Add "PolicyGenerator", "GeneratePolicy"
TestDataSheets.Add "PolicyVerification", "TestDataSheet5"
TestDataSheets.Add "Minor Alterations", "Minor Alterations"
TestDataSheets.Add "Major Alterations", "Minor Alterations"

' Set file paths for controller Excel file and reports folder
Set fso = CreateObject("Scripting.FileSystemObject")
Set testdatafilepath=fso.GetFile(environment("TestDir")&"\..\..\Test_Data\CLS\Controller.xlsx")
ENVIRONMENT("CONTROLLER_EXCEL_FILE_PATH")=testdatafilepath.ParentFolder&"\Controller.xlsx"
ENVIRONMENT("CONTROLLER_EXCEL_SHEET_NAME")="Controller$"

Set fso = CreateObject("Scripting.FileSystemObject")
Set ReportsFolderpath=fso.GetFolder(environment("TestDir")&"\..\..\Test_Reports\CLS\")
ReportsFolder= ReportsFolderpath.ParentFolder&"\CLS"
ENVIRONMENT("REPORTS_FOLDER")=ReportsFolder
filepath =ENVIRONMENT("CONTROLLER_EXCEL_FILE_PATH")
sheetname = ENVIRONMENT("CONTROLLER_EXCEL_SHEET_NAME")

    ' Create and open database connection
    Dim conn
    Set conn = CreateObject("ADODB.Connection")
    conn.ConnectionString = "Provider=Microsoft.ACE.OLEDB.12.0;Data Source=" & filepath & ";Extended Properties='Excel 12.0 Xml;HDR=YES;IMEX=1';"
    conn.Open

    ' Get recordset based on query
    Dim rs
    Set rs = GetRecordset(sheetname)

    ProcessRecords rs


'*********************************************
' Function Name : GetRecordset
' Purpose       : Retrieves a recordset from an Excel sheet based on a specific query
' Parameters    : 
'   - sheetname (String): Name of the Excel sheet to query
' Returns       : ADODB.Recordset - The recordset retrieved from the Excel sheet
' Author Information:
'   - Author          : Krishna
'   - Created On      : 01-Mar-2025
'   - Last Modified By: Krishna
'   - Last Modified On: 01-Mar-2025
' Change Log    :
'   | Version | Date       | Author    | Comments                             |
'   |---------|------------|-----------|-------------------------------------|
'   | 1.0     | 01-Mar-25  | Krishna   | Initial creation of the function    |
'********************END*************************

Function GetRecordset(sheetname)
    Dim query
    ' Construct SQL query to filter records based on certain conditions
    query = "SELECT * FROM [" & sheetname & "A4:Z100] WHERE [Execute (Y/N)] = 'Y' AND [App Name] = 'CLS'"
    conn.Close ' Close any existing connection
    ' Retrieve a disconnected recordset using the specified query and file path
    Set GetRecordset = data.GetExcelFileAsDisconnectedRecordSet(Environment("CONTROLLER_EXCEL_FILE_PATH"), query)
End Function

'*********************************************
' Subroutine Name : ProcessRecords
' Purpose         : Processes records from the provided recordset and performs relevant actions
' Parameters      : 
'   - rs (ADODB.Recordset): The recordset containing records to process
' Returns         : None
' Author Information:
'   - Author          : Krishna
'   - Created On      : 01-Mar-2025
'   - Last Modified By: Krishna
'   - Last Modified On: 01-Mar-2025
' Change Log      :
'   | Version | Date       | Author    | Comments                             |
'   |---------|------------|-----------|-------------------------------------|
'   | 1.0     | 01-Mar-25  | Krishna   | Initial creation of the subroutine  |
'********************END*************************

Sub ProcessRecords(rs)
    Do Until rs.EOF ' Loop through the recordset until the end
        Dim functionality, dependencyReference, testDataSheet, tcid, product, executionFolder, prevTCID, prevProduct
        ' Retrieve field values from the recordset
        functionality = rs.Fields("Functionality").Value
        dependencyReference = rs.Fields("Dependent Test Case Reference").Value
        tcid = rs.Fields("TCID").Value
        product = rs.Fields("Product").Value
        ' Store values in environment variables
        Environment("TC_ID") = tcid
        Environment("PRODUCT_NAME") = tcid
        ON_FAILURE = rs.Fields("ON_FAILURE").Value
        ' Set up folder structure for reporting
        executionFolder = folderManager.SetupReportFolders(ENVIRONMENT("REPORTS_FOLDER"), tcid)
        environment("CURRENT_EXECUTION_TIMESTAMP_FOLDER") = executionFolder

        ' Execute the action defined by the functionality and handle failure scenarios
        ExecuteAction functionality, ON_FAILURE

        ' Move to the next record in the recordset
        rs.MoveNext
    Loop
End Sub


' Subroutine to create a verification Excel file for a specific functionality
'*********************************************
' Function Name : CreateVerificationExcel
' Purpose       : Creates a verification Excel file for a given functionality and sets its path
' Parameters    : 
'   - functionality (String): The name of the functionality for which the Excel file is created
' Returns       : None
' Author Information:
'   - Author          : Krishna
'   - Created On      : 01-Mar-2025
'   - Last Modified By: Krishna
'   - Last Modified On: 01-Mar-2025
' Change Log    :
'   | Version | Date       | Author    | Comments                             |
'   |---------|------------|-----------|-------------------------------------|
'   | 1.0     | 01-Mar-25  | Krishna   | Initial creation of the function    |
'********************END*************************

Sub CreateVerificationExcel(functionality,testDataSheet)
    Dim CLSVerificationexcelFileName, CLS_VERIFICATION_EXCEL_PATH
    ' Define the filename for the verification Excel file
    CLSVerificationexcelFileName = Environment("TC_ID") & "_" & functionality & ".xlsx"
    ' Define the full path for the verification Excel file
    CLS_VERIFICATION_EXCEL_PATH = environment("CURRENT_EXECUTION_TIMESTAMP_FOLDER") & "\" & CLSVerificationexcelFileName
    ' Store the path in an environment variable
    Environment("OUT_CLS_VERIFICATION_EXCEL_PATH") = CLS_VERIFICATION_EXCEL_PATH
    ' Create the Excel file with specific headers
    data.CreateExcelFile ENVIRONMENT("CONTROLLER_EXCEL_FILE_PATH"),CLS_VERIFICATION_EXCEL_PATH,testDataSheet
End Sub

'*********************************************
' Function Name : CreateDocument
' Purpose       : Creates a Word document for a given functionality and sets its path
' Parameters    : 
'   - functionality (String): The name of the functionality for which the document is created
' Returns       : None
' Author Information:
'   - Author          : Krishna
'   - Created On      : 01-Mar-2025
'   - Last Modified By: Krishna
'   - Last Modified On: 01-Mar-2025
' Change Log    :
'   | Version | Date       | Author    | Comments                             |
'   |---------|------------|-----------|-------------------------------------|
'   | 1.0     | 01-Mar-25  | Krishna   | Initial creation of the function    |
'********************END*************************

Sub CreateDocument(functionality)
    Dim docPath, ScreenshotdocFilePath
    ' Define the filename for the document
    docPath = Environment("TC_ID") & "_" & functionality & ".docx"
    ' Define the full path for the document
    ScreenshotdocFilePath = environment("CURRENT_EXECUTION_TIMESTAMP_FOLDER") & "\" & docPath
    ' Store the path in an environment variable
    Environment("OUT_WORD_SCREENSHOT_PATH") = ScreenshotdocFilePath

    ' Attempt to create the document
    If Not word.CreateDocument() Then
        MsgBox "Failed to create report." ' Display error message if document creation fails
    End If
    ' Create a title page for the document
    word.CreateTitlePage(Environment("TC_ID") & "_" & functionality & "_Report")
End Sub



' Subroutine to process a dependency reference
'*********************************************
' Function Name : ProcessDependencyReference
' Purpose       : Processes the dependency reference to extract field values from a specific sheet
' Parameters    : 
'   - dependencyReference (String): Reference to the dependent field and sheet
'   - conn (ADODB.Connection): Database connection object for executing queries
' Returns       : None
' Author Information:
'   - Author          : Krishna
'   - Created On      : 01-Mar-2025
'   - Last Modified By: Krishna
'   - Last Modified On: 01-Mar-2025
' Change Log    :
'   | Version | Date       | Author    | Comments                             |
'   |---------|------------|-----------|-------------------------------------|
'   | 1.0     | 01-Mar-25  | Krishna   | Initial creation of the function    |
'********************END*************************

Sub ProcessDependencyReference(dependencyReference, conn)
    Dim dependentSheetName, dependentFieldName, query, rsDependent, fieldValue
    ' Extract the dependent sheet name and field name from the dependency reference
    dependentSheetName = Split(dependencyReference, "_")(1) ' Second part is the sheet name
    dependentFieldName = Split(dependencyReference, "_")(0) ' First part is the field name
    ' Construct query to fetch the dependent field value from the sheet
    query = "SELECT [" & dependentFieldName & "] FROM [" & dependentSheetName & "$A4:Z100]"
    ' Execute the query and retrieve the value
    Set rsDependent = CreateObject("ADODB.Recordset")
    rsDependent.Open query, conn
    fieldValue = rsDependent.Fields(dependentFieldName).Value
    ' Store the field value in the environment variable
    Environment(dependentFieldName) = fieldValue
    MsgBox "Field Value (Ease Field): " & fieldValue ' Display the value for debugging
    rsDependent.Close ' Close the recordset
    Set rsDependent = Nothing ' Release the recordset object
End Sub

'*********************************************
' Function Name : ExecuteAction
' Purpose       : Executes a sequence of actions based on the given functionality and flow
' Parameters    : 
'   - functionality (String): Name of the functionality to execute
'   - On_failure (String): Strategy to follow on failure (e.g., 'Go to next testcase')
' Returns       : None
' Author Information:
'   - Author          : Krishna
'   - Created On      : 01-Mar-2025
'   - Last Modified By: Krishna
'   - Last Modified On: 01-Mar-2025
' Change Log    :
'   | Version | Date       | Author    | Comments                             |
'   |---------|------------|-----------|-------------------------------------|
'   | 1.0     | 01-Mar-25  | Krishna   | Initial creation of the function    |
'********************END*************************

Sub ExecuteAction(functionality, On_failure)
    Dim excelpath, DatasheetName, query, rsDataSheet, flowArray, functionName, testDataSheet

    ' Check if the functionality is part of the defined flows
    If Flows.Exists(functionality) Then
        flowArray = Flows(functionality) ' Retrieve the corresponding flow array
        For Each functionName In flowArray
            ' Terminate any running Word processes (cleanup step)
            Set objWMI = GetObject("winmgmts:\\.\root\cimv2")
            Set colProcesses = objWMI.ExecQuery("Select * From Win32_Process Where Name = 'WINWORD.EXE'")
            For Each objProcess In colProcesses
                objProcess.Terminate()
            Next
            ' Check if the function name has a corresponding test data sheet
            If TestDataSheets.Exists(functionName) Then
                testDataSheet = TestDataSheets(functionName)
                DatasheetName = testDataSheet & "$" ' Prepare the sheet name for query
                Environment("TEST_DATA_SHEET_NAME") = testDataSheet
                ' Construct query to retrieve test data from the sheet
                query = "SELECT * FROM [" & DatasheetName & "A4:Z100]"
                Set rsDataSheet = data.GetExcelFileAsDisconnectedRecordSet(Environment("CONTROLLER_EXCEL_FILE_PATH"), query)
                ' Adjust the function name for alterations
                If lcase(functionName) = "minor alterations" Or lcase(functionName) = "major alterations" Then
                    functionName = "alterations"
                End If
                ' Create a document for the specific functionality
                CreateDocument functionName
                
                ' Handle verification-specific functionality
                If LCase(functionName) = "proposalverification" or  LCase(functionName)="policyverification" Then                    
			sheetName="New$"
			query = "SELECT * FROM [" & sheetName & "A4:CZ500]"
			set rsMappingSheet=data.GetExcelFileAsDisconnectedRecordSet(Environment("CONTROLLER_EXCEL_FILE_PATH"),query)             
                    call data.Create_CLS_EASE_MappingDictionary(rsMappingSheet,"Ease Fields",ENVIRONMENT("TC_ID"))
                    data.SetRecordset rsDataSheet
                    CreateVerificationExcel functionName,testDataSheet
                    
                End If
                ' Execute the action using the class instance
                Call GetClassInstance(oAction, functionName)
                On Error Resume Next
                Execute "Call oAction" ' Execute the action dynamically
                If err.number<>0 Then
                	' Handle failure scenarios
	                report.StatusWithScreenShot "Fail", "Failed to Execute Functionality " & functionName
	                word.AddSectionWithScreenShot "Failed to Execute Functionality " & Chr(34) & functionName & Chr(34)
	                If lcase(On_failure) = "go to next testcase" Then
	                    Exit Sub ' Skip to the next test case on failure
	                End If
                End If                
                On Error GoTo 0
            End If
        Next
    Else
        MsgBox "Flow not found: " & functionality ' Display an error if the flow is not found
    End If
End Sub
```

Function Library Built for handling UnderWritinmg.

```vb script
'*********************************************
' Class Name : UnderWriting
' Purpose    : Manages the navigation and operations related to the "Underwriting" section in the application
' Author Information:
'   - Author          : Krishna
'   - Created On      : 01-Mar-2025
'   - Last Modified By: Krishna
'   - Last Modified On: 01-Mar-2025
' Change Log    :
'   | Version | Date       | Author        | Comments                             |
'   |---------|------------|---------------|--------------------------------------|
'   | 1.0     | 01-Mar-25  | Krishna       | Initial creation of the UnderWriting class |
'********************END*************************
Class UnderWriting

'*********************************************
' Function Name : Process_UW
' Purpose       : Sequentially calls all tab handling functions to process a proposal UW
' Parameters    : 
'   - proposalNo : The proposal number to process (String)
' Returns       : None
' Author Information:
'   - Author          : Krishna
'   - Created On      : 01-Mar-2025
'   - Last Modified By: Krishna
'   - Last Modified On: 01-Mar-2025
' Change Log    :
'   | Version | Date       | Author    | Comments                             |
'   |---------|------------|-----------|-------------------------------------|
'   | 1.0     | 01-Mar-25  | Krishna   | Initial creation of the function    |
'********************END*************************
public default Function Process_UW()
    ' Call the function to navigate to the "NB Underwriting" list and search screen
    Call Navigate_To_UW_listAndSearch_Screen()
     
    ' Call the function to select the specified proposal number
    Call Select_ProposalNo(data.GetDataByField("Proposal No"))

    ' Call the function to handle the "Decisions" tab
    Call Handle_Decisions_Tab()

    ' Call the function to handle the "Products" tab
    Call Handle_Products_Tab()

    ' Call the function to handle the "Products Exclusions" tab
    Call Handle_ProductsExclusions_Tab()

    ' Call the function to handle the "Medical Exams" tab
    Call Handle_MedicalExams_Tab()

    ' Call the function to handle the "Extra Mortality" tab
    Call Handle_ExtraMortality_Tab()

    ' Call the function to handle the "Warnings and Remarks" tab
    Call Handle_Warnings_Tab()

    ' Call the function to handle the "Workbench" tab
    Call Handle_WorkBench_Tab()

    ' Call the function to handle the "LIAM Details" tab
    Call Handle_LiamDetails_Tab()

    ' Call the function to handle the "Questionnaire" tab
    Call Handle_Questionnaire_Tab()

    ' Set the replay type in the web package
    setting.webpackage("ReplayType") = 1

    ' Add a new record in the "Extra Mortality" tab
    Call Add_New_Record_In_ExtraMortality_Tab()

    ' Populate information in the "Medical and Documents" tab
    Call Populate_Info_In_MedicalDocs_Tab()

    ' Populate information in the "Decisions" tab
    Call Populate_Info_In_Decesion_Tab()

    ' Click the footer link to submit
    cls.Click_FooterLink "Submit"

    ' Handle any dialog box that appears after submission
    If cls.HasDialog Then
        cls.Click_OK_Button_In_Dialog
    End If

    ' Wait for the "Processing request" element to disappear
    cls.GetPage.WebElement("innertext==.*Processing request.*").WaitProperty "visible", "False"

    ' Handle  dialog box indicating successful completion
    If cls.HasDialog Then
         'Get Popup Text
        popuptext = cls.GetPopUpText
        If InStr(popuptext, "Operation Successfully Completed") > 0 Then
            report.StatusWithScreenShot "Pass", "Completed UW"
            word.AddSectionWithScreenShot "Completed UW"
            cls.Click_OK_Button_In_Dialog
        End If
    End If

    ' Wait for 5 seconds before saving the document
    Wait 5
    word.SaveDocument
End Function

       '*********************************************
    ' Function Name : Navigate_To_UW_listAndSearch_Screen
    ' Purpose       : Navigates to the "NB Underwriting" work area
    ' Parameters    : None
    ' Returns       : None
    ' Author Information:
    '   - Author          : Krishna
    '   - Created On      : 01-Mar-2025
    '   - Last Modified By: Krishna
    '   - Last Modified On: 01-Mar-2025
    ' Change Log    :
    '   | Version | Date       | Author    | Comments                             |
    '   |---------|------------|-----------|-------------------------------------|
    '   | 1.0     | 01-Mar-25  | Krishna   | Initial creation of the function    |
    '********************END*************************
	Function Navigate_To_UW_listAndSearch_Screen()
       
        ' Navigate to the work area
        cls.NavigateToWorkArea "Common;UnderWriting;NB Underwriting"

        ' Capture a screenshot of the navigation action
        report.StatusWithScreenShot "info", "Navigate to NB Underwriting Screen"

        ' Wait for 2 seconds
        Wait 2
    End Function
        '*********************************************
    ' Function Name : Select_ProposalNo
    ' Purpose       : Selects a proposal number and performs related actions
    ' Parameters    : 
    '   - proposalNo : The proposal number to search for (String)
    ' Returns       : None
    ' Author Information:
    '   - Author          : Krishna
    '   - Created On      : 01-Mar-2025
    '   - Last Modified By: Krishna
    '   - Last Modified On: 01-Mar-2025
    ' Change Log    :
    '   | Version | Date       | Author    | Comments                             |
    '   |---------|------------|-----------|-------------------------------------|
    '   | 1.0     | 01-Mar-25  | Krishna   | Initial creation of the function    |
    '********************END*************************
    Function Select_ProposalNo(proposalNo)
        ' Enter the proposal number in the search field
        cls.GetPage.WebEdit("html id==strPropNbr").Set proposalNo

        ' Click the "Search" button
        cls.GetPage.Link("name==Search").Click

        ' Wait for the search results to load
        Wait 3

        ' Create a description object for the proposal checkbox
        Set odes = Description.Create
        odes.Add "micclass", "WebCheckBox"
        odes.Add "xpath", "//TABLE[@id='results']/TBODY[1]/TR[2]//Input[1]"

        ' Retrieve and select the first proposal checkbox
        Set oProposalNo = cls.GetPage().WebTable("html id==results").ChildObjects(odes)
        oProposalNo(0).Click

        ' Capture a screenshot after selecting the proposal
        report.StatusWithScreenShot "info", "Search proposal"

        ' Create a description object for the proposal link
        Set odes = Description.Create
        odes.Add "micclass", "Link"
        odes.Add "xpath", "//DIV[@id='div_UnderWritingSelect']/A[1]"

        ' Add the search proposal action to the Word document with a screenshot
        word.AddSectionWithScreenShot "Search Proposal"

        ' Retrieve and click the first link in the proposal document
        Set oSelect = cls.GetPage().WebTable("name==Documents").ChildObjects(odes)
        oSelect(0).Click

        ' Capture a screenshot after submitting the proposal
        report.StatusWithScreenShot "info", "Submit proposal"

        ' Add the submit proposal action to the Word document with a screenshot
        word.AddSectionWithScreenShot "Submit Proposal"

        ' Handle any dialog boxes if they appear
        If cls.HasDialog Then
            popuptext = cls.GetPopUpText
            If InStr(popuptext, "Other User is working on the proposal") > 0 Then
                cls.Click_OK_Button_In_Dialog
            End If
        End If
    End Function
       
    '*********************************************
' Function Name : Handle_Decisions_Tab
' Purpose       : Handles the "Decisions" tab by navigating to it and performing relevant actions
' Parameters    : None
' Returns       : None
' Author Information:
'   - Author          : Krishna
'   - Created On      : 01-Mar-2025
'   - Last Modified By: Krishna
'   - Last Modified On: 01-Mar-2025
' Change Log    :
'   | Version | Date       | Author    | Comments                             |
'   |---------|------------|-----------|-------------------------------------|
'   | 1.0     | 01-Mar-25  | Krishna   | Initial creation of the function    |
'********************END*************************
Function Handle_Decisions_Tab()
    ' Set the replay type in the web package
    setting.webpackage("ReplayType") = 2

    ' Highlight the "Decisions" tab element
    cls.GetPage.WebElement("html id==label_Decisions").Highlight

    ' Click on the "Decisions" tab to open it
    cls.GetPage.WebElement("html id==label_Decisions").Click

    ' Capture a screenshot after opening the "Decisions" tab
    report.StatusWithScreenShot "info", "Decision Tab"

    ' Add the action to the Word document with a screenshot
    word.AddSectionWithScreenShot "Decision Tab"
End Function


    '*********************************************
' Function Name : Handle_Products_Tab
' Purpose       : Handles the "Products" tab by navigating to it and performing relevant actions
' Parameters    : None
' Returns       : None
' Author Information:
'   - Author          : Krishna
'   - Created On      : 01-Mar-2025
'   - Last Modified By: Krishna
'   - Last Modified On: 01-Mar-2025
' Change Log    :
'   | Version | Date       | Author    | Comments                             |
'   |---------|------------|-----------|-------------------------------------|
'   | 1.0     | 01-Mar-25  | Krishna   | Initial creation of the function    |
'********************END*************************
Function Handle_Products_Tab()
    ' Wait for 2 seconds to ensure the page is ready
    Wait 2

    ' Highlight the "Products" tab element
    cls.GetPage.WebElement("html id==label_Products").Highlight

    ' Click on the "Products" tab to open it
    cls.GetPage.WebElement("html id==label_Products").Click

    ' Capture a screenshot after opening the "Products" tab
    report.StatusWithScreenShot "info", "Products Tab"

    ' Add the action to the Word document with a screenshot
    word.AddSectionWithScreenShot "Products Tab"
End Function


    Function Handle_ProductDetails_RiderDetails_Tab()
        ' Implementation of Handle_ProductDetails_RiderDetails_Tab logic
    End Function

    '*********************************************
' Function Name : Handle_ProductsExclusions_Tab
' Purpose       : Handles the "Exclusions" tab by navigating to it and performing relevant actions
' Parameters    : None
' Returns       : None
' Author Information:
'   - Author          : Krishna
'   - Created On      : 01-Mar-2025
'   - Last Modified By: Krishna
'   - Last Modified On: 01-Mar-2025
' Change Log    :
'   | Version | Date       | Author    | Comments                             |
'   |---------|------------|-----------|-------------------------------------|
'   | 1.0     | 01-Mar-25  | Krishna   | Initial creation of the function    |
'********************END*************************
Function Handle_ProductsExclusions_Tab()
    ' Wait for 2 seconds to ensure the page is ready
    Wait 2

    ' Highlight the "Exclusions" tab element
    cls.GetPage.WebElement("html id==label_Exclusions").Highlight

    ' Click on the "Exclusions" tab to open it
    cls.GetPage.WebElement("html id==label_Exclusions").Click

    ' Capture a screenshot after opening the "Exclusions" tab
    report.StatusWithScreenShot "info", "Exclusions Tab"

    ' Add the action to the Word document with a screenshot
    word.AddSectionWithScreenShot "Exclusions Tab"
End Function


    '*********************************************
' Function Name : Handle_MedicalExams_Tab
' Purpose       : Handles the "Medical and Documents" tab by navigating to it and performing relevant actions
' Parameters    : None
' Returns       : None
' Author Information:
'   - Author          : Krishna
'   - Created On      : 01-Mar-2025
'   - Last Modified By: Krishna
'   - Last Modified On: 01-Mar-2025
' Change Log    :
'   | Version | Date       | Author    | Comments                             |
'   |---------|------------|-----------|-------------------------------------|
'   | 1.0     | 01-Mar-25  | Krishna   | Initial creation of the function    |
'********************END*************************
Function Handle_MedicalExams_Tab()
    ' Wait for 2 seconds to ensure the page is ready
    Wait 2

    ' Highlight the "Medical and Documents" tab element
    cls.GetPage.WebElement("html id==label_MedicalandDocs").Highlight

    ' Click on the "Medical and Documents" tab to open it
    cls.GetPage.WebElement("html id==label_MedicalandDocs").Click

    ' Capture a screenshot after opening the "Medical and Documents" tab
    report.StatusWithScreenShot "info", "Medical and Documents Tab"

    ' Add the action to the Word document with a screenshot
    word.AddSectionWithScreenShot "Medical and Documents Tab"
End Function


    '*********************************************
' Function Name : Handle_ExtraMortality_Tab
' Purpose       : Handles the "Extra Mortality" tab by navigating to it and performing relevant actions
' Parameters    : None
' Returns       : None
' Author Information:
'   - Author          : Krishna
'   - Created On      : 01-Mar-2025
'   - Last Modified By: Krishna
'   - Last Modified On: 01-Mar-2025
' Change Log    :
'   | Version | Date       | Author    | Comments                             |
'   |---------|------------|-----------|-------------------------------------|
'   | 1.0     | 01-Mar-25  | Krishna   | Initial creation of the function    |
'********************END*************************
Function Handle_ExtraMortality_Tab()
    ' Wait for 2 seconds to ensure the page is ready
    Wait 2

    ' Highlight the "Extra Mortality" tab element
    cls.GetPage.WebElement("html id==label_ExtraMortality").Highlight

    ' Click on the "Extra Mortality" tab to open it
    cls.GetPage.WebElement("html id==label_ExtraMortality").Click

    ' Wait for additional processing to complete after opening the tab
    Wait 20
End Function


    '*********************************************
' Function Name : Handle_Warnings_Tab
' Purpose       : Handles the "Warnings and Remarks" tab by navigating to it and performing relevant actions
' Parameters    : None
' Returns       : None
' Author Information:
'   - Author          : Krishna
'   - Created On      : 01-Mar-2025
'   - Last Modified By: Krishna
'   - Last Modified On: 01-Mar-2025
' Change Log    :
'   | Version | Date       | Author    | Comments                             |
'   |---------|------------|-----------|-------------------------------------|
'   | 1.0     | 01-Mar-25  | Krishna   | Initial creation of the function    |
'********************END*************************
Function Handle_Warnings_Tab()
    ' Wait for 2 seconds to ensure the page is ready
    Wait 2

    ' Highlight the "Warnings and Remarks" tab element
    cls.GetPage.WebElement("html id==label_WarningsandRemarks").Highlight

    ' Click on the "Warnings and Remarks" tab to open it
    cls.GetPage.WebElement("html id==label_WarningsandRemarks").Click

    ' Capture a screenshot after opening the "Warnings and Remarks" tab
    report.StatusWithScreenShot "info", "Warnings and Remarks Tab"

    ' Add the action to the Word document with a screenshot
    word.AddSectionWithScreenShot "Warnings and Remarks Tab"

    ' Wait for 5 seconds to ensure all actions are completed
    Wait 5
End Function


    '*********************************************
' Function Name : Handle_WorkBench_Tab
' Purpose       : Handles the "Workbench" tab by navigating to it and performing relevant actions
' Parameters    : None
' Returns       : None
' Author Information:
'   - Author          : Krishna
'   - Created On      : 01-Mar-2025
'   - Last Modified By: Krishna
'   - Last Modified On: 01-Mar-2025
' Change Log    :
'   | Version | Date       | Author    | Comments                             |
'   |---------|------------|-----------|-------------------------------------|
'   | 1.0     | 01-Mar-25  | Krishna   | Initial creation of the function    |
'********************END*************************
Function Handle_WorkBench_Tab()
    ' Wait for 2 seconds to ensure the page is ready
    Wait 2

    ' Highlight the "Workbench" tab element
    cls.GetPage.WebElement("html id==label_Workbench").Highlight

    ' Click on the "Workbench" tab to open it
    cls.GetPage.WebElement("html id==label_Workbench").Click

    ' Capture a screenshot after opening the "Workbench" tab
    report.StatusWithScreenShot "info", "Workbench Tab"

    ' Add the action to the Word document with a screenshot
    word.AddSectionWithScreenShot "Workbench Tab"

    ' Set the replay type in the web package
    setting.webpackage("ReplayType") = 1
End Function


    '*********************************************
' Function Name : Handle_LiamDetails_Tab
' Purpose       : Handles the "LIAM Details" tab by navigating to it and performing relevant actions
' Parameters    : None
' Returns       : None
' Author Information:
'   - Author          : Krishna
'   - Created On      : 01-Mar-2025
'   - Last Modified By: Krishna
'   - Last Modified On: 01-Mar-2025
' Change Log    :
'   | Version | Date       | Author    | Comments                             |
'   |---------|------------|-----------|-------------------------------------|
'   | 1.0     | 01-Mar-25  | Krishna   | Initial creation of the function    |
'********************END*************************
Function Handle_LiamDetails_Tab()
    ' Wait for 2 seconds to ensure the page is ready
    Wait 2

    ' Highlight the "LIAM Details" link
    cls.GetPage.Link("name==LIAM Details").Highlight

    ' Click on the "LIAM Details" link to open it
    cls.GetPage.Link("name==LIAM Details").Click

    ' Highlight the "Cancel" button in the tab
    cls.GetPage.Link("name==Cancel").Highlight

    ' Capture a screenshot after opening the "LIAM Details" tab
    report.StatusWithScreenShot "info", "Liam Details Tab"

    ' Add the action to the Word document with a screenshot
    word.AddSectionWithScreenShot "Liam Details Tab"

    ' Click on the "Cancel" button to exit the tab
    cls.GetPage.Link("name==Cancel").Click
End Function

    '*********************************************
' Function Name : Handle_Questionnaire_Tab
' Purpose       : Handles the "Questionnaire" tab by navigating to it and performing relevant actions
' Parameters    : None
' Returns       : None
' Author Information:
'   - Author          : Krishna
'   - Created On      : 01-Mar-2025
'   - Last Modified By: Krishna
'   - Last Modified On: 01-Mar-2025
' Change Log    :
'   | Version | Date       | Author    | Comments                             |
'   |---------|------------|-----------|-------------------------------------|
'   | 1.0     | 01-Mar-25  | Krishna   | Initial creation of the function    |
'********************END*************************
Function Handle_Questionnaire_Tab()
    ' Highlight the "Questionnaire" link
    cls.GetPage.Link("name==Questionnaire", "visible==True").Highlight

    ' Click on the "Questionnaire" link to open it
    cls.GetPage.Link("name==Questionnaire", "visible==True").Click

    ' Highlight the "Client Type" dropdown in the tab
    cls.GetPage.WebList("html id==strClientType").Highlight

    ' Select the "Client Type" from the dropdown using the provided data
    cls.GetPage.WebList("html id==strClientType").Select data.GetDataByField("Client Type")

    ' Click on the "Search" button
    cls.GetPage.Link("name==Search", "html tag==A").Click

    ' Capture a screenshot after opening the "Questionnaire" tab
    report.StatusWithScreenShot "info", "Questionnaire Tab"

    ' Add the action to the Word document with a screenshot
    word.AddSectionWithScreenShot "Questionnaire Tab"

    ' Click on the "Cancel" button to exit the tab
    cls.GetPage.Link("name==Cancel").Click
End Function

    
    '*********************************************
' Function Name : Add_New_Record_In_ExtraMortality_Tab
' Purpose       : Adds a new record in the "Extra Mortality" tab by populating fields and submitting the form
' Parameters    : None
' Returns       : None
' Author Information:
'   - Author          : Krishna
'   - Created On      : 01-Mar-2025
'   - Last Modified By: Krishna
'   - Last Modified On: 01-Mar-2025
' Change Log    :
'   | Version | Date       | Author    | Comments                             |
'   |---------|------------|-----------|-------------------------------------|
'   | 1.0     | 01-Mar-25  | Krishna   | Initial creation of the function    |
'********************END*************************
Function Add_New_Record_In_ExtraMortality_Tab()
    ' Wait for 2 seconds to ensure the page is ready
    Wait 2

    ' Highlight the "Extra Mortality" tab element
    cls.GetPage.WebElement("html id==label_ExtraMortality").Highlight

    ' Click on the "Extra Mortality" tab to open it
    cls.GetPage.WebElement("html id==label_ExtraMortality").Click

    ' Wait for the "Processing request" element to disappear
    cls.GetPage.WebElement("innertext==.*Processing request.*").WaitProperty "visible", "False"

    ' Highlight the "Add" button
    cls.GetPage.WebButton("html id==bt_add_Mr").Highlight

    ' Click on the "Add" button to add a new record
    cls.GetPage.WebButton("html id==bt_add_Mr").Click

    ' Select the product code from the dropdown
    cls.GetPage.WebList("html id==ex_product_code").Select data.GetDataByField("Product Code")

    ' Click the "Search" link in the table
    cls.GetPage.WebTable("html id==tab_extra_mortality").Link("name==Search", "html tag==A").Click

    ' Click on the "First Name" field (no action specified here)
    cls.GetPage.WebEdit("name==STRFIRSTNAME").Click

    ' Select "Maturity" from the dropdown
    cls.GetPage.WebList("html id==nPerdInd1").Select data.GetDataByField("Maturity")

    ' Select "Loading Code" and "Loading Reason" from their respective dropdowns
    cls.GetPage.WebList("html id==nLoadingCd1").Select data.GetDataByField("Loading Code")
    cls.GetPage.WebList("html id==Occup").Select data.GetDataByField("Loading Reason")

    ' Wait for 1 second
    Wait 1

    ' Highlight and click the "Compute" button
    cls.GetPage.WebButton("name==Compute", "index==1").Highlight
    cls.GetPage.WebButton("name==Compute", "index==1").Click

    ' Capture a screenshot after populating the new record
    report.StatusWithScreenShot "info", "Populate New Record in ExtraMortality Tab"

    ' Handle any dialog box that appears
    If cls.HasDialog Then
        cls.Click_OK_Button_In_Dialog
    End If

    ' Select "Premium Calculation" from the dropdown
    cls.GetPage.WebList("html id==dPremCalculation").Select data.GetDataByField("Premium Calculation")

    ' Set the "Premium Amount" field
    cls.GetPage.WebEdit("html id==dPremium").Set data.GetDataByField("Premium Amount")

    ' Click the "OK" button to save changes
    cls.GetPage.Link("name==Ok", "html tag==A").Click

    ' Capture a screenshot after adding the new record
    report.StatusWithScreenShot "info", "Add New Record in ExtraMortality Tab"

    ' Add the action to the Word document with a screenshot
    word.AddSectionWithScreenShot "Add New Record in ExtraMortality Tab"

    ' Highlight and select the "Delete Status" checkbox
    cls.GetPage.WebCheckBox("html id==strExmDelStatus1").Highlight
    cls.GetPage.WebCheckBox("html id==strExmDelStatus1").Click

    ' Highlight and click the "Submit" link
    cls.GetPage.Link("name:=Submit", "visible:=True").Highlight
    cls.GetPage.Link("name:=Submit", "visible:=True").Click

    ' Handle any popup dialog box
    If cls.HasDialog Then
        cls.Click_OK_Button_In_Dialog
    End If
End Function

   
    '*********************************************
' Function Name : Populate_Info_In_MedicalDocs_Tab
' Purpose       : Populates information in the "Medical and Documents" tab by selecting dropdown values
' Parameters    : None
' Returns       : None
' Author Information:
'   - Author          : Krishna
'   - Created On      : 01-Mar-2025
'   - Last Modified By: Krishna
'   - Last Modified On: 01-Mar-2025
' Change Log    :
'   | Version | Date       | Author    | Comments                             |
'   |---------|------------|-----------|-------------------------------------|
'   | 1.0     | 01-Mar-25  | Krishna   | Initial creation of the function    |
'********************END*************************
Function Populate_Info_In_MedicalDocs_Tab()
    ' Wait for 2 seconds to ensure the page is ready
    Wait 2

    ' Highlight the "Medical and Documents" tab element
    cls.GetPage.WebElement("html id==label_MedicalandDocs").Highlight

    ' Click on the "Medical and Documents" tab to open it
    cls.GetPage.WebElement("html id==label_MedicalandDocs").Click

    ' Click again on the "Medical and Documents" tab (if necessary)
    cls.GetPage.WebElement("html id==label_MedicalandDocs").Click

    ' Select "Yes" from the "Pending Request" dropdown
    cls.GetPage.WebList("html id==nIsPendReq").Select "Yes"

    ' Select "No" from the "Pending Request" dropdown
    cls.GetPage.WebList("html id==nIsPendReq").Select "No"

    ' Capture a screenshot after populating the information
    report.StatusWithScreenShot "info", "Populate Info in MedicalDocs Tab"

    ' Add the action to the Word document with a screenshot
    word.AddSectionWithScreenShot "Populate Info in MedicalDocs Tab"
End Function

     
    '*********************************************
' Function Name : Populate_Info_In_Decesion_Tab
' Purpose       : Populates information in the "Decisions" tab by updating required fields
' Parameters    : None
' Returns       : None
' Author Information:
'   - Author          : Krishna
'   - Created On      : 01-Mar-2025
'   - Last Modified By: Krishna
'   - Last Modified On: 01-Mar-2025
' Change Log    :
'   | Version | Date       | Author    | Comments                             |
'   |---------|------------|-----------|-------------------------------------|
'   | 1.0     | 01-Mar-25  | Krishna   | Initial creation of the function    |
'********************END*************************
Function Populate_Info_In_Decesion_Tab()
    ' Wait for 2 seconds to ensure the page is ready
    Wait 2

    ' Highlight and click the "Decisions" tab
    With cls.GetPage
        .WebElement("html id==label_Decisions").Highlight
        .WebElement("html id==label_Decisions").Click
    End With

    ' Select "Underwriting Decision" from the dropdown using provided data
    cls.GetPage.WebList("html id==nUwDecision").Select data.GetDataByField("UW Decesion")

    ' Select "No" for "Facultative Reinsurance Code"
    cls.GetPage.WebList("html id==nFacultReinCd").Select "No"

    ' Set "New Remark" field to "500"
    cls.GetPage.WebEdit("html id==strNewRemark").Set "500"

    ' Set "Banca EPP Remark" field to "500"
    cls.GetPage.WebEdit("html id==strBancaEPPRemark").Set "500"

    ' Capture a screenshot after populating the information in the Decisions tab
    report.StatusWithScreenShot "info", "Populate Info in Decisions Tab"

    ' Add the action to the Word document with a screenshot
    word.AddSectionWithScreenShot "Populate Info in Decisions Tab"
End Function

End Class
```
## Run Specific part by reading data from excel.Dubug and Dry Run purpose only
```vbscript
 'ENVIRONMENT("TC_ID")="TC001"
 'excelpath="C:\Users\80012665\Documents\eTiqa_Test_Automation\Test_Data\CLS\Controller.xlsx"
'sheetName="Proposal Verification$"
'query = "SELECT * FROM [" & sheetName & "A4:CZ500]"
'set rsUWSheet=data.GetExcelFileAsDisconnectedRecordSet(excelpath,query)
'data.SetRecordset(rsUWSheet)

cls.getPage.WebEdit().set data.getDataByfield("UserNase")

```

## UFT Web Objects Guide

This guide provides examples of how to interact with various web objects in UFT (Unified Functional Testing) applications.


## WebEdit (Text Box)

### How to input data in a text box
```
cls.getpage.WebEdit("property=value").Set data.getdatabyfield("<testdatacolumnName>")
```

### How to clear text box
```
cls.getpage.WebEdit("property=value").Set ""
```

### How to get text from text box
```
textValue = cls.getpage.WebEdit("property=value").GetROProperty("value")
```

## Link

### How to click a link
```
cls.getpage.Link("property=value").Click
```

### How to get link text
```
linkText = cls.getpage.Link("property=value").GetROProperty("text")
```

### How to check if link exists
```
linkExists = cls.getpage.Link("property=value").Exist(0)
```

## WebButton

### How to click a button
```
cls.getpage.WebButton("property=value").Click
```

### How to check if button is enabled
```
isEnabled = cls.getpage.WebButton("property=value").GetROProperty("disabled") = 0
```

### How to get button text
```
buttonText = cls.getpage.WebButton("property=value").GetROProperty("innertext")
```

## WebCheckBox

### How to check/uncheck a checkbox
```
' To check
cls.getpage.WebCheckBox("property=value").Set "ON"

' To uncheck
cls.getpage.WebCheckBox("property=value").Set "OFF"
```

### How to get checkbox state
```
isChecked = cls.getpage.WebCheckBox("property=value").GetROProperty("checked")
```

## WebRadioGroup

### How to select a radio button
```
cls.getpage.WebRadioGroup("property=value").Select data.getdatabyfield("<optionValue>")
```

### How to get selected radio option
```
selectedOption = cls.getpage.WebRadioGroup("property=value").GetROProperty("selected")
```

## WebList (Dropdown)

### How to select from dropdown by value
```
cls.getpage.WebList("property=value").Select data.getdatabyfield("<dropdownValue>")
```

### How to select from dropdown by index
```
cls.getpage.WebList("property=value").Select 2  ' Selects the 2nd item
```

### How to get selected item
```
selectedItem = cls.getpage.WebList("property=value").GetROProperty("selection")
```

### How to get all items in the list
```
allItems = cls.getpage.WebList("property=value").GetROProperty("all items")
```

## WebElement

### How to click a generic web element
```
cls.getpage.WebElement("property=value").Click
```

### How to check if element exists
```
elementExists = cls.getpage.WebElement("property=value").Exist(5)  ' Wait up to 5 seconds
```

### How to get element text
```
elementText = cls.getpage.WebElement("property=value").GetROProperty("innertext")
```

## WebTable

### How to get cell value
```
cellValue = cls.getpage.WebTable("property=value").GetCellData(2, 3)  ' Row 2, Column 3
```

### How to get row count
```
rowCount = cls.getpage.WebTable("property=value").GetROProperty("rows")
```

### How to click a cell
```
cls.getpage.WebTable("property=value").ChildItem(2, 3, "Link", 0).Click  ' Click a link in Row 2, Column 3
```

### How to enter text in a cell
```
cls.getpage.WebTable("property=value").ChildItem(2, 3, "WebEdit", 0).Set "New Value"
```



## Browser

### How to navigate to a URL
```
Browser("property=value").Navigate "https://example.com"
```

### How to refresh page
```
Browser("property=value").Refresh
```

### How to get current URL
```
currentURL = Browser("property=value").GetROProperty("url")
```

## Image

### How to click an image
```
cls.getpage.Image("property=value").Click
```

### How to check if image exists
```
imageExists = cls.getpage.Image("property=value").Exist(0)
```

## Dialog

### How to handle alerts and dialogs
```
' Click OK or cancel on a dialog
cls.Click_OK_Button_In_Dialog()

cls.Click_Cancel_Button_In_Dialog

' Click OK or cancel on a dialog optionally
cls.Click_OK_Button_In_Dialog_if_Exists()
cls.Click_Cancel_Button_In_Dialog_if_Exists

' Get dialog text
dialogText = cls.getpopuptext()

' how to check dialog exist

cls.hasdialog()

```

## Mouse clicks
```
how to click buttons/Links/Images etc if normal uft one click does not wokr or step is passed but click does not perform

' Set the replay type to mouse
    setting.webpackage("ReplayType") = 2
 cls.GetPage.WebElement("html id==label_Decisions").Click
Set the replay type to browser event
 setting.webpackage("ReplayType") =1

```


## Common Property Identifiers

When identifying objects, you can use various properties:

- `name`: The name attribute of the HTML element
- `id`: The id attribute
- `innertext`: The visible text of the element
- `html tag`: The HTML tag (like "INPUT", "DIV", "A")
- `class`: The CSS class
- `index`: The index of the element when multiple matches exist
- `xpath`: XPath expression to locate the element

```

## How to Take screenshots. Example Below
```
' Capture a screenshot after submitting the proposal
  report.StatusWithScreenShot "info", "Submit proposal" 
report.StatusWithScreenShot "pass", "Submit proposal"
report.StatusWithScreenShot "fail", "Submit proposal"

 ' Add the submit proposal action to the Word document with a screenshot
 word.AddSectionWithScreenShot "Submit Proposal"
```
## How to work with verification functions
```vbscript
cls.Verify_CLS_Data objecttype,  clsfieldname&"=="&expecteddata, "==",objectproperty

Example
cls.Verify_CLS_Data WebEdit,  "Basic Plan==PCWE", "==",Vlaue

Function Verify_CLS_Data(objectType,fldname_or_fldNameAndData, Operator, sPropertiesList)
        owebUISupport.VerifyElementValue objectType, sPropertiesList, fldname_or_fldNameAndData, Operator
End Function
'***************************************************************
    ' Function Name: verifyElementValue
    ' Purpose: Verifies if the value of a specified web element matches the expected value.
    '          The expected value can be provided directly or retrieved from test data.
    '          The function supports various types of web elements (e.g., WebEdit, WebElement, WebCheckBox, WebList).
    '
    ' Parameters:
    ' - elementType: The type of the web element (e.g., "WebEdit", "WebElement", "WebCheckBox", "WebList").
    ' - sPropertiesList: A string containing the list of properties used to locate the element.
    ' - fldname_or_fldNameAndData: The field name or a string containing the expected value (e.g., "FieldName==ExpectedValue").
    ' - operator: The comparison operator to use for verifying the expected and actual values (e.g., "==", ">", "<").
    '
    ' Returns:
    ' - None. The function reports the comparison result (pass/fail) through the Reporter.
    '
    ' Example Usage:
    ' verifyElementValue("WebEdit", "id:=username", "username==john_doe", "==")
    '***************************************************************
    Function verifyElementValue(elementType,sPropertiesList,fldname_or_fldNameAndData, operator)
        ' If the provided 'fieldname_or_expData' contains '==', extract the expected data from it; otherwise, retrieve the expected data using the 'GetTestData' function.
        If InStr(fldname_or_fldNameAndData, "==") > 0 Then
            sExpected = Split(fldname_or_fldNameAndData, "==")(1)
            fieldName = Split(fldname_or_fldNameAndData, "==")(0)
        Else
            fieldName = fldname_or_fldNameAndData
            sExpected = data.GetDataByField(fieldName)
        End If
        ' Verify if the expected data is not empty.
        If sExpected <> vbNullString Then
            ' Determine the micclass of the web object and obtain its actual value accordingly.
            err.clear
            On Error Resume Next
            Set oElement = FindObject(elementType, sPropertiesList)
            If err.number <> 0 Then
                errSoure = "Descriptive Programming Syntax error"
                errdescription = "Check the Syntax :-." & sPropertiesList & ". Please verify that you've written it as Property:=Value or Property==Value"
                Call report.CustomError("",errSoure,errdescription)
                On Error GoTo 0
                Exit Function
            End If
            On Error GoTo 0
            ' Check if the element exists and is visible
            Reporter.Filter = rfDisableAll
            If oElement.Exist(5) Then
                Reporter.Filter = rfDisableAll
           
                    ' Set value based on element type
                    Select Case elementType
                        Case "WebEdit"
                        oElement.highlight
                        sActual = oElement.getRoProperty("value")
                        Case "WebElement"
                         oElement.highlight
                        sActual = oElement.getRoProperty("innertext")
                        Case "WebCheckBox"
                         oElement.highlight
                        sActual = oElement.getRoProperty("value")
                        Case "WebList"
                         oElement.highlight
                        sActual = oElement.getRoProperty("selection")
                        ' Add more cases for other element types if needed
                        Case Else
                        ' Handle unsupported element type
                        errSoure = "Unsupported Object Type "
                        errdescription = "Unsupported Object Class:- " & elementType & " . Pls check ObjectType"
                        Call report.CustomError("",errSoure,errdescription,true)
                    End Select
                    ' Initialize an instance of the 'verifydata' class to perform the comparison and report the result.
                    Dim oclsverifydata
                    Set oclsverifydata = New AssertManager
                    ' Perform the comparison between the actual and expected values using the specified operator.
                    ENVIRONMENT("CLS_ACTUAL_DATA")=sActual                   
                    compres = oclsverifydata.PerformComparison(sActual, sExpected, operator)
                    ' If the field name is not provided, set it to the expected value.
                    If fieldName = vbNullString Then
                        fieldName = sExpected
                    End If
                    ' Report the checkpoint result.
                    Reporter.Filter = rfEnableAll
                    oclsverifydata.ReportCheckpoint fieldName, operator, sExpected, sActual, compres
                    ' Clean up by releasing the object reference.
                    Set oclsverifydata = Nothing 
                   ' Add to the global dictionary                  
            Else
                ' Report if the element is not identified
                errSoure = "Object Identification"
                errdescription = "Object: " & Chr(34) & fieldName & Chr(34) & " is not identified with the properties " & Chr(34) & sPropertiesList & Chr(34)
                Call report.CustomError("",errSoure,errdescription,true)
            End If
        End If
    End Function
End Class
```

## Support

For additional questions or support, please contact:
- Framework Support Team: [Your Support Email]