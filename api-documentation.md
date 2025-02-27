# API Documentation

## Overview

IconInk is a standalone iOS application that doesn't rely on external web services for its functionality. Instead, it employs several internal modules for component communication and leverages system APIs for device functionality. This document outlines these interfaces and how they work together.

## Internal Module APIs

### ID Scanner Module

The ID Scanner module provides an interface for capturing and processing identification documents.

```swift
protocol IDScannerServiceProtocol {
    /// Initiates the scanning process
    /// - Parameter completion: Callback with the scan result
    func scanID(completion: @escaping (Result<IDScanResult, IDScannerError>) -> Void)

    /// Extracts information from an ID image
    /// - Parameters:
    ///   - image: The image containing an ID
    ///   - completion: Callback with the extracted data
    func extractInformation(from image: UIImage, completion: @escaping (Result<IDInformation, IDScannerError>) -> Void)

    /// Verifies the authenticity of an ID document
    /// - Parameters:
    ///   - idInfo: The extracted ID information
    ///   - image: The ID image
    ///   - completion: Callback with verification result
    func verifyID(idInfo: IDInformation, image: UIImage, completion: @escaping (Result<IDVerificationResult, IDScannerError>) -> Void)
}
```

#### Data Models

```swift
struct IDScanResult {
    let originalImage: UIImage
    let croppedImage: UIImage?
    let extractedInformation: IDInformation?
    let confidence: Float
}

struct IDInformation {
    let firstName: String
    let lastName: String
    let dateOfBirth: Date?
    let idNumber: String
    let expirationDate: Date?
    let address: String?
    let city: String?
    let state: String?
    let zipCode: String?
    let issuingAuthority: String?
}

enum IDScannerError: Error {
    case cameraUnavailable
    case processingFailed
    case noIDDetected
    case lowConfidence
    case extractionFailed
    case verificationFailed
    case unknownError(String)
}

struct IDVerificationResult {
    let isValid: Bool
    let confidenceScore: Float
    let validationChecks: [IDValidationCheck]
}

struct IDValidationCheck {
    let checkType: IDValidationType
    let passed: Bool
    let message: String?
}

enum IDValidationType {
    case expirationDate
    case documentFormat
    case ageRequirement
    case dataConsistency
}
```

### Form Management API

The Form Management module handles consent form generation and signing.

```swift
protocol FormServiceProtocol {
    /// Generates a form with client information
    /// - Parameters:
    ///   - client: The client information to populate the form
    ///   - completion: Callback with the generated form
    func generateForm(client: Client, completion: @escaping (Result<FormDocument, FormError>) -> Void)

    /// Captures and validates a signature
    /// - Parameters:
    ///   - signature: The captured signature image
    ///   - completion: Callback with the signature validation result
    func processSignature(signature: UIImage, completion: @escaping (Result<SignatureInfo, FormError>) -> Void)

    /// Finalizes and saves a completed form
    /// - Parameters:
    ///   - formDocument: The completed form document
    ///   - signature: The signature information
    ///   - idImage: The ID image to overlay
    ///   - completion: Callback with the saved form
    func completeForm(formDocument: FormDocument, signature: SignatureInfo, idImage: IDImage, completion: @escaping (Result<SavedForm, FormError>) -> Void)
}
```

#### Data Models

```swift
struct FormDocument {
    let id: UUID
    let title: String
    let content: String // HTML or Markdown
    let generatedDate: Date
    let formType: FormType
    let clientId: UUID
}

struct SignatureInfo {
    let id: UUID
    let image: UIImage
    let timestamp: Date
    let signatureData: Data // Raw signature data
}

struct SavedForm {
    let id: UUID
    let documentPath: URL
    let signaturePath: URL
    let completionDate: Date
    let clientId: UUID
}

enum FormType: String, Codable, CaseIterable {
    case tattoo = "Tattoo Consent"
    case piercing = "Piercing Consent"
    case coverup = "Cover-up Consent"
    case removal = "Removal Consent"
    case jewelry = "Jewelry Consent"
    case aftercare = "Aftercare Instructions"
}

enum FormError: Error {
    case generationFailed
    case invalidSignature
    case saveFailed
    case retrievalFailed
    case invalidData
    case unknownError(String)
}
```

### Data Management API

The Data Management module handles data persistence and retrieval using SwiftData.

```swift
protocol DataServiceProtocol {
    // Client operations
    func createClient(_ client: Client) throws
    func getClient(id: UUID) throws -> Client?
    func updateClient(_ client: Client) throws
    func searchClients(criteria: ClientSearchCriteria) throws -> [Client]
    func deleteClient(_ client: Client) throws

    // Form operations
    func saveForm(_ form: ConsentForm, client: Client) throws
    func getForm(id: UUID) throws -> ConsentForm?
    func getClientForms(clientId: UUID) throws -> [ConsentForm]
    func deleteForm(_ form: ConsentForm) throws
}
```

#### Data Models

```swift
struct ClientSearchCriteria {
    let name: String?
    let dateOfBirth: Date?
    let idNumber: String?
    let dateRange: DateInterval?
}

enum DataError: Error {
    case notFound
    case saveFailed
    case retrievalFailed
    case validationFailed
    case unknownError(String)
}
```

## System API Integration

IconInk integrates with several iOS system APIs for its functionality:

### VisionKit Integration

For document scanning and text recognition:

```swift
import VisionKit
import Vision

class IDDocumentScanner {
    private let documentCameraViewController = VNDocumentCameraViewController()
    private weak var presentingViewController: UIViewController?

    func scanDocument(from viewController: UIViewController, completion: @escaping (Result<UIImage, Error>) -> Void) {
        self.presentingViewController = viewController
        documentCameraViewController.delegate = self
        viewController.present(documentCameraViewController, animated: true)
        // Implementation continues with delegate methods
    }

    // Process the scanned document with Vision framework
    private func processDocument(_ scan: VNDocumentCameraScan) {
        let image = scan.imageOfPage(at: 0)
        let request = VNRecognizeTextRequest { (request, error) in
            // Process text recognition results
        }

        let handler = VNImageRequestHandler(image: image, options: [:])
        try? handler.perform([request])
    }
}
```

### LocalAuthentication Integration

For secure access to the application:

```swift
import LocalAuthentication

class BiometricAuthentication {
    func authenticateUser(reason: String, completion: @escaping (Result<Bool, Error>) -> Void) {
        let context = LAContext()
        var error: NSError?

        if context.canEvaluatePolicy(.deviceOwnerAuthenticationWithBiometrics, error: &error) {
            context.evaluatePolicy(.deviceOwnerAuthenticationWithBiometrics, localizedReason: reason) { success, error in
                if let error = error {
                    completion(.failure(error))
                } else {
                    completion(.success(success))
                }
            }
        } else {
            completion(.failure(error ?? NSError(domain: "BiometricAuthenticationError", code: -1, userInfo: nil)))
        }
    }
}
```

### SwiftData Integration

For data persistence:

```mermaid
sequenceDiagram
    participant VC as ViewController
    participant VM as ViewModel
    participant Repo as Repository
    participant SD as SwiftDataManager

    VC->>VM: requestData()
    VM->>Repo: fetchData()
    Repo->>SD: execute ModelContext Query
    SD->>SD: perform on context
    SD-->>Repo: return results
    Repo-->>VM: return processed data
    VM-->>VC: update with data
```

## API Usage Examples

### Scanning and Processing an ID

```swift
// In a SwiftUI View
struct IDScannerView: View {
    @StateObject private var viewModel = IDScannerViewModel()
    @State private var showScanner = false

    var body: some View {
        VStack {
            if let scanResult = viewModel.scanResult {
                // Display scan result
                ClientInfoView(info: scanResult.extractedInformation)
                IDImageView(image: scanResult.originalImage)
                Button("Proceed to Consent Form") {
                    viewModel.proceedToFormGeneration()
                }
            } else {
                Button("Scan ID") {
                    showScanner = true
                }
                .sheet(isPresented: $showScanner) {
                    DocumentScannerView { result in
                        switch result {
                        case .success(let image):
                            viewModel.processScannedID(image)
                        case .failure(let error):
                            viewModel.handleError(error)
                        }
                    }
                }
            }
        }
        .alert(item: $viewModel.error) { error in
            Alert(title: Text("Error"), message: Text(error.localizedDescription))
        }
    }
}

// ViewModel
class IDScannerViewModel: ObservableObject {
    private let scanner = IDScannerService()

    @Published var scanResult: IDScanResult?
    @Published var error: NSError?

    func processScannedID(_ image: UIImage) {
        scanner.extractInformation(from: image) { [weak self] result in
            DispatchQueue.main.async {
                switch result {
                case .success(let idInfo):
                    self?.scanResult = IDScanResult(
                        originalImage: image,
                        croppedImage: nil,
                        extractedInformation: idInfo,
                        confidence: 0.95
                    )
                case .failure(let error):
                    self?.error = error as NSError
                }
            }
        }
    }

    func proceedToFormGeneration() {
        // Navigate to form generation
    }

    func handleError(_ error: Error) {
        self.error = error as NSError
    }
}
```

### Generating and Completing a Consent Form

```swift
// In a SwiftUI View
struct ConsentFormView: View {
    @StateObject private var viewModel: ConsentFormViewModel
    @State private var showSignaturePad = false

    init(client: Client, idImage: IDImage) {
        _viewModel = StateObject(wrappedValue: ConsentFormViewModel(client: client, idImage: idImage))
    }

    var body: some View {
        VStack {
            if let formContent = viewModel.formContent {
                ScrollView {
                    Text(formContent)
                        .padding()
                }

                if viewModel.signature == nil {
                    Button("Sign Form") {
                        showSignaturePad = true
                    }
                    .sheet(isPresented: $showSignaturePad) {
                        SignaturePadView { signature in
                            viewModel.processSignature(signature)
                        }
                    }
                } else {
                    Image(uiImage: viewModel.signature!)
                        .resizable()
                        .scaledToFit()
                        .frame(height: 100)

                    Button("Complete Form") {
                        viewModel.completeForm()
                    }
                }
            } else {
                ProgressView("Generating form...")
            }
        }
        .onAppear {
            viewModel.generateForm()
        }
        .alert(item: $viewModel.error) { error in
            Alert(title: Text("Error"), message: Text(error.localizedDescription))
        }
    }
}

// ViewModel
class ConsentFormViewModel: ObservableObject {
    private let formService = FormService()
    private let client: Client
    private let idImage: IDImage

    @Published var formContent: String?
    @Published var signature: UIImage?
    @Published var error: NSError?

    init(client: Client, idImage: IDImage) {
        self.client = client
        self.idImage = idImage
    }

    func generateForm() {
        formService.generateForm(client: client) { [weak self] result in
            DispatchQueue.main.async {
                switch result {
                case .success(let document):
                    self?.formContent = document.content
                case .failure(let error):
                    self?.error = error as NSError
                }
            }
        }
    }

    func processSignature(_ signatureImage: UIImage) {
        signature = signatureImage
    }

    func completeForm() {
        guard let signature = signature else { return }

        let signatureInfo = SignatureInfo(
            id: UUID(),
            image: signature,
            timestamp: Date(),
            signatureData: signature.pngData() ?? Data()
        )

        // Placeholder for form document
        let formDocument = FormDocument(
            id: UUID(),
            title: "Consent Form",
            content: formContent ?? "",
            generatedDate: Date(),
            formType: .tattoo,
            clientId: client.id
        )

        formService.completeForm(formDocument: formDocument,
                                 signature: signatureInfo,
                                 idImage: idImage) { [weak self] result in
            DispatchQueue.main.async {
                switch result {
                case .success(_):
                    // Handle success (navigation, etc.)
                    print("Form completed successfully")
                case .failure(let error):
                    self?.error = error as NSError
                }
            }
        }
    }
}
```

## SwiftUI Integration

IconInk uses SwiftUI for its user interface, which seamlessly integrates with the internal APIs:

```swift
// Main App View Structure
@main
struct IconInkApp: App {
    let dataManager = SwiftDataManager.shared

    var body: some Scene {
        WindowGroup {
            ContentView()
                .modelContainer(dataManager.container)
        }
    }
}

// Client List View with SwiftData Integration
struct ClientListView: View {
    @Environment(\.modelContext) private var modelContext
    @Query private var clients: [Client]

    var body: some View {
        NavigationView {
            List {
                ForEach(clients) { client in
                    NavigationLink(destination: ClientDetailView(client: client)) {
                        VStack(alignment: .leading) {
                            Text("\(client.firstName) \(client.lastName)")
                                .font(.headline)
                            Text("ID: \(client.idNumber)")
                                .font(.subheadline)
                            Text("DOB: \(formattedDate(client.dateOfBirth))")
                                .font(.caption)
                        }
                    }
                }
                .onDelete(perform: deleteClients)
            }
            .navigationTitle("Clients")
            .toolbar {
                ToolbarItem(placement: .navigationBarTrailing) {
                    Button(action: addClient) {
                        Label("Add Client", systemImage: "plus")
                    }
                }
            }
        }
    }

    private func addClient() {
        // Navigate to ID scanner view
    }

    private func deleteClients(offsets: IndexSet) {
        withAnimation {
            for index in offsets {
                modelContext.delete(clients[index])
            }

            do {
                try modelContext.save()
            } catch {
                // Handle error
            }
        }
    }

    private func formattedDate(_ date: Date) -> String {
        let formatter = DateFormatter()
        formatter.dateStyle = .medium
        return formatter.string(from: date)
    }
}
```

## Security Considerations

IconInk's internal APIs are designed with security in mind:

1. **Local-Only Processing**: All data processing happens on the device
2. **Biometric Authentication**: Application access is protected using iOS biometric authentication
3. **Data Encryption**: Sensitive data is encrypted using iOS data protection
4. **Input Validation**: All user inputs are validated before processing
5. **Error Handling**: Comprehensive error handling to prevent data corruption
6. **Privacy by Design**: Minimizing data collection to only what's necessary
