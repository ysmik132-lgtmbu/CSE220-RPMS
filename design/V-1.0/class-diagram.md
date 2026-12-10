# D-CL-01 – Class Diagram

```mermaid
classDiagram
    class User {
      +int userId
      +string name
      +string email
      +string password
      +register()
      +login()
    }
    class Tenant {
      +searchProperties()
      +submitApplication()
      +viewPaymentRecords()
      +submitMaintenanceRequest()
    }
    class PropertyOwner {
      +addProperty()
      +updateProperty()
      +deleteProperty()
      +reviewApplication()
      +recordAgreement()
    }
    class Administrator {
      +manageUsers()
      +manageListings()
    }
    class Property {
      +int propertyId
      +string address
      +decimal rent
      +string description
      +string availability
    }
    class RentalApplication {
      +int applicationId
      +date applicationDate
      +string status
    }
    class RentalAgreement {
      +int agreementId
      +date startDate
      +decimal rentAmount
      +string rentalPeriod
    }
    class Payment {
      +int paymentId
      +decimal amount
      +date paymentDate
      +string status
    }
    class MaintenanceRequest {
      +int requestId
      +string description
      +string status
    }
    User <|-- Tenant
    User <|-- PropertyOwner
    User <|-- Administrator
    PropertyOwner "1" --> "0..*" Property : owns
    Tenant "1" --> "0..*" RentalApplication : submits
    Property "1" --> "0..*" RentalApplication : receives
    RentalApplication "1" --> "0..1" RentalAgreement : may create
    RentalAgreement "1" --> "0..*" Payment : has
    Tenant "1" --> "0..*" MaintenanceRequest : submits
    Property "1" --> "0..*" MaintenanceRequest : concerns
```

Inheritance shows that Tenant, PropertyOwner, and Administrator are specialized types of User. Associations show relationships among users, properties, applications, agreements, payments, and maintenance requests.
