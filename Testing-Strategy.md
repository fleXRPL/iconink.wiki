# Testing Strategy

## Overview

This document outlines the testing strategy for the IconInk iOS application. A comprehensive testing approach is essential to ensure the application is reliable, functions as expected, and provides a quality user experience. Our testing strategy focuses on providing sufficient test coverage for the MVP while laying the groundwork for more extensive testing as the application matures.

## Testing Objectives

1. **Validate core functionality**: Ensure all critical features work as expected
2. **Verify data handling**: Confirm proper storage, retrieval, and security of client data
3. **Ensure UI/UX quality**: Validate that the user interface works correctly across supported devices
4. **Maintain stability**: Prevent regressions when adding new features or fixing bugs
5. **Confirm compliance**: Verify that the app meets all legal and privacy requirements

## Test Categories

IconInk employs several types of testing to ensure comprehensive coverage:

```mermaid
flowchart TD
    A[Testing Strategy] --> B[Unit Tests]
    A --> C[Integration Tests]
    A --> D[UI Tests]
    A --> E[Manual Tests]
    A --> F[Performance Tests]
    A --> G[Accessibility Tests]

    B --> B1[Model Tests]
    B --> B2[Repository Tests]
    B --> B3[ViewModel Tests]
    B --> B4[Utility Tests]

    C --> C1[Module Integration]
    C --> C2[Data Flow Tests]

    D --> D1[UI Automation]
    D --> D2[User Flows]

    E --> E1[Exploratory Testing]
    E --> E2[Usability Testing]

    F --> F1[Memory Usage]
    F --> F2[Startup Time]
    F --> F3[Rendering Performance]

    G --> G1[VoiceOver Tests]
    G --> G2[Dynamic Type Tests]
```

### Unit Testing

Unit tests focus on validating individual components in isolation, ensuring they function correctly and handle edge cases appropriately.

#### Coverage Targets

- **Models**: 90-100% coverage
- **Repositories**: 80-100% coverage
- **ViewModels**: 70-90% coverage
- **Utilities**: 80-100% coverage
- **Services**: 80-90% coverage

#### Example Unit Test

```swift
import XCTest
@testable import IconInk

final class ClientModelTests: XCTestCase {

    func testClientInitialization() {
        // Arrange
        let id = UUID()
        let firstName = "John"
        let lastName = "Doe"
        let dateOfBirth = Calendar.current.date(from: DateComponents(year: 1990, month: 1, day: 1))!
        let idNumber = "ABC123456"
        let idState = "CA"
        let idExpirationDate = Calendar.current.date(from: DateComponents(year: 2025, month: 1, day: 1))!

        // Act
        let client = Client(
            id: id,
            firstName: firstName,
            lastName: lastName,
            dateOfBirth: dateOfBirth,
            idNumber: idNumber,
            idState: idState,
            idExpirationDate: idExpirationDate
        )

        // Assert
        XCTAssertEqual(client.id, id)
        XCTAssertEqual(client.firstName, firstName)
        XCTAssertEqual(client.lastName, lastName)
        XCTAssertEqual(client.dateOfBirth, dateOfBirth)
        XCTAssertEqual(client.idNumber, idNumber)
        XCTAssertEqual(client.idState, idState)
        XCTAssertEqual(client.idExpirationDate, idExpirationDate)
        XCTAssertNotNil(client.consentForms)
        XCTAssertTrue(client.consentForms!.isEmpty)
    }

    func testIsAtLeastEighteen() {
        // Arrange
        let underageClient = Client(
            firstName: "Young",
            lastName: "Person",
            dateOfBirth: Date().addingTimeInterval(-365 * 86400 * 17), // 17 years ago
            idNumber: "ABC123",
            idState: "CA",
            idExpirationDate: Date().addingTimeInterval(365 * 86400) // 1 year in future
        )

        let adultClient = Client(
            firstName: "Adult",
            lastName: "Person",
            dateOfBirth: Date().addingTimeInterval(-365 * 86400 * 21), // 21 years ago
            idNumber: "DEF456",
            idState: "NY",
            idExpirationDate: Date().addingTimeInterval(365 * 86400) // 1 year in future
        )

        // Act & Assert
        XCTAssertFalse(underageClient.isAtLeastEighteen)
        XCTAssertTrue(adultClient.isAtLeastEighteen)
    }

    // More tests...
}
```

### Integration Testing

Integration tests validate that different components work together correctly, focusing on data flow and module interaction.

#### Key Integration Test Areas

- **Repository and SwiftData**: Validate data persistence and retrieval
- **Vision and ID Scanning**: Ensure text recognition integrates with client creation
- **Form Generation and PDF Creation**: Verify consent form generation end-to-end

#### Example Integration Test

```swift
import XCTest
@testable import IconInk

final class IDScannerIntegrationTests: XCTestCase {

    var sut: IDScannerService!
    var mockVisionService: MockVisionService!
    var clientRepository: ClientRepository!
    var modelContext: ModelContext!

    override func setUp() {
        super.setUp()

        // Create in-memory SwiftData store for testing
        let configuration = ModelConfiguration(isStoredInMemoryOnly: true)
        let container = try! ModelContainer(for: Client.self, IDImage.self, configurations: [configuration])
        modelContext = ModelContext(container)

        // Initialize dependencies
        mockVisionService = MockVisionService()
        clientRepository = ClientRepository(modelContext: modelContext)
        sut = IDScannerService(visionService: mockVisionService, clientRepository: clientRepository)
    }

    func testScanAndSaveClientFlow() async throws {
        // Arrange
        let testImage = UIImage(named: "test_id_image", in: Bundle(for: type(of: self)), with: nil)!
        let extractedInfo = IDInformation(
            firstName: "John",
            lastName: "Doe",
            dateOfBirth: Calendar.current.date(from: DateComponents(year: 1990, month: 1, day: 1))!,
            idNumber: "ABC123456",
            idState: "CA",
            idExpirationDate: Calendar.current.date(from: DateComponents(year: 2025, month: 1, day: 1))!,
            address: "123 Main St",
            city: "Anytown",
            state: "CA",
            zipCode: "12345"
        )

        mockVisionService.extractionResult = .success(extractedInfo)

        // Act
        let result = try await sut.processIDImage(testImage)

        // Assert
        XCTAssertEqual(result.extractedInformation?.firstName, "John")
        XCTAssertEqual(result.extractedInformation?.lastName, "Doe")

        // Verify client was saved to repository
        let savedClient = try clientRepository.getClientById(result.clientId!)
        XCTAssertNotNil(savedClient)
        XCTAssertEqual(savedClient?.firstName, "John")
        XCTAssertEqual(savedClient?.lastName, "Doe")
        XCTAssertNotNil(savedClient?.idImage)
    }
}
```

### UI Testing

UI tests verify that the user interface works as expected, validating user flows and interaction with UI elements.

#### Critical User Flows for Testing

1. **Client Management Flow**:

   - Add a new client
   - View client details
   - Edit client information
   - Delete a client

2. **ID Scanning Flow**:

   - Scan ID document
   - Review extracted information
   - Save client with ID

3. **Consent Form Flow**:
   - Generate consent form
   - Capture signature
   - Save completed form
   - View saved form

#### Example UI Test

```swift
import XCTest

final class ClientManagementUITests: XCTestCase {

    var app: XCUIApplication!

    override func setUp() {
        super.setUp()
        continueAfterFailure = false

        app = XCUIApplication()
        app.launchArguments = ["--uitesting"]
        app.launch()

        // Ensure we're authenticated and at the home screen
        if app.buttons["Authenticate with Face ID"].exists {
            app.buttons["Authenticate with Face ID"].tap()
        }
    }

    func testAddNewClient() {
        // Navigate to clients screen
        app.tabBars.buttons["Clients"].tap()

        // Tap add client button
        app.navigationBars["Clients"].buttons["Add"].tap()

        // Select manual entry option
        app.buttons["Enter Manually"].tap()

        // Fill in client information
        let firstNameField = app.textFields["First Name"]
        firstNameField.tap()
        firstNameField.typeText("John")

        let lastNameField = app.textFields["Last Name"]
        lastNameField.tap()
        lastNameField.typeText("Smith")

        // Continue filling other fields...

        // Save the client
        app.buttons["Save Client"].tap()

        // Verify client appears in the list
        XCTAssertTrue(app.staticTexts["John Smith"].exists)
    }

    func testDeleteClient() {
        // Navigate to clients screen
        app.tabBars.buttons["Clients"].tap()

        // Assume John Smith exists from previous test
        // Swipe to delete
        app.staticTexts["John Smith"].swipeLeft()
        app.buttons["Delete"].tap()

        // Confirm deletion
        app.alerts["Confirm Deletion"].buttons["Delete"].tap()

        // Verify client is removed
        XCTAssertFalse(app.staticTexts["John Smith"].exists)
    }
}
```

### Manual Testing

While automated tests provide good coverage, manual testing is essential for validating complex interactions and overall user experience.

#### Manual Test Cases

1. **Camera Functionality**:

   - Test camera focusing on ID documents
   - Verify handling of different lighting conditions
   - Check glare detection and guidance

2. **Signature Capture**:

   - Test signature capture with finger
   - Test with Apple Pencil (if available)
   - Verify signature appearance on forms

3. **Edge Cases**:
   - Test with damaged or low-quality ID cards
   - Verify handling of unusual names or characters
   - Test accessibility features manually

#### Manual Test Checklist Template

```markdown
## Manual Test: ID Scanning Process

Tester: **\*\*\*\***\_**\*\*\*\***
Date: **\*\*\*\***\_\_\_**\*\*\*\***
Device: **\*\*\*\***\_**\*\*\*\***
iOS Version: \***\*\_\_\_\_\*\***
App Version: \***\*\_\_\_\_\*\***

### Test Steps:

1. [ ] Launch app and navigate to "Add Client"
2. [ ] Select "Scan ID" option
3. [ ] Position camera over test ID in good lighting
   - Notes: **\*\***\*\***\*\***\_\_\_\_**\*\***\*\***\*\***
4. [ ] Verify camera auto-captures when ID is properly framed
   - Notes: **\*\***\*\***\*\***\_\_\_\_**\*\***\*\***\*\***
5. [ ] Verify extracted information accuracy:
   - [ ] Name: \***\*\*\*\*\*\*\***\_\_\_\***\*\*\*\*\*\*\***
   - [ ] DOB: \***\*\*\*\*\*\*\***\_\_\_\***\*\*\*\*\*\*\***
   - [ ] ID Number: \***\*\*\*\*\***\_\_\***\*\*\*\*\***
   - [ ] State: \***\*\*\*\*\*\*\***\_\_\***\*\*\*\*\*\*\***
   - [ ] Expiration: \***\*\*\*\*\***\_\***\*\*\*\*\***
6. [ ] Edit any incorrect information
7. [ ] Save client
8. [ ] Verify client appears in client list

### Issues Found:

---

---

### Overall Quality (1-5): \_\_\_\_
```

### Performance Testing

Performance testing ensures the application runs smoothly and efficiently on supported devices.

#### Key Performance Metrics

- **App launch time**: Target < 2 seconds on supported devices
- **Memory usage**: Peak usage < 200MB
- **ID scanning response time**: < 3 seconds from capture to display
- **Form generation time**: < 2 seconds to generate a consent form
- **Signature capture responsiveness**: No perceptible lag

#### Performance Test Implementation

```swift
import XCTest
@testable import IconInk

final class PerformanceTests: XCTestCase {

    func testPDFGenerationPerformance() {
        // Create test client
        let client = Client(
            firstName: "Performance",
            lastName: "Test",
            dateOfBirth: Date().addingTimeInterval(-365 * 86400 * 25),
            idNumber: "TEST12345",
            idState: "CA",
            idExpirationDate: Date().addingTimeInterval(365 * 86400 * 2)
        )

        // Create test ID image
        let idImage = UIImage(named: "test_id", in: Bundle(for: type(of: self)), with: nil)!

        // Create test signature
        let signature = UIImage(named: "test_signature", in: Bundle(for: type(of: self)), with: nil)!

        // Create form generator
        let formGenerator = PDFGenerator()

        // Measure performance
        measure {
            // Generate form
            let formData = formGenerator.generateConsentFormPDF(
                template: .tattooConsent,
                client: client,
                serviceDescription: "Test tattoo on upper arm",
                idImage: idImage,
                signature: signature
            )

            // Verify data was generated
            XCTAssertNotNil(formData)
        }
    }

    func testClientListLoadingPerformance() async {
        // Setup in-memory database with 100 test clients
        let container = setupTestContainer(clientCount: 100)
        let context = ModelContext(container)
        let repository = ClientRepository(modelContext: context)

        // Measure performance
        measure {
            // Fetch clients
            let expectation = XCTestExpectation(description: "Fetch clients")
            Task {
                do {
                    let clients = try await repository.getAllClients()
                    XCTAssertEqual(clients.count, 100)
                    expectation.fulfill()
                } catch {
                    XCTFail("Failed to fetch clients: \(error)")
                }
            }
            wait(for: [expectation], timeout: 5.0)
        }
    }

    // Helper method to setup test container
    private func setupTestContainer(clientCount: Int) -> ModelContainer {
        // Implementation...
    }
}
```

### Accessibility Testing

Accessibility testing ensures the app is usable by people with various disabilities.

#### Accessibility Test Areas

- **VoiceOver compatibility**: All UI elements properly labeled
- **Dynamic Type support**: Text scales appropriately with system settings
- **Color contrast**: Meets WCAG AA standards
- **Keyboard/switch control**: App can be navigated without touch

#### Example Accessibility Test

```swift
import XCTest
@testable import IconInk

final class AccessibilityTests: XCTestCase {

    var app: XCUIApplication!

    override func setUp() {
        super.setUp()
        app = XCUIApplication()
        app.launchArguments = ["--uitesting"]
        app.launch()
    }

    func testVoiceOverAccessibility() {
        // Enable VoiceOver for UI testing
        XCUIDevice.shared.press(.home)

        let settingsApp = XCUIApplication(bundleIdentifier: "com.apple.Preferences")
        settingsApp.launch()

        settingsApp.tables.cells["Accessibility"].tap()
        settingsApp.tables.cells["VoiceOver"].tap()

        let voiceOverSwitch = settingsApp.switches["VoiceOver"]
        if voiceOverSwitch.value as? String == "0" {
            voiceOverSwitch.tap()
        }

        // Launch our app again
        app.activate()

        // Navigate through main screens with VoiceOver
        // and verify elements are properly labeled
        // This is a simplified example - real implementation would involve
        // checking specific elements

        // Disable VoiceOver when done
        XCUIDevice.shared.press(.home)
        settingsApp.activate()
        settingsApp.tables.cells["Accessibility"].tap()
        settingsApp.tables.cells["VoiceOver"].tap()
        voiceOverSwitch.tap()
    }

    func testDynamicTypeSupport() {
        // Verify UI adjusts properly to different text sizes
        // Implementation would involve changing text size settings
        // and verifying UI layout adapts appropriately
    }
}
```

## Test Organization

Tests are organized in a way that mirrors the application's structure:

```
IconInkTests/
  ├── Models/
  │   └── ClientTests.swift
  │   └── IDImageTests.swift
  │   └── ConsentFormTests.swift
  ├── Repositories/
  │   └── ClientRepositoryTests.swift
  │   └── FormRepositoryTests.swift
  ├── ViewModels/
  │   └── ClientListViewModelTests.swift
  │   └── IDScannerViewModelTests.swift
  │   └── FormGenerationViewModelTests.swift
  ├── Services/
  │   └── IDScannerServiceTests.swift
  │   └── PDFGeneratorTests.swift
  │   └── SecureStorageTests.swift
  └── Utilities/
      └── DateUtilsTests.swift
      └── ValidationTests.swift

IconInkUITests/
  ├── ClientFlowTests.swift
  ├── IDScannerFlowTests.swift
  ├── ConsentFormFlowTests.swift
  └── AccessibilityTests.swift

IconInkPerformanceTests/
  ├── StartupPerformanceTests.swift
  ├── ScanningPerformanceTests.swift
  └── FormGenerationPerformanceTests.swift
```

## Testing Environment

### Testing Tools

- **XCTest**: Primary testing framework
- **XCUITest**: UI testing framework
- **Instruments**: Performance profiling
- **Mock Service**: Custom mocking framework for external dependencies

### Testing Configurations

IconInk uses several testing configurations for different environments:

1. **Unit Test Environment**:

   - In-memory SwiftData store
   - Mock services
   - Test fixtures for predictable data

2. **UI Test Environment**:

   - Test-specific app launch arguments
   - Pre-populated test data
   - Mock camera input for ID scanning

3. **Performance Test Environment**:
   - Standardized hardware profiles
   - Controlled test conditions
   - Baseline metrics for comparison

## Test Fixtures and Mocks

### Test Fixtures

IconInk maintains a set of test fixtures to ensure consistent test data:

- **Test ID images**: Sample ID cards with known data
- **Test signatures**: Pre-drawn signatures for form testing
- **Sample clients**: Predefined client records with varied data

### Mock Implementation

Custom mocks are used to isolate components during testing:

```swift
// Example mock for Vision service
class MockVisionService: VisionServiceProtocol {
    var extractionResult: Result<IDInformation, Error> = .failure(NSError(domain: "test", code: 0))

    func extractTextFromImage(_ image: UIImage) async -> Result<IDInformation, Error> {
        return extractionResult
    }
}

// Example mock for repository
class MockClientRepository: ClientRepositoryProtocol {
    var clients: [Client] = []
    var saveClientResult: Result<Client, Error> = .success(Client.sampleClient)

    func saveClient(_ client: Client) async -> Result<Client, Error> {
        if case .success = saveClientResult {
            clients.append(client)
        }
        return saveClientResult
    }

    func getClientById(_ id: UUID) async -> Client? {
        return clients.first { $0.id == id }
    }

    func getAllClients() async -> [Client] {
        return clients
    }
}
```

## Test-Driven Development (TDD)

IconInk employs TDD for critical components:

1. **Write failing test**: Create test for required behavior
2. **Implement feature**: Write minimal code to pass test
3. **Refactor**: Clean up code while ensuring tests pass

TDD is particularly emphasized for:

- Data model validation
- Repository operations
- Business logic in services

## Continuous Integration

Tests are run automatically as part of the CI/CD pipeline:

1. **Pull Request Validation**:

   - All unit tests must pass
   - UI tests for affected features must pass
   - Code coverage must meet thresholds

2. **Nightly Build**:
   - Full test suite including UI tests
   - Performance tests with metric tracking
   - Accessibility validation

### GitHub Actions Integration

```yaml
# Example GitHub Actions workflow for testing
name: Test Suite

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  test:
    runs-on: macos-latest
    timeout-minutes: 30

    steps:
      - uses: actions/checkout@v3

      - name: Select Xcode version
        run: sudo xcode-select -s /Applications/Xcode_15.0.app

      - name: Install dependencies
        run: |
          brew install xcbeautify

      - name: Run unit tests
        run: |
          set -o pipefail && xcodebuild test \
            -scheme IconInk \
            -destination 'platform=iOS Simulator,name=iPhone 15,OS=17.0' \
            -only-testing:IconInkTests \
            | xcbeautify

      - name: Run UI tests
        if: github.event_name == 'pull_request'
        run: |
          set -o pipefail && xcodebuild test \
            -scheme IconInk \
            -destination 'platform=iOS Simulator,name=iPhone 15,OS=17.0' \
            -only-testing:IconInkUITests \
            | xcbeautify
```

## Test Coverage

IconInk monitors test coverage to ensure sufficient testing:

### Coverage Targets

- **Overall code coverage**: 70%+
- **Model layer**: 90%+
- **Repository layer**: 85%+
- **ViewModel layer**: 75%+
- **Service layer**: 80%+
- **UI layer**: 50%+ (through UI tests)

### Coverage Reporting

Test coverage is reported through:

- SonarQube Cloud integration
- Xcode coverage reports
- CI/CD pipeline reports

## Bug Tracking and Regression Tests

When bugs are discovered:

1. **Create failing test**: Reproduce the bug in a test
2. **Fix the bug**: Implement the solution
3. **Verify fix**: Ensure test now passes
4. **Add to regression suite**: Include in automated test suite

## Testing Schedule

Testing is integrated throughout the development process:

- **Daily**: Unit tests run on each build
- **Each PR**: Relevant unit and UI tests
- **Weekly**: Full regression test suite
- **Pre-Release**: Complete test suite including manual testing

## Resources

- [XCTest Documentation](https://developer.apple.com/documentation/xctest)
- [Testing with Xcode Guide](https://developer.apple.com/library/archive/documentation/DeveloperTools/Conceptual/testing_with_xcode/chapters/01-introduction.html)
- [UI Testing in Xcode](https://developer.apple.com/library/archive/documentation/DeveloperTools/Conceptual/testing_with_xcode/chapters/09-ui_testing.html)
- [SwiftData Testing](https://developer.apple.com/documentation/swiftdata/creating-a-swiftdata-model-for-a-platform)
