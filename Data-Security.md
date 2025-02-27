# Data Security

## Overview

IconInk implements comprehensive data security measures to protect sensitive client information, identification documents, and consent forms. The application follows a privacy-by-design approach, with all data stored exclusively on the device and protected using iOS's built-in security features.

This document outlines the security architecture, encryption mechanisms, access controls, and best practices implemented in the IconInk application.

## Security Architecture

```mermaid
flowchart TD
    A[User Data] --> B[Application Layer]
    B --> C[Security Layer]
    C --> D[Storage Layer]
    
    subgraph "Application Layer"
    B1[SwiftUI Views]
    B2[View Models]
    B3[Business Logic]
    end
    
    subgraph "Security Layer"
    C1[Authentication]
    C2[Encryption]
    C3[Access Control]
    C4[Data Validation]
    end
    
    subgraph "Storage Layer"
    D1[SwiftData]
    D2[FileManager]
    D3[Keychain]
    D4[UserDefaults]
    end
```

### Key Security Principles

1. **Local-Only Storage**: All data remains on the device, with no cloud synchronization
2. **Encryption at Rest**: Data is encrypted when stored using iOS data protection
3. **Secure Authentication**: Biometric or passcode protection for app access
4. **Access Controls**: Fine-grained permissions for app features
5. **Input Validation**: Verification of all data inputs to prevent injection attacks
6. **Minimal Data Collection**: Only collecting information necessary for operation

## Data Encryption

IconInk leverages iOS's built-in data protection mechanisms to ensure that all sensitive information is encrypted at rest:

### iOS Data Protection

The application uses the highest level of iOS Data Protection:

```swift
// File protection level set for all app files
let protectionAttribute: [FileAttributeKey: Any] = [
    .protectionKey: FileProtectionType.complete
]

// When creating directories
try fileManager.createDirectory(at: directoryURL, 
                              withIntermediateDirectories: true, 
                              attributes: protectionAttribute)

// When writing files
try data.write(to: fileURL, options: .completeFileProtection)
```

This ensures that:
- Files are encrypted with the user's device passcode
- Files cannot be accessed when the device is locked
- Data protection leverages hardware encryption on the device

### SwiftData Encryption

SwiftData databases inherit the app container's data protection level:

```swift
// Configure SwiftData with encryption
let modelConfiguration = ModelConfiguration(
    schema: Schema([Client.self, IDImage.self, ConsentForm.self]),
    isStoredInMemoryOnly: false,
    allowsSave: true
)

let modelContainer = try ModelContainer(
    for: Schema([Client.self, IDImage.self, ConsentForm.self]),
    configurations: [modelConfiguration]
)
```

### Sensitive Field Encryption

For particularly sensitive fields like ID numbers, additional encryption is applied:

```swift
import CryptoKit

class FieldEncryption {
    
    // Encrypt sensitive string data
    func encryptSensitiveData(_ data: String) -> String? {
        guard let dataToEncrypt = data.data(using: .utf8) else {
            return nil
        }
        
        do {
            // Get encryption key from secure storage
            guard let key = try getEncryptionKey() else {
                return nil
            }
            
            // Generate a random nonce
            let nonce = AES.GCM.Nonce()
            
            // Encrypt the data
            let sealedBox = try AES.GCM.seal(dataToEncrypt, using: key, nonce: nonce)
            
            // Convert to base64 string for storage
            guard let encrypted = sealedBox.combined?.base64EncodedString() else {
                return nil
            }
            
            return encrypted
        } catch {
            print("Encryption error: \(error)")
            return nil
        }
    }
    
    // Decrypt sensitive string data
    func decryptSensitiveData(_ encryptedData: String) -> String? {
        guard let data = Data(base64Encoded: encryptedData) else {
            return nil
        }
        
        do {
            // Get encryption key from secure storage
            guard let key = try getEncryptionKey() else {
                return nil
            }
            
            // Create sealed box from data
            let sealedBox = try AES.GCM.SealedBox(combined: data)
            
            // Decrypt the data
            let decryptedData = try AES.GCM.open(sealedBox, using: key)
            
            // Convert back to string
            guard let decryptedString = String(data: decryptedData, encoding: .utf8) else {
                return nil
            }
            
            return decryptedString
        } catch {
            print("Decryption error: \(error)")
            return nil
        }
    }
    
    // Get or create encryption key from secure storage
    private func getEncryptionKey() throws -> SymmetricKey? {
        let keyTag = "com.iconink.encryption.key"
        
        // Check if key exists in keychain
        if let existingKey = KeychainService.loadData(tag: keyTag) {
            return SymmetricKey(data: existingKey)
        }
        
        // Create new key
        let newKey = SymmetricKey(size: .bits256)
        let keyData = newKey.withUnsafeBytes { Data($0) }
        
        // Save to keychain
        if KeychainService.saveData(keyData, tag: keyTag) {
            return newKey
        }
        
        return nil
    }
}
```

## Keychain Integration

IconInk uses the iOS Keychain for storing sensitive credentials and encryption keys:

```swift
import Security

class KeychainService {
    
    // Save data to Keychain
    static func saveData(_ data: Data, tag: String) -> Bool {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrAccount as String: tag,
            kSecValueData as String: data,
            kSecAttrAccessible as String: kSecAttrAccessibleWhenUnlockedThisDeviceOnly
        ]
        
        // Delete any existing item
        SecItemDelete(query as CFDictionary)
        
        // Add the new item
        let status = SecItemAdd(query as CFDictionary, nil)
        return status == errSecSuccess
    }
    
    // Load data from Keychain
    static func loadData(tag: String) -> Data? {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrAccount as String: tag,
            kSecReturnData as String: true,
            kSecMatchLimit as String: kSecMatchLimitOne
        ]
        
        var result: AnyObject?
        let status = SecItemCopyMatching(query as CFDictionary, &result)
        
        if status == errSecSuccess {
            return result as? Data
        }
        
        return nil
    }
    
    // Delete data from Keychain
    static func deleteData(tag: String) -> Bool {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrAccount as String: tag
        ]
        
        let status = SecItemDelete(query as CFDictionary)
        return status == errSecSuccess
    }
}
```

## Secure File Management

IconInk implements secure file management practices for storing and managing document files:

```swift
import Foundation

class SecureFileManager {
    private let fileManager = FileManager.default
    
    // Create a secure directory with proper protection
    func createSecureDirectory(named directoryName: String) -> URL? {
        let documentsDirectory = fileManager.urls(for: .documentDirectory, in: .userDomainMask).first!
        let directoryURL = documentsDirectory.appendingPathComponent(directoryName)
        
        if !fileManager.fileExists(atPath: directoryURL.path) {
            do {
                try fileManager.createDirectory(at: directoryURL, 
                                             withIntermediateDirectories: true, 
                                             attributes: [.protectionKey: FileProtectionType.complete])
                return directoryURL
            } catch {
                print("Error creating directory: \(error)")
                return nil
            }
        }
        
        return directoryURL
    }
    
    // Save file with encryption
    func saveFile(_ data: Data, to directory: URL, withName fileName: String) -> URL? {
        let fileURL = directory.appendingPathComponent(fileName)
        
        do {
            try data.write(to: fileURL, options: .completeFileProtection)
            return fileURL
        } catch {
            print("Error saving file: \(error)")
            return nil
        }
    }
    
    // Read file securely
    func readFile(at url: URL) -> Data? {
        do {
            return try Data(contentsOf: url)
        } catch {
            print("Error reading file: \(error)")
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
    
    // Securely enumerate files in directory
    func listFiles(in directory: URL) -> [URL]? {
        do {
            let fileURLs = try fileManager.contentsOfDirectory(at: directory, 
                                                             includingPropertiesForKeys: nil)
            return fileURLs
        } catch {
            print("Error listing files: \(error)")
            return nil
        }
    }
}
```

## Data Access Controls

IconInk implements several layers of access controls to protect data:

### App-Level Authentication

As detailed in the Local Authentication documentation, the app requires biometric or passcode authentication before allowing access to any data.

### Data Repository Pattern

All data access is performed through repository classes that enforce validation and authorization:

```swift
import SwiftData
import Foundation

class ClientRepository {
    private let modelContext: ModelContext
    private let encryptionService: FieldEncryption
    
    init(modelContext: ModelContext) {
        self.modelContext = modelContext
        self.encryptionService = FieldEncryption()
    }
    
    // Create a new client with encrypted sensitive fields
    func createClient(firstName: String, lastName: String, dateOfBirth: Date,
                    idNumber: String, idState: String, idExpirationDate: Date,
                    address: String? = nil, city: String? = nil,
                    state: String? = nil, zipCode: String? = nil) throws -> Client {
        
        // Validate input data
        guard validateClientData(firstName: firstName, lastName: lastName,
                              dateOfBirth: dateOfBirth, idNumber: idNumber,
                              idState: idState, idExpirationDate: idExpirationDate) else {
            throw RepositoryError.validationFailed
        }
        
        // Encrypt sensitive data
        guard let encryptedIDNumber = encryptionService.encryptSensitiveData(idNumber) else {
            throw RepositoryError.encryptionFailed
        }
        
        // Create client object
        let client = Client(
            firstName: firstName,
            lastName: lastName,
            dateOfBirth: dateOfBirth,
            address: address,
            city: city,
            state: state,
            zipCode: zipCode,
            idNumber: encryptedIDNumber,  // Store encrypted value
            idState: idState,
            idExpirationDate: idExpirationDate
        )
        
        // Save to database
        modelContext.insert(client)
        try modelContext.save()
        
        return client
    }
    
    // Get client with decrypted fields
    func getClient(id: UUID) throws -> Client? {
        let predicate = #Predicate<Client> { client in
            client.id == id
        }
        
        let descriptor = FetchDescriptor<Client>(predicate: predicate)
        let clients = try modelContext.fetch(descriptor)
        
        guard let client = clients.first else {
            return nil
        }
        
        // Decrypt sensitive fields when accessed
        // Note: This happens in memory only
        if let decryptedIDNumber = encryptionService.decryptSensitiveData(client.idNumber) {
            // For security, we don't modify the stored value, but return a copy with decrypted data
            let decryptedClient = client.copy() as! Client
            decryptedClient.idNumber = decryptedIDNumber
            return decryptedClient
        }
        
        return client
    }
    
    // Delete client and associated data
    func deleteClient(_ client: Client) throws {
        // Delete associated ID image if it exists
        if let idImage = client.idImage {
            if let fileName = idImage.fileName {
                let fileManager = SecureFileManager()
                let documentsDirectory = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask).first!
                let imagesDirectory = documentsDirectory.appendingPathComponent("id_images")
                let imageURL = imagesDirectory.appendingPathComponent(fileName)
                _ = fileManager.deleteFile(at: imageURL)
            }
            modelContext.delete(idImage)
        }
        
        // Delete associated consent forms
        if let consentForms = client.consentForms {
            for form in consentForms {
                // Delete form files
                let fileManager = SecureFileManager()
                let documentsDirectory = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask).first!
                let formsDirectory = documentsDirectory.appendingPathComponent("consent_forms")
                
                if let formFileName = form.formFileName {
                    let formURL = formsDirectory.appendingPathComponent(formFileName)
                    _ = fileManager.deleteFile(at: formURL)
                }
                
                if let signatureFileName = form.signatureFileName {
                    let signaturesDirectory = documentsDirectory.appendingPathComponent("signatures")
                    let signatureURL = signaturesDirectory.appendingPathComponent(signatureFileName)
                    _ = fileManager.deleteFile(at: signatureURL)
                }
                
                modelContext.delete(form)
            }
        }
        
        // Delete client
        modelContext.delete(client)
        try modelContext.save()
    }
    
    // Validate client data
    private func validateClientData(firstName: String, lastName: String,
                                 dateOfBirth: Date, idNumber: String,
                                 idState: String, idExpirationDate: Date) -> Bool {
        // Validate required fields aren't empty
        guard !firstName.isEmpty, !lastName.isEmpty, !idNumber.isEmpty, !idState.isEmpty else {
            return false
        }
        
        // Validate date of birth (client must be 18+ years old)
        let calendar = Calendar.current
        let now = Date()
        let ageComponents = calendar.dateComponents([.year], from: dateOfBirth, to: now)
        guard let age = ageComponents.year, age >= 18 else {
            return false
        }
        
        // Validate ID expiration date is in the future
        guard idExpirationDate > now else {
            return false
        }
        
        // Validate ID state format (2-letter code)
        guard idState.count == 2, idState == idState.uppercased() else {
            return false
        }
        
        return true
    }
}

enum RepositoryError: Error {
    case validationFailed
    case encryptionFailed
    case saveFailed
    case notFound
    case accessDenied
}
```

## Security Monitoring

IconInk incorporates security monitoring to track potential issues:

### App State Monitoring

```swift
class SecurityMonitor {
    static let shared = SecurityMonitor()
    
    private var securityEvents: [SecurityEvent] = []
    private let maxStoredEvents = 100
    
    private init() {
        setupNotificationObservers()
    }
    
    private func setupNotificationObservers() {
        // Monitor authentication attempts
        NotificationCenter.default.addObserver(self, 
                                             selector: #selector(authenticationAttempted(_:)), 
                                             name: NSNotification.Name("AuthenticationAttempt"), 
                                             object: nil)
        
        // Monitor failed authentication attempts
        NotificationCenter.default.addObserver(self, 
                                             selector: #selector(authenticationFailed(_:)), 
                                             name: NSNotification.Name("AuthenticationFailed"), 
                                             object: nil)
        
        // Monitor file access
        NotificationCenter.default.addObserver(self, 
                                             selector: #selector(fileAccessed(_:)), 
                                             name: NSNotification.Name("FileAccessed"), 
                                             object: nil)
    }
    
    @objc private func authenticationAttempted(_ notification: Notification) {
        let event = SecurityEvent(type: .authenticationAttempt, 
                               timestamp: Date(), 
                               details: notification.userInfo)
        addEvent(event)
    }
    
    @objc private func authenticationFailed(_ notification: Notification) {
        let event = SecurityEvent(type: .authenticationFailed, 
                               timestamp: Date(), 
                               details: notification.userInfo)
        addEvent(event)
        
        // Check for potential brute force attempts
        checkForBruteForceAttempts()
    }
    
    @objc private func fileAccessed(_ notification: Notification) {
        let event = SecurityEvent(type: .fileAccess, 
                               timestamp: Date(), 
                               details: notification.userInfo)
        addEvent(event)
    }
    
    private func addEvent(_ event: SecurityEvent) {
        securityEvents.append(event)
        if securityEvents.count > maxStoredEvents {
            securityEvents.removeFirst()
        }
        
        // Save events to persistent storage
        saveEvents()
    }
    
    private func checkForBruteForceAttempts() {
        let recentFailures = securityEvents.filter { event in
            if case .authenticationFailed = event.type {
                return event.timestamp > Date().addingTimeInterval(-300) // Last 5 minutes
            }
            return false
        }
        
        if recentFailures.count >= 5 {
            // Potential brute force attack, implement temporary lockout
            NotificationCenter.default.post(name: NSNotification.Name("TemporaryLockout"), 
                                          object: nil)
        }
    }
    
    private func saveEvents() {
        // Save events to secure storage
        // Implementation omitted for brevity
    }
}

struct SecurityEvent {
    enum EventType {
        case authenticationAttempt
        case authenticationFailed
        case fileAccess
        case sensitiveDataAccess
        case dataExport
        case appLaunched
        case appEnteredBackground
        case appBecameActive
    }
    
    let id = UUID()
    let type: EventType
    let timestamp: Date
    let details: [AnyHashable: Any]?
}
```

## Secure Data Deletion

When data is deleted, IconInk ensures it's properly removed from the device:

```swift
class DataWiper {
    
    // Securely delete all app data
    func securelyWipeAllData() throws {
        // 1. Delete SwiftData database
        try deleteSwiftDataStore()
        
        // 2. Delete files
        try deleteAllFiles()
        
        // 3. Clear KeyChain items
        clearKeychain()
        
        // 4. Reset UserDefaults
        resetUserDefaults()
    }
    
    // Delete the SwiftData store
    private func deleteSwiftDataStore() throws {
        let appGroup = Bundle.main.object(forInfoDictionaryKey: "AppGroup") as? String
        
        let url = URL.applicationSupportDirectory
            .appending(component: appGroup ?? Bundle.main.bundleIdentifier ?? "")
            .appending(component: "default.store")
        
        if FileManager.default.fileExists(atPath: url.path) {
            try FileManager.default.removeItem(at: url)
        }
    }
    
    // Delete all document files
    private func deleteAllFiles() throws {
        let documentsDirectory = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask).first!
        
        // Get list of items in documents directory
        let fileURLs = try FileManager.default.contentsOfDirectory(at: documentsDirectory, 
                                                                includingPropertiesForKeys: nil)
        
        // Delete each item
        for fileURL in fileURLs {
            try FileManager.default.removeItem(at: fileURL)
        }
    }
    
    // Clear all keychain items for the app
    private func clearKeychain() {
        let secItemClasses = [
            kSecClassGenericPassword,
            kSecClassInternetPassword,
            kSecClassCertificate,
            kSecClassKey,
            kSecClassIdentity
        ]
        
        for secItemClass in secItemClasses {
            let query: [String: Any] = [kSecClass as String: secItemClass]
            SecItemDelete(query as CFDictionary)
        }
    }
    
    // Reset all user defaults
    private func resetUserDefaults() {
        if let bundleID = Bundle.main.bundleIdentifier {
            UserDefaults.standard.removePersistentDomain(forName: bundleID)
        }
    }
}
```

## Data Export Controls

When data is exported from the app (for backups or sharing), it's properly protected:

```swift
import Foundation
import CryptoKit

class SecureDataExporter {
    
    // Export data with password protection
    func exportEncryptedBackup(password: String) throws -> URL {
        // 1. Create a temporary directory for export
        let tempDirectory = FileManager.default.temporaryDirectory
            .appendingPathComponent(UUID().uuidString)
        
        try FileManager.default.createDirectory(at: tempDirectory, 
                                             withIntermediateDirectories: true)
        
        // 2. Export database to JSON
        let databaseJSON = try exportDatabaseToJSON()
        let databaseURL = tempDirectory.appendingPathComponent("database.json")
        try databaseJSON.write(to: databaseURL)
        
        // 3. Copy document files
        try copyDocumentFiles(to: tempDirectory)
        
        // 4. Create archive
        let archiveURL = FileManager.default.temporaryDirectory
            .appendingPathComponent("IconInkBackup_\(Date().ISO8601Format()).zip")
        
        try createZipArchive(from: tempDirectory, to: archiveURL)
        
        // 5. Encrypt the archive with the password
        let encryptedURL = try encryptFile(at: archiveURL, withPassword: password)
        
        // 6. Clean up temporary files
        try FileManager.default.removeItem(at: tempDirectory)
        try FileManager.default.removeItem(at: archiveURL)
        
        return encryptedURL
    }
    
    // Export database as JSON
    private func exportDatabaseToJSON() throws -> Data {
        // Implementation omitted for brevity
        // This would query SwiftData and convert to JSON
        return Data()
    }
    
    // Copy document files to export directory
    private func copyDocumentFiles(to directory: URL) throws {
        let documentsDirectory = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask).first!
        
        // Create subdirectories
        let idImagesDir = directory.appendingPathComponent("id_images")
        let signaturesDir = directory.appendingPathComponent("signatures")
        let formsDir = directory.appendingPathComponent("consent_forms")
        
        try FileManager.default.createDirectory(at: idImagesDir, withIntermediateDirectories: true)
        try FileManager.default.createDirectory(at: signaturesDir, withIntermediateDirectories: true)
        try FileManager.default.createDirectory(at: formsDir, withIntermediateDirectories: true)
        
        // Copy ID images
        let sourceImagesDir = documentsDirectory.appendingPathComponent("id_images")
        if FileManager.default.fileExists(atPath: sourceImagesDir.path) {
            let imageFiles = try FileManager.default.contentsOfDirectory(at: sourceImagesDir, 
                                                                      includingPropertiesForKeys: nil)
            for file in imageFiles {
                let destination = idImagesDir.appendingPathComponent(file.lastPathComponent)
                try FileManager.default.copyItem(at: file, to: destination)
            }
        }
        
        // Copy signatures and forms (similar to above)
        // Implementation omitted for brevity
    }
    
    // Create ZIP archive
    private func createZipArchive(from sourceDirectory: URL, to destinationURL: URL) throws {
        // Implementation omitted for brevity
        // This would use a ZIP library to create an archive
    }
    
    // Encrypt file with password
    private func encryptFile(at fileURL: URL, withPassword password: String) throws -> URL {
        let fileData = try Data(contentsOf: fileURL)
        
        // Derive key from password
        let salt = "IconInkSecureSalt".data(using: .utf8)!
        let key = PBKDF2.deriveKey(fromPassword: password, salt: salt, keyByteCount: 32)
        
        // Generate random nonce
        let nonce = AES.GCM.Nonce()
        
        // Encrypt the data
        let sealedBox = try AES.GCM.seal(fileData, using: SymmetricKey(data: key), nonce: nonce)
        
        // Create encrypted file
        let encryptedURL = fileURL.deletingPathExtension().appendingPathExtension("encrypted")
        
        // Write nonce and sealed data to file
        var encryptedData = Data()
        encryptedData.append(nonce.withUnsafeBytes { Data($0) })
        
        if let sealedData = sealedBox.combined {
            encryptedData.append(sealedData)
            try encryptedData.write(to: encryptedURL)
            return encryptedURL
        } else {
            throw NSError(domain: "EncryptionError", code: -1, userInfo: nil)
        }
    }
}

// Helper for PBKDF2 key derivation
struct PBKDF2 {
    static func deriveKey(fromPassword password: String, salt: Data, keyByteCount: Int) -> Data {
        let passwordData = password.data(using: .utf8)!
        var derivedKeyData = Data(repeating: 0, count: keyByteCount)
        
        // Derive the key using PBKDF2
        let derivationStatus = derivedKeyData.withUnsafeMutableBytes { derivedKeyBytes in
            salt.withUnsafeBytes { saltBytes in
                CCKeyDerivationPBKDF(
                    CCPBKDFAlgorithm(kCCPBKDF2),
                    password, passwordData.count,
                    saltBytes.baseAddress, salt.count,
                    CCPseudoRandomAlgorithm(kCCPRFHmacAlgSHA256),
                    100000,
                    derivedKeyBytes.baseAddress, keyByteCount
                )
            }
        }
        
        if derivationStatus == kCCSuccess {
            return derivedKeyData
        } else {
            fatalError("Error deriving key: \(derivationStatus)")
        }
    }
}
```

## Best Practices for Users

IconInk includes documentation and UI guidance to help users maintain security:

1. **Device Security**:
   - Keep iOS updated to the latest version
   - Use a strong device passcode
   - Enable Face ID or Touch ID on the device
   - Enable "Find My" to remotely wipe the device if lost

2. **App Security**:
   - Enable app lock in the security settings
   - Set appropriate timeout for automatic locking
   - Don't share the device with others while using the app
   - Regularly back up data using the secure export feature

3. **Data Management**:
   - Regularly review and delete unnecessary client records
   - Verify client identity before storing their information
   - Only capture essential information required for consent forms
   - Use the secure wipe function when transferring ownership of the device

## Security Limitations

While IconInk implements comprehensive security measures, users should be aware of certain limitations:

1. **Device Security Dependency**: The app relies on the security of the underlying device
2. **Jailbreak Risks**: Security cannot be guaranteed on jailbroken devices
3. **Physical Access**: Protection against sophisticated physical access attacks is limited
4. **Backups**: If device backups are not encrypted, app data could be exposed

## Security Compliance

IconInk's security architecture is designed with consideration for:

1. **HIPAA Considerations**: While tattoo/piercing shops aren't typically HIPAA-covered entities, the app follows similar principles for protecting personal information
2. **GDPR Principles**: Implementing data minimization, purpose limitation, and security measures
3. **CCPA Guidelines**: Providing transparency about data collection and storage

## Future Security Enhancements

Planned security improvements for future releases:

1. **Enhanced Audit Logging**: More comprehensive security event tracking
2. **Selective Data Wiping**: Ability to delete specific client records completely
3. **Secure Sharing**: Protected method to share consent forms with clients
4. **Security Self-Assessment**: Built-in security check to verify app configuration
5. **Secure Enclave Integration**: Deeper integration with device secure enclave for key protection 