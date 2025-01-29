%%{
  init: {
    'theme': 'base',
    'themeVariables': {
      'primaryColor': '#4682B4',
      'lineColor': '#4169E1',
      'fontFamily': 'Segoe UI, sans-serif'
    },
    'flowchart': {
      'curve': 'linear',
      'htmlLabels': true
    }
  }
}%%

flowchart TD
    classDef primary fill:#E1F0FF,stroke:#4A90E2,stroke-width:2px
    classDef secondary fill:#FFE6CC,stroke:#FF9933,stroke-width:2px
    classDef tertiary fill:#E6FFE6,stroke:#33CC33,stroke-width:2px
    classDef decision fill:#FFB366,stroke:#FF8000,stroke-width:2px,color:black
    classDef error fill:#FFB3B3,stroke:#FF3333,stroke-width:2px
    classDef success fill:#B3FFB3,stroke:#33CC33,stroke-width:2px
    classDef monitor fill:#E6E6FF,stroke:#6666FF,stroke-width:2px

    subgraph "Load Distribution System"
        direction TB
        A0([System Start]):::success --> A1[Initialize Configuration]
        A1 --> A2[Check Server Health]
        A2 --> A3[Analyze Resource Allocation]
        A3 --> A4{Servers Available?}
        A4 -->|No| A5[Wait & Retry Every 5m]
        A5 --> A2
        A4 -->|Yes| A6[Distribute Test Cases]
        A6 --> A7[Monitor Progress]:::monitor
    end

    subgraph "Test Execution Engine"
        direction TB
        B1[Start Test Session] --> B2[Load Test Data from DB]
        B2 --> B3[Validate Test Data]:::decision
        B3 -->|Invalid| B4[Alert Data Team]:::error
        B3 -->|Valid| B5[Execute Test Suite]
        B5 --> B6{All Tests Pass?}
        B6 -->|No| B7[Identify Failed Cases]
        B7 --> B8[Retry Failed Tests\nmax 3 attempts]
        B8 --> B9{Retries Exhausted?}
        B9 -->|Yes| B10[Escalate to Engineers]:::error
        B9 -->|No| B5
        B6 -->|Yes| B11[Store Successful Results]
    end

    subgraph "Results Processing Pipeline"
        direction TB
        C1[Aggregate Results] --> C2[Clean & Transform Data]
        C2 --> C3[Generate Insights]
        C3 --> C4{Data Consistency Valid?}
        C4 -->|No| C5[Flag Anomalies]:::error
        C5 --> C6[Manual Review]:::tertiary
        C6 --> C2
        C4 -->|Yes| C7[Publish Dashboard]
        C7 --> C8[Archive Raw Data]
        C8 --> C9([End Process]):::success
    end

    A7 -->|Trigger| B1
    B11 --> C1
    B10 -.-> C5
    C9 -.-> A7[[Continuous Monitoring]]

    %% Legend
    subgraph Legend
        direction TB
        L1[Process Step]:::primary
        L2[Test Execution]:::secondary
        L3[Data Processing]:::tertiary
        L4[Decision Point]:::decision
        L5[Error Handling]:::error
        L6[Success State]:::success
    end

    class A1,A2,A3,A6,A7,B1,B2,B5,B11,C1,C2,C3,C7,C8 primary
    class B3,B5,B6,B7,B8 secondary
    class C2,C3,C4,C5,C6,C7,C8 tertiary
    class A4,B3,B6,B9,C4 decision
    class A5,B4,B7,B10,C5 error
    class A0,B11,C9 success
    class A7 monitor