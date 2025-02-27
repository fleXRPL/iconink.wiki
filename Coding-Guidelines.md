# Coding Guidelines

## Overview

This document outlines the coding standards and best practices for the IconInk iOS application. All developers contributing to the project should adhere to these guidelines to ensure consistency, maintainability, and high-quality code. These guidelines are specifically tailored for Swift, SwiftUI, and SwiftData development.

## Swift Style Guide

### Code Formatting

IconInk follows the [Swift API Design Guidelines](https://swift.org/documentation/api-design-guidelines/) and uses SwiftLint for enforcement.

#### Naming Conventions

- **Types** (classes, structs, enums, protocols): Use `UpperCamelCase`

  ```swift
  struct ClientRecord { }
  class ConsentFormGenerator { }
  enum FormType { }
  protocol StorageManaging { }
  ```

- **Variables and functions**: Use `lowerCamelCase`

  ```swift
  let clientName: String
  var formTemplates: [FormTemplate]
  func scanIdentificationCard() { }
  ```

- **Boolean properties and functions**: Should read as assertions

  ```swift
  var isSignatureValid: Bool
  var hasAcceptedTerms: Bool
  func isOldEnough(_ birthDate: Date) -> Bool
  ```

- **Enums**: Use singular names and `UpperCamelCase` for the enum name and cases
  ```swift
  enum FormType {
      case tattoo
      case piercing
      case removal
  }
  ```

#### Spacing and Indentation

- Use 4 spaces for indentation, not tabs
- Add a single space after colons in declarations
  ```swift
  let name: String
  ```
- Add a single space before and after operators
  ```swift
  let result = value1 + value2
  ```
- No spaces between a function name and opening parenthesis
  ```swift
  func doSomething() { }
  ```

#### Line Length

- Maximum line length should be 100 characters
- Break longer lines into multiple lines with 4-space indentation for continuation

#### File Organization

Each Swift file should follow this structure:

1. Import statements
2. Type/protocol declarations
3. Extensions (organized by protocol conformance or functionality)
4. Private helper methods

Example:

```swift
// MARK: - Imports
import SwiftUI
import SwiftData

// MARK: - ClientListView
struct ClientListView: View {
    // Properties
    @Query private var clients: [Client]

    // Body
    var body: some View {
        // Implementation
    }

    // MARK: - Actions
    func deleteClient(_ client: Client) {
        // Implementation
    }
}

// MARK: - ClientListView+Previews
extension ClientListView {
    static var previews: some View {
        // Preview implementation
    }
}
```

### Swift Language Best Practices

#### Optionals

- Avoid force unwrapping (`!`) except in testing or when you're absolutely certain a value exists
- Use optional binding or nil coalescing (`??`) when accessing optional values

  ```swift
  // Good
  if let image = client.idImage {
      // Use image
  }

  // Also good
  let name = client.middleName ?? ""

  // Avoid
  let image = client.idImage!  // Bad practice
  ```

#### Error Handling

- Use Swift's `do-catch` pattern for error handling
- Create detailed custom error types with descriptive messages

  ```swift
  enum ScannerError: Error {
      case cameraPermissionDenied
      case documentCaptureFailed
      case textRecognitionFailed(reason: String)
  }

  do {
      try scanner.scanDocument()
  } catch ScannerError.cameraPermissionDenied {
      showPermissionAlert()
  } catch let error as ScannerError {
      handleScannerError(error)
  } catch {
      handleUnexpectedError(error)
  }
  ```

#### Memory Management

- Avoid strong reference cycles, especially in closures
- Use `[weak self]` or `[unowned self]` in closures when appropriate
  ```swift
  someFunction { [weak self] result in
      guard let self = self else { return }
      self.updateUI(with: result)
  }
  ```

#### Access Control

- Be explicit about access control
- Use the most restrictive level that works for your code:
  - `private`: Accessible only within the type
  - `fileprivate`: Accessible within the file
  - `internal`: Accessible within the module (default)
  - `public`: Accessible from any module that imports yours

## SwiftUI Guidelines

### View Structure

- Keep view components small and focused on a single responsibility
- Extract subviews for complex UI elements (>100 lines is a good indicator to split)
- Use view modifiers in a logical order, with layout modifiers first, then appearance

```swift
struct ClientRowView: View {
    let client: Client

    var body: some View {
        HStack {
            clientInfoView
            Spacer()
            actionButtons
        }
        .padding()
        .background(Color.secondary.opacity(0.1))
        .cornerRadius(8)
    }

    private var clientInfoView: some View {
        VStack(alignment: .leading) {
            Text("\(client.firstName) \(client.lastName)")
                .font(.headline)
            Text(client.formattedBirthDate)
                .font(.subheadline)
                .foregroundColor(.secondary)
        }
    }

    private var actionButtons: some View {
        HStack {
            Button(action: viewDetails) {
                Image(systemName: "doc.text")
            }
            Button(action: editClient) {
                Image(systemName: "pencil")
            }
        }
    }

    private func viewDetails() {
        // Implementation
    }

    private func editClient() {
        // Implementation
    }
}
```

### State Management

- Use appropriate property wrappers for state management:

  - `@State`: For simple view-local state
  - `@Binding`: For state passed from a parent view
  - `@ObservedObject`: For external object that conforms to `ObservableObject`
  - `@EnvironmentObject`: For objects that need to be accessed by many views
  - `@StateObject`: For creating and owning an observable object
  - `@Query`: For SwiftData queries

- Keep business logic in view models, not views

```swift
// View Model
class ClientListViewModel: ObservableObject {
    @Published var clients: [Client] = []
    @Published var isLoading = false
    @Published var error: Error?

    func loadClients() {
        isLoading = true
        // Implementation
    }

    func deleteClient(_ client: Client) {
        // Implementation
    }
}

// View
struct ClientListView: View {
    @StateObject private var viewModel = ClientListViewModel()

    var body: some View {
        List {
            ForEach(viewModel.clients) { client in
                ClientRowView(client: client)
            }
            .onDelete { indexSet in
                deleteClients(at: indexSet)
            }
        }
        .onAppear {
            viewModel.loadClients()
        }
    }

    private func deleteClients(at indexSet: IndexSet) {
        for index in indexSet {
            viewModel.deleteClient(viewModel.clients[index])
        }
    }
}
```

### SwiftUI Performance Best Practices

- Use `@State` and `@Binding` for value types, not reference types
- Break down complex views into smaller components
- Use `LazyVStack` and `LazyHStack` for large collections
- Use `.id()` modifier to help SwiftUI identify when views truly change
- Avoid expensive operations in view initializers or `body` property

## SwiftData Guidelines

### Model Definition

- Use the `@Model` macro for all SwiftData models
- Clearly define relationships with the `@Relationship` macro
- Provide default values for all non-optional properties
- Include proper initializers for all models

```swift
@Model
final class Client {
    var id: UUID
    var firstName: String
    var lastName: String
    var dateOfBirth: Date

    @Attribute(.unique) var idNumber: String

    @Relationship(.cascade) var idImage: IDImage?
    @Relationship(.cascade) var consentForms: [ConsentForm]?

    init(id: UUID = UUID(),
         firstName: String,
         lastName: String,
         dateOfBirth: Date,
         idNumber: String) {
        self.id = id
        self.firstName = firstName
        self.lastName = lastName
        self.dateOfBirth = dateOfBirth
        self.idNumber = idNumber
        self.consentForms = []
    }
}
```

### Data Access

- Use the repository pattern to abstract SwiftData operations
- Keep SwiftData operations off the main thread when possible
- Use `ModelContext` operations for data operations, not direct property manipulation
- Properly handle SwiftData errors

```swift
class ClientRepository {
    private let modelContext: ModelContext

    init(modelContext: ModelContext) {
        self.modelContext = modelContext
    }

    func saveClient(_ client: Client) throws {
        modelContext.insert(client)
        try modelContext.save()
    }

    func deleteClient(_ client: Client) throws {
        modelContext.delete(client)
        try modelContext.save()
    }

    func fetchClients() throws -> [Client] {
        let descriptor = FetchDescriptor<Client>(sortBy: [SortDescriptor(\.lastName)])
        return try modelContext.fetch(descriptor)
    }
}
```

### SwiftData Best Practices

- Use relationships appropriately to model data connections
- Implement proper cascade rules for deletions
- Keep models lightweight - avoid storing large binary data directly in models
- Use separate model contexts for background operations

## Code Documentation

All code should be self-documenting with clear naming, but adding documentation helps others understand the code:

### Documentation Style

Use Swift's documentation comments (`///`) for public APIs:

```swift
/// Generates a consent form PDF for the specified client
/// - Parameters:
///   - client: The client for whom the form is generated
///   - formType: The type of consent form to generate
///   - includeIdImage: Whether to include the ID image in the form
/// - Returns: Data containing the generated PDF, or nil if generation failed
/// - Throws: FormGenerationError if the form cannot be generated
func generateConsentForm(
    for client: Client,
    formType: FormType,
    includeIdImage: Bool = true
) throws -> Data? {
    // Implementation
}
```

### Documentation Rules

1. All public types, properties, and methods must be documented
2. Include parameter descriptions for all parameters
3. Document thrown errors and return values
4. Add explanatory comments for complex code sections
5. Use `// MARK: - Section Name` for organizing code into logical sections

## Testing Guidelines

### Unit Testing Requirements

- Write tests for all business logic
- Use XCTest for unit testing
- Follow the Arrange-Act-Assert pattern
- Test both success and failure cases
- Mock dependencies using protocols

```swift
class IDScannerTests: XCTestCase {
    var scanner: IDScanner!
    var mockVisionService: MockVisionService!

    override func setUp() {
        super.setUp()
        mockVisionService = MockVisionService()
        scanner = IDScanner(visionService: mockVisionService)
    }

    func testScanIDSuccessful() {
        // Arrange
        let expectedResult = IDScanResult(firstName: "John", lastName: "Doe")
        mockVisionService.scanResult = .success(expectedResult)

        // Act
        let expectation = XCTestExpectation(description: "Scan completed")
        var actualResult: IDScanResult?
        var actualError: Error?

        scanner.scanID { result in
            switch result {
            case .success(let scanResult):
                actualResult = scanResult
            case .failure(let error):
                actualError = error
            }
            expectation.fulfill()
        }

        wait(for: [expectation], timeout: 1.0)

        // Assert
        XCTAssertNil(actualError)
        XCTAssertEqual(actualResult?.firstName, expectedResult.firstName)
        XCTAssertEqual(actualResult?.lastName, expectedResult.lastName)
    }
}
```

### UI Testing

- Write UI tests for critical user flows
- Test form submission, navigation, and other key interactions
- Use XCUITest for UI testing

```swift
class ClientFlowUITests: XCTestCase {
    var app: XCUIApplication!

    override func setUp() {
        super.setUp()
        continueAfterFailure = false
        app = XCUIApplication()
        app.launchArguments = ["--uitesting"]
        app.launch()
    }

    func testAddNewClient() {
        // UI test implementation
    }
}
```

## Code Review Guidelines

### What to Look For

- **Functionality**: Does the code work as expected?
- **Code style**: Does it follow our coding guidelines?
- **Architecture**: Does it fit with the overall app architecture?
- **Performance**: Are there any obvious performance issues?
- **Security**: Are there any security concerns?
- **Testability**: Is the code testable and well-tested?

### Code Review Process

1. Focus on finding bugs and improving code quality
2. Be respectful and constructive
3. Consider alternatives before rejecting code
4. Look for educational opportunities
5. Check that all automated tests pass

## Tools and Enforcement

- **SwiftLint**: For enforcing Swift style rules
- **SwiftFormat**: For standardizing code formatting
- **Xcode**: For static analysis
- **Build Scripts**: To ensure no guidelines are violated during commits

### SwiftLint Configuration

IconInk uses a customized SwiftLint configuration:

```yaml
disabled_rules:
  - trailing_whitespace

opt_in_rules:
  - empty_count
  - force_unwrapping
  - private_outlet

line_length:
  warning: 100
  error: 120

file_length:
  warning: 400
  error: 500

type_body_length:
  warning: 250
  error: 350

function_body_length:
  warning: 50
  error: 100

included:
  - IconInk

excluded:
  - Pods
  - IconInkTests
```

## Resources

- [Swift API Design Guidelines](https://swift.org/documentation/api-design-guidelines/)
- [Apple's Swift Programming Language](https://docs.swift.org/swift-book/)
- [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/ios)
- [SwiftUI Documentation](https://developer.apple.com/documentation/swiftui)
- [SwiftData Documentation](https://developer.apple.com/documentation/swiftdata)
