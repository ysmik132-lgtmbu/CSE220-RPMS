# D-ACT-01 – Rental Application Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Tenant logs in]
    B --> C[Search and select a property]
    C --> D[Complete rental application]
    D --> E{Required details complete?}
    E -- No --> F[Show missing information]
    F --> D
    E -- Yes --> G[Submit application]
    G --> H[Owner views application]
    H --> I{Owner decision}
    I -- Approve --> J[Update status to Approved]
    I -- Reject --> K[Update status to Rejected]
    J --> L[Notify tenant]
    K --> L
    L --> M([End])
```

This activity diagram shows the rental application process from submission through the property owner's decision and status notification.
