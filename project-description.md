# Project Description

## Introduction

IconInk is a native iOS application developed using Swift and SwiftUI, designed specifically for tattoo and piercing shops to streamline their client documentation processes. The application addresses the critical need for proper client identification and informed consent collection in an industry where documentation is essential for legal compliance and risk management.

## Problem Statement

Tattoo and piercing shops face several challenges with traditional paper-based documentation:

1. **Inefficient document management**: Physical forms are cumbersome to store, organize, and retrieve.
2. **Potential for human error**: Manual data entry from IDs to forms increases the risk of mistakes.
3. **Document retention concerns**: Physical documents can be damaged, lost, or difficult to maintain long-term.
4. **Regulatory compliance burden**: Meeting state regulations regarding consent and record-keeping.
5. **ID verification challenges**: Ensuring clients have provided valid identification.

## Solution

IconInk provides a streamlined, device-only digital solution that:

1. **Digitizes the client intake process**: Using the device camera to scan and extract information from state identification cards.
2. **Creates professional consent forms**: Generates a standard consent form with the client's information.
3. **Captures digital signatures**: Records client signatures directly on the device.
4. **Maintains secure local records**: Stores all documentation securely on the device with no cloud dependencies.
5. **Overlays ID on consent forms**: Embeds a copy of the client's ID in the top corner of the consent form PDF.

## Key Features (MVP)

1. **ID Scanning**

   - Camera-based capture of state identification documents
   - Automatic extraction of client information
   - Local verification of ID validity

2. **Consent Form Generation**

   - Standard consent form template
   - Auto-population with client information from ID
   - ID image overlay in the top corner

3. **Digital Signatures**

   - TouchScreen signature capture
   - Integration with consent forms
   - Legally binding documentation

4. **Local Data Management**
   - On-device storage using SwiftData and FileManager
   - No internet or cloud dependencies
   - Protected by device security (biometrics/passcode)

## Target Users

The application is designed for:

- Tattoo artists and piercers
- Shop managers and owners
- Front desk staff at tattoo and piercing establishments

## Unique Value Proposition

IconInk distinguishes itself by:

1. Being specifically tailored to the tattoo and piercing industry's documentation needs
2. Focusing on a streamlined, intuitive user experience for busy shop environments
3. Providing robust ID verification integrated with consent form generation
4. Ensuring complete privacy with 100% local, on-device data storage
5. Eliminating paper-based workflows while maintaining all documents on the device

## Technological Approach

IconInk is built on modern iOS technologies:

- **SwiftUI**: For building the user interface
- **SwiftData**: For local data persistence
- **Vision Framework**: For ID document scanning and text recognition
- **PDFKit**: For generating consent forms with ID overlays
- **PencilKit**: For signature capture

All data remains on the device, with no external dependencies or cloud services, ensuring maximum privacy and security while maintaining a simple, focused app architecture.

## Project Scope

### In Scope

- iOS native application development using Swift
- State ID scanning and information extraction
- Digital consent form generation and customization
- Client signature capture
- Secure local data storage
- User management for shop staff

### Out of Scope (Future Considerations)

- Android version
- Cloud-based data synchronization
- Client appointment scheduling
- Integration with payment systems
- Advanced analytics and reporting
