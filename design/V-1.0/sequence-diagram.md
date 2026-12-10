# D-SQ-01 – Rental Application Sequence Diagram

```mermaid
sequenceDiagram
    actor Tenant
    participant RPMS
    participant Property
    participant Application
    Tenant->>RPMS: Log in
    RPMS-->>Tenant: Login result
    Tenant->>RPMS: Search available properties
    RPMS->>Property: Find matching properties
    Property-->>RPMS: Matching properties
    RPMS-->>Tenant: Display search results
    Tenant->>RPMS: Select property and submit application
    RPMS->>Property: Check availability
    Property-->>RPMS: Availability status
    alt Property is available
        RPMS->>Application: Save application
        Application-->>RPMS: Application saved
        RPMS-->>Tenant: Show submission confirmation
    else Property is unavailable
        RPMS-->>Tenant: Explain application cannot be submitted
    end
```

This sequence shows the tenant submitting an application and the system checking property availability before saving it.
