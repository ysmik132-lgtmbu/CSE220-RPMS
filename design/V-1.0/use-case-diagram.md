# D-UC-01 – Use Case Diagram

```mermaid
flowchart LR
    Tenant([Tenant])
    Owner([Property Owner])
    Admin([Administrator])
    subgraph RPMS[Rental Property Management System]
      Register[Register account]
      Login[Log in]
      Search[Search properties]
      View[View property details]
      Apply[Submit rental application]
      Payment[View rent payment records]
      Maintenance[Submit maintenance request]
      Listing[Manage own property listings]
      Applications[Review rental applications]
      Agreement[Record rental agreement]
      Manage[Manage users and listings]
    end
    Tenant --> Register
    Tenant --> Login
    Tenant --> Search
    Tenant --> View
    Tenant --> Apply
    Tenant --> Payment
    Tenant --> Maintenance
    Owner --> Login
    Owner --> Listing
    Owner --> Applications
    Owner --> Agreement
    Admin --> Login
    Admin --> Manage
```

The tenant, property owner, and administrator are external actors. The system boundary contains the functions provided by RPMS.
