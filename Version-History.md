# Version History

This document provides a comprehensive history of all IconInk releases from development to production, including both major and minor versions.

## Production Releases

### 1.0.0 (June 15, 2023)

**Type**: Major Release  
**Status**: Current Production Version

**Major Features**:

- Initial public release
- Complete client management system
- ID scanning with OCR
- Digital signature capture
- Consent form generation
- Local-only secure data storage
- Face ID / Touch ID authentication

**Impact**: First public release of IconInk on the App Store, introducing a fully functional local-only solution for tattoo and piercing shops to manage client documentation digitally.

**Architecture**: Built with Swift 5.9, SwiftUI, and SwiftData on iOS 17.0+

## Beta Releases

### 0.9.5 (May 25, 2023)

**Type**: Beta Release  
**Status**: Superseded by 1.0.0

**Changes**:

- UI polish and refinements
- Performance optimizations for ID scanning
- Improved form generation speed
- Enhanced security features testing
- Additional form templates
- Bug fixes from beta tester feedback

**Impact**: Final beta release with polish and refinements based on testing feedback. Limited to approved beta testers via TestFlight.

### 0.9.0 (April 15, 2023)

**Type**: Beta Release  
**Status**: Superseded by 0.9.5

**Changes**:

- Core functionality implementation complete
- First beta with complete feature set
- Basic ID scanning implementation
- Form generation capabilities
- Initial security implementation
- Expanded beta tester group

**Impact**: First complete feature set beta, distributed to a wider group of testers for comprehensive feedback.

### 0.8.0 (March 10, 2023)

**Type**: Beta Release  
**Status**: Superseded by 0.9.0

**Changes**:

- Client management system implementation
- Initial camera integration for ID scanning
- Preliminary consent form templates
- Basic signature capture functionality
- Data schema finalization
- Limited beta tester distribution

**Impact**: First feature-rich beta with core functionality, distributed to a select group of tattoo professionals for initial feedback.

## Alpha Releases

### 0.7.0 (February 15, 2023)

**Type**: Alpha Release  
**Status**: Internal Testing

**Changes**:

- First implementation with SwiftData
- UI framework established
- Navigation structure finalized
- Prototype of client management
- Initial ID capture testing
- Core architecture implementation

**Impact**: First version with major components working together, tested internally.

### 0.5.0 (January 20, 2023)

**Type**: Alpha Release  
**Status**: Internal Testing

**Changes**:

- Initial UI mockups implemented
- Data model prototyping
- Vision framework integration experiments
- Core navigation structure

**Impact**: First interactive prototype with partial functionality.

### 0.3.0 (December 10, 2022)

**Type**: Prototype  
**Status**: Internal Development

**Changes**:

- Initial architecture design
- UI/UX wireframes
- Data model design
- Technology stack evaluation

**Impact**: First working prototype with limited functionality.

### 0.1.0 (November 15, 2022)

**Type**: Concept  
**Status**: Planning

**Changes**:

- Initial concept development
- Requirements gathering
- Market research
- Technology evaluation

**Impact**: Project initiation and conceptual design.

## Versioning Policy

IconInk follows semantic versioning (SemVer) principles:

- **Major version (X.0.0)**: Introduces significant new features or breaking changes
- **Minor version (X.Y.0)**: Adds new features in a backward-compatible manner
- **Patch version (X.Y.Z)**: Contains backward-compatible bug fixes

### Release Channels

- **Production**: Stable releases available on the App Store
- **Beta**: Pre-release versions available through TestFlight for approved testers
- **Alpha**: Internal development builds not distributed outside the development team

## Build Identifiers

Each release also includes a build number in the format: `MAJOR.MINOR.PATCH (BUILD)`, where BUILD is an incremental number that increases with each build, regardless of version changes.

For example:

- 1.0.0 (100) - Production release
- 0.9.5 (95) - Final beta release
- 0.9.0 (90) - Major beta release

## Version Support Policy

- IconInk actively supports the current major version
- Each major version is supported for a minimum of 12 months after release
- Critical security updates may be released for older versions if needed

## Version Compatibility

| IconInk Version | Minimum iOS Version | Recommended iOS Version |
| --------------- | ------------------- | ----------------------- |
| 1.0.0           | iOS 17.0            | iOS 17.0 or later       |
| 0.9.5 (Beta)    | iOS 17.0            | iOS 17.0 or later       |
| 0.9.0 (Beta)    | iOS 17.0            | iOS 17.0 or later       |
| 0.8.0 (Beta)    | iOS 17.0            | iOS 17.0 or later       |
| 0.7.0 (Alpha)   | iOS 17.0            | iOS 17.0 or later       |

For detailed release notes and features added in each version, see the [Release Notes](./Release-Notes) documentation.

---

**Last Updated**: June 15, 2023
