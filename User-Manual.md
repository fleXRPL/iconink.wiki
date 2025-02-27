# User Manual

## Introduction

Welcome to IconInk, a dedicated iOS application designed for tattoo and piercing shops to streamline client documentation, ID verification, and consent form management. This user manual will guide you through all aspects of using the application efficiently and effectively.

IconInk allows you to:

- Scan client identification documents
- Extract client information automatically
- Generate digital consent forms
- Capture client signatures
- Securely store all client records locally on your device

## Getting Started

### System Requirements

- iOS 17.0 or later (required for SwiftData support)
- iPhone X or newer (for optimal camera performance)
- At least 50MB of free storage space
- Face ID/Touch ID capability recommended

### Installation

1. Open the App Store on your iOS device
2. Search for "IconInk"
3. Tap "Get" to download and install the application
4. Once installed, locate the IconInk icon on your home screen or App Library

### First Launch

When launching IconInk for the first time:

1. Read and accept the terms of service
2. Grant required permissions when prompted:
   - Camera access (for ID scanning)
   - Face ID/Touch ID access (for security)
3. Set up your shop information (optional):
   - Shop name
   - Shop address
   - Contact information
4. Create a PIN code as a security backup (if biometric authentication is unavailable)

## Application Overview

IconInk is organized into four main sections accessible from the tab bar:

```mermaid
flowchart TD
    A[IconInk App] --> B[Clients]
    A --> C[Scan ID]
    A --> D[Forms]
    A --> E[Settings]

    B --> B1[Client List]
    B --> B2[Client Details]
    B --> B3[Client History]

    C --> C1[Camera Interface]
    C --> C2[ID Review]
    C --> C3[Information Verification]

    D --> D1[Form Templates]
    D --> D2[Form Generation]
    D --> D3[Signature Capture]
    D --> D4[Completed Forms]

    E --> E1[Shop Information]
    E --> E2[Security Settings]
    E --> E3[Form Customization]
    E --> E4[App Preferences]
```

### Main Navigation

- **Clients**: View, search, and manage all client records
- **Scan ID**: Capture and process client ID documents
- **Forms**: Generate, view, and manage consent forms
- **Settings**: Configure application preferences and shop information

## Client Management

### Viewing Clients

1. Tap the **Clients** tab to access the client list
2. Clients are displayed in alphabetical order by last name
3. Use the search bar at the top to find specific clients
4. Pull down to refresh the list

### Client Details

1. Tap on a client in the list to view their details
2. The client profile displays:
   - Personal information
   - ID document image and details
   - Consent form history
3. Tap **Edit** to modify client information
4. Use the action buttons to:
   - Generate a new consent form
   - View or export ID information
   - Delete the client record (requires confirmation)

### Adding a Client Manually

If you prefer to add a client without scanning their ID:

1. In the **Clients** tab, tap the "+" button
2. Select "Manual Entry"
3. Fill in the required fields:
   - First and last name
   - Date of birth
   - ID number and state
   - ID expiration date
4. Add optional information if available:
   - Address
   - City, state, ZIP code
5. Tap "Save" to create the client record

## ID Scanning

The ID scanning feature automates client information entry by capturing and analyzing a government-issued ID document.

### Scanning an ID

1. Tap the **Scan ID** tab
2. Position the ID document within the on-screen frame
   - Ensure good lighting
   - Avoid glare on the ID
   - Keep the ID flat and fully visible in the frame
3. Hold steady - the app will automatically capture the ID when properly positioned
4. Wait while the information is extracted

### Reviewing Extracted Information

After scanning:

1. Review the extracted information for accuracy
2. Correct any fields that weren't properly captured
3. Verify the ID image is clear and legible
4. Tap "Save" to create a new client record with this information
5. If the client already exists, you'll be prompted to update their information or cancel

### Troubleshooting Scan Issues

If you encounter issues with ID scanning:

1. **Poor Image Quality**:
   - Ensure adequate lighting
   - Clean the camera lens
   - Avoid shadows on the ID
2. **Text Recognition Problems**:
   - Try holding the device at a different angle
   - Make sure the ID text is clear and not damaged
   - Use manual entry if OCR consistently fails
3. **Camera Access Issues**:
   - Check permissions in Settings > Privacy > Camera
   - Restart the app
   - Reinstall if permissions persist

## Consent Forms

### Form Types

IconInk provides multiple consent form types:

- **Tattoo Consent**: Standard tattoo procedure consent
- **Piercing Consent**: For all body piercing procedures
- **Cover-up Consent**: Specialized for tattoo cover-up work
- **Removal Consent**: For tattoo removal procedures
- **Jewelry Consent**: For jewelry changes or upgrades
- **Aftercare Instructions**: Post-procedure care documents

### Generating a Consent Form

1. Start from either:
   - A client's profile (tap "New Form")
   - The **Forms** tab (tap "+" and select a client)
2. Select the form type
3. Fill in service-specific details:
   - Service description
   - Location on body
   - Special considerations
4. Tap "Generate Form" to create the document

### Form Preview and Editing

1. Review the generated form
2. Check that client information is correct
3. Verify the service details are accurate
4. Tap "Edit" if changes are needed
5. When satisfied, tap "Continue to Signature"

### Capturing Signatures

1. Present the device to the client for their review
2. Allow the client to read the consent form
3. Answer any questions they may have
4. Have the client sign in the signature area:
   - They can use their finger or an Apple Pencil
   - The signature must be clearly visible
5. If needed, tap "Clear" to restart the signature process
6. When the signature is complete, tap "Save Signature"

### Completing the Form

1. After signature capture, review the completed form
2. Note that the form now includes:
   - Client information
   - Service details
   - Client's ID image (in the corner)
   - Client's signature
   - Current date and time
3. Tap "Finalize" to save the completed form
4. Choose whether to share a copy with the client:
   - Email
   - AirDrop
   - Print
   - Share via messaging

### Viewing Completed Forms

1. Access completed forms from:
   - The **Forms** tab (all forms)
   - A specific client's profile (client's forms)
2. Tap on a form to view it
3. Use the share button to export or print the form
4. Tap "Delete" to remove forms (requires confirmation)

## Application Security

IconInk takes security seriously, implementing several measures to protect sensitive client information.

### Authentication

1. The app requires authentication each time it's opened
2. Authentication options:
   - Face ID (recommended on compatible devices)
   - Touch ID (on devices with Home button)
   - PIN code (as fallback option)

### Configuring Security

1. Go to the **Settings** tab
2. Tap "Security"
3. Configure the following options:
   - Enable/disable biometric authentication
   - Change PIN code
   - Set auto-lock timing
   - Configure background app refresh behavior

### Data Protection

All data in IconInk is:

- Stored locally on the device
- Protected by iOS data encryption
- Never transmitted to external servers

## Settings and Preferences

### Shop Information

Customize shop details that appear on forms:

1. Go to **Settings** > Shop Information
2. Add or edit:
   - Business name
   - Address
   - Phone number
   - Website
   - Logo (optional)

### Form Customization

Adjust form appearance and content:

1. Go to **Settings** > Form Customization
2. Modify:
   - Default text size
   - Form header style
   - Default consent language
   - Additional disclaimer text

### Application Preferences

Configure app behavior:

1. Go to **Settings** > Preferences
2. Adjust:
   - Default form type
   - Sort order for client list
   - Camera settings for ID scanning
   - Auto-save preferences

## Data Management

### Backing Up Data

Although IconInk data is stored locally, it's important to back it up:

1. Go to **Settings** > Data Management
2. Tap "Create Backup"
3. Choose an export location:
   - Files app
   - iCloud Drive
   - Other compatible storage
4. Enter a password to encrypt the backup (remember this password!)
5. Tap "Export" to create the backup file

### Restoring Data

To restore from a backup:

1. Go to **Settings** > Data Management
2. Tap "Restore from Backup"
3. Locate and select your backup file
4. Enter the backup password
5. Tap "Restore" and wait for the process to complete

### Clearing Data

In some situations, you may need to clear app data:

1. Go to **Settings** > Data Management
2. Tap "Clear All Data"
3. Enter your PIN code to confirm
4. WARNING: This permanently deletes all client records and forms

## Troubleshooting

### Common Issues

#### App Won't Open or Crashes

1. Force-quit the app and relaunch
2. Restart your device
3. Ensure iOS is updated to the latest version
4. Reinstall the app if problems persist

#### Camera Not Working

1. Check camera permissions in Settings > Privacy > Camera
2. Ensure no other apps are using the camera
3. Restart the app
4. Restart your device

#### Form Generation Fails

1. Verify the client has complete information
2. Check available storage space on your device
3. Restart the app
4. Try a different form template

#### Authentication Problems

1. Verify Face ID/Touch ID is properly set up in iOS Settings
2. Use PIN code as a fallback method
3. If you forgot your PIN, you may need to reinstall the app (note: this will delete all data)

### Getting Support

If you encounter persistent issues:

1. Check the FAQ section in **Settings** > Help
2. Visit our support website at [support.iconink.app](https://support.iconink.app)
3. Contact support via email at support@iconink.app
4. Include the following information:
   - iOS version
   - Device model
   - App version (found in Settings > About)
   - Detailed description of the issue

## Best Practices

### Optimal Use Guidelines

1. **ID Scanning**:

   - Scan IDs in good lighting
   - Keep the camera lens clean
   - Position IDs against a dark background
   - Verify extracted information before saving

2. **Client Management**:

   - Regularly review and update client information
   - Use search functionality for quick access
   - Organize clients with consistent naming conventions

3. **Form Generation**:

   - Review forms with clients before signature
   - Ensure clients understand all content before signing
   - Use clear, specific service descriptions
   - Share completed forms with clients

4. **Data Security**:
   - Create regular backups
   - Never share your PIN code
   - Lock your device when not in use
   - Update the app regularly for security improvements

### Legal Considerations

IconInk helps streamline documentation, but you should ensure compliance with:

- Local regulations regarding consent documentation
- Privacy laws about storing client information
- Industry standards for tattoo and piercing consent
- Your own shop's policies and liability requirements

## Keyboard Shortcuts (iPad)

When using IconInk on iPad with a keyboard:

| Action       | Shortcut |
| ------------ | -------- |
| New Client   | ⌘+N      |
| Search       | ⌘+F      |
| Save         | ⌘+S      |
| New Form     | ⌘+⇧+N    |
| Print        | ⌘+P      |
| Settings     | ⌘+,      |
| Close/Cancel | Esc      |

## Glossary

- **OCR**: Optical Character Recognition - technology used to extract text from ID images
- **PIN**: Personal Identification Number - backup security code
- **Face ID**: Apple's facial recognition system for device authentication
- **Touch ID**: Apple's fingerprint recognition system for device authentication
- **SwiftData**: Apple's framework for data persistence
- **Local Storage**: Data stored only on your device, not in the cloud

## Version Information

This manual covers IconInk version 1.0. Features and interfaces may change in future updates.

## Legal Information

- IconInk is designed as a tool to assist with documentation
- The application does not provide legal advice
- Always consult local laws and regulations regarding consent requirements
- Users are responsible for ensuring their consent forms meet all legal requirements
