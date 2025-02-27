# Data Model

## Overview

IconInk's data model is designed to efficiently store and manage client identification information and consent forms. The model uses SwiftData (Apple's modern persistence framework) for structured data storage and FileManager for document storage. This document outlines the entities, relationships, and storage strategies implemented in the application.

## Core Entities

### Client

The `Client` entity represents an individual who receives services at the tattoo or piercing shop.

| Attribute          | Type   | Description               | Validation                      |
| ------------------ | ------ | ------------------------- | ------------------------------- |
| `id`               | UUID   | Unique identifier         | Auto-generated                  |
| `firstName`        | String | Client's first name       | Required                        |
| `lastName`         | String | Client's last name        | Required                        |
| `dateOfBirth`      | Date   | Client's date of birth    | Required, must be 18+ years ago |
| `address`          | String | Client's street address   | Optional                        |
| `city`             | String | Client's city             | Optional                        |
| `state`            | String | Client's state            | Optional, 2-letter code         |
| `zipCode`          | String | Client's postal code      | Optional, format validation     |
| `idNumber`         | String | State ID number           | Required, encrypted             |
| `idState`          | String | State issuing the ID      | Required, 2-letter code         |
| `idExpirationDate` | Date   | ID expiration date        | Required, must be future date   |
| `createdAt`        | Date   | Record creation timestamp | Auto-generated                  |

**Relationships:**

- `consentForms`: One-to-many relationship with `ConsentForm`
- `idImage`: One-to-one relationship with `IDImage`

### Swift Implementation

```swift
// Client.swift
import Foundation
import SwiftData

@Model
final class Client {
    var id: UUID
    var firstName: String
    var lastName: String
    var dateOfBirth: Date
    var address: String?
    var city: String?
    var state: String?
    var zipCode: String?
    var idNumber: String
    var idState: String
    var idExpirationDate: Date
    var createdAt: Date

    @Relationship(.cascade) var consentForms: [ConsentForm]?
    @Relationship(.cascade) var idImage: IDImage?

    init(
        id: UUID = UUID(),
        firstName: String,
        lastName: String,
        dateOfBirth: Date,
        address: String? = nil,
        city: String? = nil,
        state: String? = nil,
        zipCode: String? = nil,
        idNumber: String,
        idState: String,
        idExpirationDate: Date
    ) {
        self.id = id
        self.firstName = firstName
        self.lastName = lastName
        self.dateOfBirth = dateOfBirth
        self.address = address
        self.city = city
        self.state = state
        self.zipCode = zipCode
        self.idNumber = idNumber
        self.idState = idState
        self.idExpirationDate = idExpirationDate
        self.createdAt = Date()
    }
}
```

### IDImage

The `IDImage` entity stores a reference to the client's identification document image.

| Attribute     | Type   | Description                 | Validation     |
| ------------- | ------ | --------------------------- | -------------- |
| `id`          | UUID   | Unique identifier           | Auto-generated |
| `fileName`    | String | Name of the file in storage | Required       |
| `captureDate` | Date   | When the ID was scanned     | Auto-generated |

**Relationships:**

- `client`: One-to-one relationship with `Client`

```swift
// IDImage.swift
import Foundation
import SwiftData

@Model
final class IDImage {
    var id: UUID
    var fileName: String
    var captureDate: Date

    @Relationship(.deny) var client: Client?

    init(id: UUID = UUID(), fileName: String) {
        self.id = id
        self.fileName = fileName
        self.captureDate = Date()
    }
}
```

### ConsentForm

The `ConsentForm` entity represents a signed consent document.

| Attribute            | Type   | Description                    | Validation           |
| -------------------- | ------ | ------------------------------ | -------------------- |
| `id`                 | UUID   | Unique identifier              | Auto-generated       |
| `formType`           | String | Type of consent form           | Required, enumerated |
| `serviceDescription` | String | Description of service         | Optional             |
| `signatureFileName`  | String | Name of signature file         | Required             |
| `formFileName`       | String | Name of the generated form PDF | Required             |
| `signedDate`         | Date   | When form was signed           | Auto-generated       |

**Relationships:**

- `client`: Many-to-one relationship with `Client`

```swift
// ConsentForm.swift
import Foundation
import SwiftData

@Model
final class ConsentForm {
    var id: UUID
    var formType: String
    var serviceDescription: String?
    var signatureFileName: String
    var formFileName: String
    var signedDate: Date

    @Relationship(.deny) var client: Client?

    init(
        id: UUID = UUID(),
        formType: String,
        serviceDescription: String? = nil,
        signatureFileName: String,
        formFileName: String
    ) {
        self.id = id
        self.formType = formType
        self.serviceDescription = serviceDescription
        self.signatureFileName = signatureFileName
        self.formFileName = formFileName
        self.signedDate = Date()
    }
}
```

### FormType

An enumeration to define the types of consent forms available in the application.

```swift
// FormType.swift
import Foundation

enum FormType: String, CaseIterable, Codable {
    case tattoo = "Tattoo Consent"
    case piercing = "Piercing Consent"
    case coverup = "Cover-up Consent"
    case removal = "Removal Consent"
    case jewelry = "Jewelry Consent"
    case aftercare = "Aftercare Instructions"
}
```

## Entity Relationship Diagram

```mermaid
erDiagram
    CLIENT ||--o{ CONSENT_FORM : "has"
    CLIENT ||--|| ID_IMAGE : "has"

    CLIENT {
        UUID id
        string firstName
        string lastName
        date dateOfBirth
        string address
        string city
        string state
        string zipCode
        string idNumber
        string idState
        date idExpirationDate
        date createdAt
    }

    ID_IMAGE {
        UUID id
        string fileName
        date captureDate
    }

    CONSENT_FORM {
        UUID id
        string formType
        string serviceDescription
        string signatureFileName
        string formFileName
        date signedDate
    }
```

## File Storage Structure

In addition to the SwiftData models, IconInk uses FileManager to store actual document files:

```
/Documents/
  /id_images/       # Client ID document images
  /signatures/      # Client signature images
  /consent_forms/   # Generated PDF consent forms
```

Each file is named using its corresponding UUID to ensure uniqueness and proper referencing from the data model.

## Data Access Implementation

The application implements a repository pattern to provide clean access to the data layer:

```swift
// ClientRepository.swift (Example)
import Foundation
import SwiftData

struct ClientRepository {
    private let modelContext: ModelContext

    init(modelContext: ModelContext) {
        self.modelContext = modelContext
    }

    func saveClient(_ client: Client) throws {
        modelContext.insert(client)
        try modelContext.save()
    }

    func fetchClient(id: UUID) throws -> Client? {
        let predicate = #Predicate<Client> { client in
            client.id == id
        }
        let descriptor = FetchDescriptor<Client>(predicate: predicate)
        return try modelContext.fetch(descriptor).first
    }

    func deleteClient(_ client: Client) throws {
        modelContext.delete(client)
        try modelContext.save()
    }

    // Other repository methods...
}
```
