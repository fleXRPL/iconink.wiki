# Data Storage & Security

## Storage Architecture

IconInk implements a simple but secure storage strategy to ensure data is stored efficiently and securely on the iOS device. All data is maintained locally, with no external cloud dependencies, making the app completely self-contained.

## Storage Components

### SwiftData

SwiftData serves as the primary structured data storage mechanism for IconInk:

- **Modern Persistence Framework**: Apple's latest data persistence technology
- **Schema Management**: Handles the relational schema described in the Data Model documentation
- **Data Validation**: Enforces data integrity through validation rules
- **Persistence**: Manages SQLite database on the device
- **Migrations**: Handles schema migrations during app updates
- **Thread Safety**: Provides thread-safe access to persistent data

### Document Storage

For documents and files (consent forms, signatures, ID images), IconInk uses FileManager with enhanced security:

- **Directory Structure**:

  ```
  /Documents/
    /id_images/       # ID document images
    /signatures/      # Client signature images
    /consent_forms/   # Generated PDF consent forms
  ```

- **File Naming Convention**: `{UUID}.{extension}`
- **Metadata Storage**: File references stored in SwiftData with metadata

### Local Authentication

For app access security:

- **Biometric Authentication**: Optional Touch ID/Face ID protection
- **Device Passcode**: Fallback security mechanism

## Data Security

### Encryption Strategy

IconInk implements a straightforward but effective encryption strategy:

1. **Data-at-Rest Encryption**:

   - Leverages iOS built-in data protection for file encryption
   - Sensitive string attributes encrypted before storage

2. **Encryption Implementation**:

   ```mermaid
   flowchart TD
       A[Sensitive Data] -->|iOS Security Framework| B[Encryption]
       B --> C[Encrypted Storage]
       D[LocalAuthentication] -->|Authenticates| E[User]
       E -->|Grants Access to| C
   ```

3. **Key Management**:
   - Utilizes iOS secure enclave where available
   - Device-specific keys using iOS security framework

### Privacy Measures

IconInk is designed with privacy as a core principle:

1. **Data Minimization**: Only collecting information essential for service provision
2. **Local-Only Storage**: All data stored on device only (no cloud sync)
3. **Access Controls**: Device-level authentication for app access

## Backup & Recovery

### Local Backup

IconInk provides options for secure local backups:

1. **Encrypted Export**: Data export with password protection
2. **iTunes/Finder Backup**: Enabled for secure backup via iTunes/Finder

### Data Recovery

In case of device loss or application reinstallation:

1. **Import Functionality**: Restore from encrypted backup
2. **Data Validation**: Integrity checking during import

## SwiftData Implementation

```swift
// SwiftDataManager.swift
import SwiftData
import Foundation

@MainActor
class SwiftDataManager {
    static let shared = SwiftDataManager()

    private var container: ModelContainer

    private init() {
        let schema = Schema([Client.self, IDImage.self, ConsentForm.self])

        do {
            container = try ModelContainer(for: schema, configurations: [])
        } catch {
            fatalError("Failed to create ModelContainer: \(error.localizedDescription)")
        }
    }

    var mainContext: ModelContext {
        container.mainContext
    }

    func newContext() -> ModelContext {
        return ModelContext(container)
    }
}
```

## File Management Implementation

```swift
// SecureFileManager.swift
import Foundation
import CryptoKit

class SecureFileManager {
    static let shared = SecureFileManager()

    private let fileManager = FileManager.default

    // Get secure document directory paths
    func getIDImagesDirectory() -> URL {
        return getSecureDirectory(name: "id_images")
    }

    func getSignaturesDirectory() -> URL {
        return getSecureDirectory(name: "signatures")
    }

    func getConsentFormsDirectory() -> URL {
        return getSecureDirectory(name: "consent_forms")
    }

    private func getSecureDirectory(name: String) -> URL {
        let documentsDirectory = fileManager.urls(for: .documentDirectory, in: .userDomainMask).first!
        let directory = documentsDirectory.appendingPathComponent(name)

        if !fileManager.fileExists(atPath: directory.path) {
            do {
                try fileManager.createDirectory(at: directory, withIntermediateDirectories: true, attributes: [
                    FileAttributeKey.protectionKey: FileProtectionType.complete
                ])
            } catch {
                print("Error creating secure directory: \(error)")
            }
        }

        return directory
    }

    // Save data securely
    func saveData(_ data: Data, to directory: URL, withName name: String) -> URL? {
        do {
            let fileURL = directory.appendingPathComponent(name)
            try data.write(to: fileURL, options: .completeFileProtection)
            return fileURL
        } catch {
            print("Error saving data: \(error)")
            return nil
        }
    }

    // Read data securely
    func readData(from url: URL) -> Data? {
        do {
            return try Data(contentsOf: url)
        } catch {
            print("Error reading data: \(error)")
            return nil
        }
    }

    // Delete file securely
    func deleteFile(at url: URL) -> Bool {
        do {
            try fileManager.removeItem(at: url)
            return true
        } catch {
            print("Error deleting file: \(error)")
            return false
        }
    }
}
```

## Data Access Layer

IconInk implements a repository pattern to abstract data access operations:

```swift
// ConsentFormRepository.swift (Example)
import Foundation
import SwiftData

struct ConsentFormRepository {
    private let modelContext: ModelContext

    init(modelContext: ModelContext = SwiftDataManager.shared.mainContext) {
        self.modelContext = modelContext
    }

    // Create a new consent form
    func create(formType: String, serviceDescription: String?, signatureFileName: String, formFileName: String, client: Client) throws -> ConsentForm {
        let form = ConsentForm(
            formType: formType,
            serviceDescription: serviceDescription,
            signatureFileName: signatureFileName,
            formFileName: formFileName
        )

        form.client = client
        client.consentForms?.append(form)

        modelContext.insert(form)
        try modelContext.save()

        return form
    }

    // Fetch all consent forms for a client
    func fetchForClient(client: Client) throws -> [ConsentForm] {
        let predicate = #Predicate<ConsentForm> { form in
            form.client?.id == client.id
        }

        let descriptor = FetchDescriptor<ConsentForm>(predicate: predicate)
        return try modelContext.fetch(descriptor)
    }

    // Delete a consent form
    func delete(_ form: ConsentForm) throws {
        // Also delete associated files
        if let fileManager = SecureFileManager.shared {
            // Delete signature file
            let signaturesDir = fileManager.getSignaturesDirectory()
            let signatureURL = signaturesDir.appendingPathComponent(form.signatureFileName)
            _ = fileManager.deleteFile(at: signatureURL)

            // Delete form PDF file
            let formsDir = fileManager.getConsentFormsDirectory()
            let formURL = formsDir.appendingPathComponent(form.formFileName)
            _ = fileManager.deleteFile(at: formURL)
        }

        // Delete the data model
        modelContext.delete(form)
        try modelContext.save()
    }
}
```

## Security Best Practices

IconInk follows these security best practices:

1. **Data Minimization**: Only storing necessary information
2. **Local Storage Only**: No data leaves the device
3. **iOS Data Protection**: Utilizing built-in iOS security features
4. **Secure by Default**: Security enabled by default
5. **Authentication**: Biometric and/or passcode protection
6. **FileProtection**: Using Complete protection level for files
