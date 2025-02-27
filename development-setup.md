# Development Setup

This guide outlines the process for setting up the development environment for the IconInk iOS application. Following these instructions will ensure that all developers have a consistent environment for working on the project.

## Prerequisites

Before beginning development, ensure you have the following:

### Hardware Requirements

- Mac computer with Apple Silicon (M1/M2/M3) or Intel processor
- Minimum 16GB RAM recommended
- At least 30GB free disk space
- iOS device for testing (optional, but recommended)

### Software Requirements

- **macOS**: Sonoma (14.0) or later (recommended for best Xcode performance)
- **Xcode**: 15.0 or later (required for SwiftData support)
- **Swift**: 5.9 or later
- **Git**: 2.30.0 or later
- **Cursor IDE**: Optional for enhanced AI-assisted development

## Installation Steps

Follow these steps to set up your development environment:

### 1. Install Xcode

```mermaid
flowchart TD
    A[Visit App Store] --> B[Search for Xcode]
    B --> C[Download and Install Xcode]
    C --> D[Launch Xcode]
    D --> E[Accept License Agreement]
    E --> F[Install Additional Components]
```

1. Download and install Xcode from the Mac App Store or Apple Developer website
2. Launch Xcode and accept the license agreement
3. Install additional required components when prompted
4. Verify installation by running the following command in Terminal:
   ```bash
   xcodebuild -version
   ```

### 2. Install Command Line Tools

1. Open Terminal and run:
   ```bash
   xcode-select --install
   ```
2. Follow the prompts to complete the installation
3. Verify installation:
   ```bash
   xcode-select -p
   ```

### 3. Install Git

If you don't already have Git installed:

1. Open Terminal and run:
   ```bash
   git --version
   ```
2. If not installed, macOS will prompt you to install the developer tools
3. Configure Git with your credentials:
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "your.email@example.com"
   ```

### 4. Install Cursor IDE (Optional)

For enhanced development with AI assistance:

1. Visit [cursor.sh](https://cursor.sh) and download the appropriate version
2. Install Cursor following the instructions
3. Set up Cursor to work with Xcode projects

## Project Setup

### 1. Clone the Repository

```mermaid
flowchart TD
    A[Open Terminal] --> B[Navigate to Work Directory]
    B --> C[Clone Repository]
    C --> D[Navigate to Project Directory]
    D --> E[Open Project in Xcode]
```

1. Open Terminal
2. Navigate to your preferred working directory
3. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/iconink.git
   ```
4. Navigate to the project directory:
   ```bash
   cd iconink
   ```

### 2. Open the Project

```bash
open iconink.xcodeproj
```

### 3. Configure Development Team

1. In Xcode, select the IconInk project in the Project Navigator
2. Select the IconInk target
3. Go to the "Signing & Capabilities" tab
4. Select your team from the dropdown menu
5. Ensure a valid provisioning profile is selected

## Running the Project

### 1. Select Simulator or Device

In Xcode, select your preferred destination (simulator or connected device) from the device dropdown in the toolbar.

### 2. Build and Run

Click the Run button (▶️) or press Cmd+R to build and run the application.

### 3. Verify Installation

The app should launch successfully on your selected destination. Verify that you can navigate through the app without errors.

## Development Workflow

```mermaid
flowchart TD
    A[Create Feature Branch] --> B[Implement Feature]
    B --> C[Write Tests]
    C --> D[Run Tests Locally]
    D -->|Tests Pass| E[Commit Changes]
    D -->|Tests Fail| B
    E --> F[Push to GitHub]
    F --> G[Create Pull Request]
    G --> H[Code Review]
    H -->|Approved| I[Merge to Main]
    H -->|Changes Requested| B
```

### 1. Branching Strategy

1. Create a new branch for each feature or bug fix:

   ```bash
   git checkout -b feature/feature-name
   ```

   or

   ```bash
   git checkout -b bugfix/bug-description
   ```

2. Keep branches focused on a single feature or fix

### 2. Commit Guidelines

Follow these guidelines for commit messages:

- Use the imperative mood ("Add feature" not "Added feature")
- Keep the first line under 50 characters
- Provide detailed description in the commit body if needed
- Reference issue numbers when applicable

Example:

```
Add ID scanning functionality

- Implement camera access
- Add OCR processing
- Create ID information extraction

Resolves #42
```

### 3. Pull Requests

1. Push your branch to GitHub:

   ```bash
   git push -u origin feature/feature-name
   ```

2. Create a pull request through the GitHub interface

3. Ensure the pull request template is properly filled out

4. Request reviews from appropriate team members

## SwiftUI and SwiftData Development

IconInk uses SwiftUI for the user interface and SwiftData for persistence. Here are some guidelines for working with these frameworks:

### SwiftUI Best Practices

- Use the Preview feature extensively to test UI components
- Keep view files reasonably small, extract subviews when needed
- Use @State, @Binding, @ObservedObject, @EnvironmentObject appropriately
- Follow the MVVM pattern with SwiftUI views connected to view models

Example:

```swift
struct ClientListView: View {
    @StateObject private var viewModel = ClientListViewModel()

    var body: some View {
        NavigationView {
            List(viewModel.clients) { client in
                NavigationLink(destination: ClientDetailView(client: client)) {
                    ClientRowView(client: client)
                }
            }
            .navigationTitle("Clients")
            .toolbar {
                Button("Add") {
                    viewModel.showAddClient = true
                }
            }
            .sheet(isPresented: $viewModel.showAddClient) {
                AddClientView()
            }
            .onAppear {
                viewModel.loadClients()
            }
        }
    }
}
```

### SwiftData Guidelines

- Define models using the @Model macro
- Use the ModelContainer and ModelContext for data operations
- Define relationships with the @Relationship macro
- Use Predicates for filtering data

Example:

```swift
@Model
final class Client {
    var id: UUID
    var firstName: String
    var lastName: String
    var dateOfBirth: Date

    @Relationship(.cascade) var consentForms: [ConsentForm]?

    init(id: UUID = UUID(), firstName: String, lastName: String, dateOfBirth: Date) {
        self.id = id
        self.firstName = firstName
        self.lastName = lastName
        self.dateOfBirth = dateOfBirth
    }
}

// Example usage
struct ClientsViewModel: ObservableObject {
    @Published var clients: [Client] = []
    private let modelContext: ModelContext

    init(modelContext: ModelContext) {
        self.modelContext = modelContext
        fetchClients()
    }

    func fetchClients() {
        let descriptor = FetchDescriptor<Client>(sortBy: [SortDescriptor(\.lastName)])

        do {
            clients = try modelContext.fetch(descriptor)
        } catch {
            print("Failed to fetch clients: \(error)")
        }
    }
}
```

## Testing

### 1. Running Tests

Run all tests:

```bash
xcodebuild test -scheme IconInk -destination "platform=iOS Simulator,name=iPhone 15"
```

Run specific test class:

```bash
xcodebuild test -scheme IconInk -destination "platform=iOS Simulator,name=iPhone 15" -only-testing:IconInkTests/ScannerTests
```

### 2. Testing Guidelines

- Write unit tests for all business logic
- Write UI tests for critical user flows
- Use ViewInspector for testing SwiftUI views
- Test repositories with mock data

## Troubleshooting

### Common Issues and Solutions

1. **Xcode Build Errors**

   - Clean the project (Shift+Cmd+K)
   - Clean the build folder (Shift+Option+Cmd+K)
   - Delete derived data:
     ```bash
     rm -rf ~/Library/Developer/Xcode/DerivedData
     ```

2. **SwiftData Issues**

   - Check model schema versions
   - Ensure proper initialization of ModelContainer
   - Verify @Model macro is used correctly on all model classes

3. **SwiftUI Preview Issues**

   - Reset the preview (Option+Cmd+P)
   - Add a PreviewProvider with sample data
   - Check for missing environment objects or model container

4. **Git Conflicts**

   - Resolve conflicts carefully
   - Consider using a visual merge tool:
     ```bash
     git mergetool
     ```

5. **Simulator Issues**

   - Reset the simulator:
     ```bash
     xcrun simctl erase all
     ```

## Additional Resources

- [Swift Programming Language Guide](https://docs.swift.org/swift-book/)
- [SwiftUI Documentation](https://developer.apple.com/documentation/swiftui)
- [SwiftData Documentation](https://developer.apple.com/documentation/swiftdata)
- [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/ios/overview/themes/)
- [Vision Framework Documentation](https://developer.apple.com/documentation/vision)
- [PDFKit Documentation](https://developer.apple.com/documentation/pdfkit)

## Contact and Support

For development-related questions:

- GitHub Repository: [https://github.com/yourusername/iconink](https://github.com/yourusername/iconink)
- GitHub Discussions: For technical questions and discussions
