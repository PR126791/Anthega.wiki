```mermaid
sequenceDiagram
    participant User
    participant Framework
    participant UFT_One
    participant Test_Data
    participant Reports

    User->>Framework: Selects Test Cases from Controller
    Framework->>UFT_One: Loads Function Libraries & Object Repositories
    UFT_One->>Test_Data: Fetches Required Test Data
    UFT_One->>Framework: Executes Test Steps
    Framework->>Reports: Captures Results & Screenshots
    Reports->>User: Provides Execution Summary
```