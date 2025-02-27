# How to Contribute

We welcome contributions to the IconInk iOS application! This guide will help you understand how you can contribute to the project, whether you're interested in reporting bugs, suggesting features, improving documentation, or submitting code changes.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Environment Setup](#development-environment-setup)
- [Finding Issues to Work On](#finding-issues-to-work-on)
- [Contribution Process](#contribution-process)
- [Coding Guidelines](#coding-guidelines)
- [Pull Request Process](#pull-request-process)
- [Documentation](#documentation)
- [Testing](#testing)
- [Community](#community)

## Code of Conduct

By participating in this project, you agree to abide by our [Code of Conduct](./Code-of-Conduct). Please read it before contributing.

## Getting Started

### Project Overview

IconInk is a local-only iOS application designed for tattoo and piercing professionals to manage client records, scan IDs, and generate consent forms. The app is built using:

- Swift 5.9+
- SwiftUI for the user interface
- SwiftData for local data persistence
- Vision framework for ID scanning
- PDFKit for document generation

### Repository Structure

The project is organized as follows:

```
IconInk/
├── App/                # App entry point and configuration
├── Models/             # SwiftData models
├── Views/              # SwiftUI views
│   ├── Client/         # Client management views
│   ├── ID/             # ID scanning views
│   ├── Consent/        # Consent form views
│   ├── Signature/      # Signature capture views
│   └── Settings/       # App settings views
├── ViewModels/         # View models (MVVM architecture)
├── Utilities/          # Helper classes and extensions
├── Resources/          # Assets, localizations, etc.
└── Tests/              # XCTest test suites
```

## Development Environment Setup

To contribute code to IconInk, you'll need:

1. **Hardware**: Mac computer with macOS Sonoma (14.0) or later
2. **Software**:
   - Xcode 15.0 or later
   - Git
   - Cursor IDE (recommended)

See our [Development Setup](./Development-Setup) guide for detailed instructions.

## Finding Issues to Work On

We use GitHub Issues to track bugs, feature requests, and improvements. Look for:

- Issues labeled `good-first-issue` for beginners
- Issues labeled `help-wanted` for tasks we'd particularly like assistance with
- Issues labeled `bug` for fixing issues in the codebase
- Issues labeled `enhancement` for new features or improvements

If you'd like to work on something that doesn't have an issue yet, please create one first to discuss with the maintainers.

## Contribution Process

The general workflow for contributing to IconInk is:

1. **Fork** the repository
2. **Clone** your fork locally
3. **Create a branch** for your changes
4. Make your changes
5. Test your changes
6. Submit a **pull request**

### Step 1: Fork the Repository

Start by forking the [IconInk repository](https://github.com/iconink/iconink) on GitHub.

### Step 2: Clone Your Fork

```bash
git clone https://github.com/YOUR-USERNAME/iconink.git
cd iconink
```

### Step 3: Set Up Upstream Remote

```bash
git remote add upstream https://github.com/iconink/iconink.git
```

### Step 4: Create a Branch

Create a branch with a descriptive name:

```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/issue-you-are-fixing
```

### Step 5: Make Your Changes

Now you can make changes to the codebase. Be sure to:

- Follow the [Coding Guidelines](#coding-guidelines)
- Add tests for new functionality
- Update documentation as needed

### Step 6: Commit Your Changes

Commit your changes with a clear message:

```bash
git add .
git commit -m "Brief description of your changes"
```

### Step 7: Keep Your Branch Updated

Regularly sync your branch with upstream:

```bash
git fetch upstream
git rebase upstream/main
```

### Step 8: Push Your Changes

Push your changes to your fork:

```bash
git push origin feature/your-feature-name
```

## Coding Guidelines

Please follow these guidelines when contributing code:

### Swift Style Guide

- Follow the [Swift API Design Guidelines](https://swift.org/documentation/api-design-guidelines/)
- Use SwiftLint rules defined in the project's `.swiftlint.yml` file
- Ensure code passes all lint checks before submitting

### Architecture

- Follow the MVVM (Model-View-ViewModel) pattern
- Keep views as stateless as possible
- Use Swift's property wrappers appropriately
- Separate business logic from UI code

### SwiftData

- Define clear model schemas with appropriate relationships
- Include documentation comments for model properties
- Follow the established pattern for model operations

### Privacy & Security

- Never add code that transmits user data outside the device
- All data storage must be local-only
- Implement proper authorization checks for sensitive operations
- Follow Apple's security best practices

For more details, see our full [Coding Guidelines](./Coding-Guidelines) document.

## Pull Request Process

1. **Create a Pull Request** from your branch to the main IconInk repository
2. **Fill out the PR template** completely
3. **Link any related issues** in the PR description
4. **Wait for CI checks** to complete
5. **Request a review** from a maintainer
6. **Address any feedback** from reviewers
7. Once approved, a maintainer will merge your PR

### PR Title Format

Follow this format for PR titles:

```
[TYPE]: Brief description of changes
```

Where TYPE is one of:

- `FEATURE`: New functionality
- `FIX`: Bug fixes
- `DOCS`: Documentation changes
- `REFACTOR`: Code refactoring without functionality changes
- `TEST`: Adding or improving tests
- `CHORE`: Maintenance tasks

Example: `[FEATURE]: Add custom consent form templates`

## Documentation

Good documentation is critical. Please:

- Update the README.md file if necessary
- Add inline documentation for public APIs
- Update the wiki when adding new features
- Include screenshots for UI changes

## Testing

All contributions should include appropriate tests:

- Unit tests for logic and models
- UI tests for user interface flow
- Integration tests for feature combinations

Run the full test suite before submitting your PR:

```bash
xcodebuild -scheme IconInk -destination 'platform=iOS Simulator,name=iPhone 15' test
```

## Community

- **Discussions**: Use GitHub Discussions for general questions and ideas
- **Issues**: Use GitHub Issues for bugs and concrete feature proposals
- **Pull Requests**: For code or documentation contributions

## Recognition

Contributors will be recognized in our:

- CONTRIBUTORS.md file
- Release notes for the version including their contributions
- GitHub repository insights

Thank you for contributing to IconInk!

---

**Last Updated**: June 15, 2023
