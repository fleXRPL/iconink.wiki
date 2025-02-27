# Architecture

## System Overview

IconInk follows a modern iOS architecture based on the Model-View-ViewModel (MVVM) pattern, utilizing SwiftUI for the user interface and SwiftData for persistence. The application is designed to be completely self-contained on the iOS device, with no external dependencies or cloud services.

## Architectural Layers

The application is organized into distinct layers with specific responsibilities, promoting separation of concerns and maintainability.

```mermaid
flowchart TD
    subgraph "Presentation Layer"
        A[SwiftUI Views]
        B[ViewModels]
    end

    subgraph "Business Layer"
        D[Services]
        F[Validators]
    end

    subgraph "Data Layer"
        G[Repositories]
        I[SwiftData Models]
    end

    subgraph "Core Modules"
        J[ID Scanner]
        K[Form Manager]
        L[Local Authentication]
    end

    subgraph "Device Integration"
        M[Camera Access]
        N[Storage Access]
        O[Biometrics]
    end

    subgraph "Utilities"
        P[Extensions]
        Q[Helpers]
    end

    A <--> B
    B <--> D
    D <--> G
    D <--> F
    G <--> I
    J <--> D
    K <--> D
    L <--> D
    J <--> M
    K <--> N
    L <--> O
    P <-.-> A
    P <-.-> B
    Q <-.-> D
    Q <-.-> G
```

## MVVM Implementation

The MVVM pattern is central to IconInk's architecture, creating a clear separation between UI and business logic.

```mermaid
sequenceDiagram
    participant V as SwiftUI View
    participant VM as ViewModel
    participant S as Service
    participant R as Repository
    participant SD as SwiftData

    V->>VM: User Action
    VM->>S: Request Operation
    S->>R: Execute Business Logic
    R->>SD: Data Operation
    SD-->>R: Data Result
    R-->>S: Processed Data
    S-->>VM: Operation Result
    VM-->>V: Update UI State

    Note over V,VM: Presentation Layer
    Note over S: Business Layer
    Note over R,SD: Data Layer
```

## Module Organization

IconInk is organized into feature modules with clear boundaries and dependencies.

```mermaid
classDiagram
    class App {
        +@main App
        +ModelContainer
    }

    class Core {
        +SwiftUI Components
        +Formatters
        +Validators
    }

    class IDScannerModule {
        +ScannerView
        +ScannerViewModel
        +IDScannerService
        +VisionManager
    }

    class FormModule {
        +FormView
        +FormViewModel
        +FormGenerationService
        +SignatureView
    }

    class ClientModule {
        +ClientListView
        +ClientDetailView
        +ClientViewModel
    }

    class AuthModule {
        +AppLockView
        +AuthViewModel
        +BiometricManager
    }

    class DataModule {
        +SwiftDataManager
        +Repositories
        +FileManager
    }

    App --> Core
    App --> IDScannerModule
    App --> FormModule
    App --> ClientModule
    App --> AuthModule
    App --> DataModule

    IDScannerModule --> DataModule
    FormModule --> DataModule
    ClientModule --> DataModule
    AuthModule --> Core
```

## Key Subsystems

### User Interface (SwiftUI)

The application uses SwiftUI for all user interface components, providing a modern, declarative approach to UI development that integrates seamlessly with iOS features:

```mermaid
graph TD
    A[App] --> B[MainView]
    B --> C[ClientListView]
    B --> D[IDScannerView]
    B --> E[FormGenerationView]
    B --> F[SettingsView]

    C --> C1[ClientDetailView]
    C --> C2[ClientSearchView]

    D --> D1[CameraView]
    D --> D2[IDResultView]

    E --> E1[FormPreviewView]
    E --> E2[SignatureView]
    E --> E3[CompletedFormView]
```

### Data Persistence (SwiftData)

SwiftData provides a modern, Swift-native approach to data persistence:

```mermaid
graph TD
    A[SwiftDataManager] --> B[ModelContainer]
    B --> C[ModelContext]
    C --> D[Client Model]
    C --> E[ID Image Model]
    C --> F[Consent Form Model]

    G[Repository Layer] --> C

    H[FileManager] --> I[ID Images Directory]
    H --> J[Signature Images Directory]
    H --> K[Consent Form PDFs Directory]
```

### ID Document Scanning

The application uses Vision and VisionKit frameworks to scan and process identification documents:

```mermaid
sequenceDiagram
    participant U as User
    participant V as ScannerView
    participant VM as ScannerViewModel
    participant DC as DocumentCamera
    participant VF as Vision Framework
    participant DB as SwiftData

    U->>V: Tap "Scan ID"
    V->>DC: Present document scanner
    U->>DC: Capture ID document
    DC->>VM: Return document image
    VM->>VF: Process image with OCR
    VF->>VM: Return extracted text
    VM->>VM: Parse information
    VM->>DB: Save client and ID image
    VM->>V: Update UI with result
```

### PDF Form Generation

The application uses PDFKit to generate consent forms with client information and an ID image overlay:

```mermaid
sequenceDiagram
    participant V as FormView
    participant VM as FormViewModel
    participant FS as FormService
    participant PDF as PDFGenerator
    participant DB as SwiftData

    V->>VM: Request form generation
    VM->>FS: Generate form for client
    FS->>DB: Fetch client data
    DB->>FS: Return client data
    FS->>PDF: Create PDF with client info
    FS->>PDF: Add ID image overlay
    PDF->>FS: Return completed PDF
    FS->>VM: Return form document
    VM->>V: Update UI with form
    V->>V: Show form for review
```

## Security Architecture

Security is implemented through iOS native features:

```mermaid
flowchart TD
    subgraph "Device Security"
        A[Biometric Authentication]
        B[Device Passcode]
        C[iOS Data Protection]
    end

    subgraph "Application Security"
        D[App Lock]
        E[Data Encryption]
        F[Input Validation]
    end

    subgraph "File Security"
        G[File Protection Complete]
        H[Secure File Naming]
        I[File Access Control]
    end

    A --> D
    B --> D
    C --> E
    C --> G
    D --> App
    E --> Data
    F --> Services
    G --> Documents
    H --> Documents
    I --> Documents
```

## SwiftData Model

The SwiftData model represents the domain entities and their relationships:

```mermaid
classDiagram
    class Client {
        +UUID id
        +String firstName
        +String lastName
        +Date dateOfBirth
        +String? address
        +String? city
        +String? state
        +String? zipCode
        +String idNumber
        +String idState
        +Date idExpirationDate
        +Date createdAt
        +IDImage? idImage
        +[ConsentForm]? consentForms
    }

    class IDImage {
        +UUID id
        +String fileName
        +Date captureDate
        +Client? client
    }

    class ConsentForm {
        +UUID id
        +String formType
        +String? serviceDescription
        +String signatureFileName
        +String formFileName
        +Date signedDate
        +Client? client
    }

    Client "1" -- "0..1" IDImage : has
    Client "1" -- "0..*" ConsentForm : has
```

## View Models

View models serve as the intermediary between the UI and business logic:

```mermaid
classDiagram
    class BaseViewModel {
        +publisher<State> state
        +handleIntent(Intent)
        +updateState(State)
    }

    class IDScannerViewModel {
        +IDScannerState state
        +scanID()
        +processIDImage(UIImage)
        +saveClientInformation(IDInformation)
    }

    class FormViewModel {
        +FormState state
        +generateForm(Client)
        +captureSignature(UIImage)
        +completeForm()
        +saveToPDF()
    }

    class ClientListViewModel {
        +ClientListState state
        +fetchClients()
        +searchClients(String)
        +deleteClient(Client)
    }

    BaseViewModel <|-- IDScannerViewModel
    BaseViewModel <|-- FormViewModel
    BaseViewModel <|-- ClientListViewModel
```

## Data Flow

The following diagram illustrates how data flows through the application during a typical use case:

```mermaid
flowchart TD
    A[User Interface] --> B{User Action}
    B -->|Scan ID| C[ID Scanner]
    B -->|Sign Form| D[Form Generation]
    B -->|Browse Clients| E[Client List]

    C --> F[Vision OCR Processing]
    F --> G[Extract Client Info]
    G --> H[Save Client]
    H --> I[Display ID Result]

    I --> J[Generate Consent Form]
    J --> K[Display Form for Review]
    K --> L[Capture Signature]
    L --> M[Create Final PDF]
    M --> N[Save Form with ID Overlay]

    E --> O[SwiftData Query]
    O --> P[Display Client List]
    P --> Q[Client Detail]
    Q --> R[Show Client Forms]
```

## Implementation Approach

### SwiftUI Views

The application uses SwiftUI's declarative approach to UI development:

```swift
// Example of a SwiftUI view structure
struct MainView: View {
    @StateObject private var authViewModel = AuthViewModel()

    var body: some View {
        if authViewModel.isAuthenticated {
            TabView {
                ClientListView()
                    .tabItem {
                        Label("Clients", systemImage: "person.3")
                    }

                IDScannerView()
                    .tabItem {
                        Label("Scan ID", systemImage: "camera")
                    }

                SettingsView()
                    .tabItem {
                        Label("Settings", systemImage: "gear")
                    }
            }
        } else {
            AuthenticationView()
                .environmentObject(authViewModel)
        }
    }
}
```

### SwiftData Models

The models are defined using SwiftData's macro-based approach:

```swift
// Example of a SwiftData model
import Foundation
import SwiftData

@Model
final class Client {
    var id: UUID
    var firstName: String
    var lastName: String
    var dateOfBirth: Date
    var idNumber: String
    var idState: String
    var idExpirationDate: Date
    var createdAt: Date

    var address: String?
    var city: String?
    var state: String?
    var zipCode: String?

    @Relationship(.cascade) var idImage: IDImage?
    @Relationship(.cascade) var consentForms: [ConsentForm]?

    init(id: UUID = UUID(),
         firstName: String,
         lastName: String,
         dateOfBirth: Date,
         idNumber: String,
         idState: String,
         idExpirationDate: Date) {
        self.id = id
        self.firstName = firstName
        self.lastName = lastName
        self.dateOfBirth = dateOfBirth
        self.idNumber = idNumber
        self.idState = idState
        self.idExpirationDate = idExpirationDate
        self.createdAt = Date()
        self.consentForms = []
    }
}
```

### View Models

View models handle the business logic and state management:

```swift
// Example of a ViewModel
import Foundation
import Combine

class IDScannerViewModel: ObservableObject {
    private let idScannerService: IDScannerServiceProtocol
    private let clientRepository: ClientRepository
    private var cancellables = Set<AnyCancellable>()

    @Published var state: IDScannerState = .idle

    init(idScannerService: IDScannerServiceProtocol = IDScannerService(),
         clientRepository: ClientRepository = ClientRepository()) {
        self.idScannerService = idScannerService
        self.clientRepository = clientRepository
    }

    func scanID() {
        state = .scanning

        idScannerService.scanID { [weak self] result in
            DispatchQueue.main.async {
                switch result {
                case .success(let scanResult):
                    self?.state = .scanned(scanResult)
                case .failure(let error):
                    self?.state = .error(error)
                }
            }
        }
    }

    // Other methods...
}

// State definition
enum IDScannerState {
    case idle
    case scanning
    case scanned(IDScanResult)
    case saving
    case saved(Client)
    case error(Error)
}
```

## Extensibility

The architecture is designed to be modular and extensible while maintaining the simplicity of the MVP approach. Key extension points include:

1. **Additional Form Types**: New consent form types can be added through the FormType enum
2. **Enhanced ID Verification**: More sophisticated ID validation can be implemented
3. **Data Export**: Optional functionality to export data to PDF or CSV
4. **Customizable Forms**: Future capability to customize the consent form template
