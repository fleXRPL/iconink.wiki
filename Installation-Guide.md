# Installation Guide

## Overview

This guide provides step-by-step instructions for installing and initially configuring the IconInk iOS application for tattoo and piercing shops. IconInk is a standalone iOS application designed to streamline client documentation, ID verification, and consent form management.

## System Requirements

Before installing IconInk, ensure your device meets these minimum requirements:

### Device Requirements

- **Compatible Devices**: iPhone X or newer
- **Operating System**: iOS 17.0 or later (required for SwiftData support)
- **Storage Space**: Minimum 50MB free space (200MB recommended)
- **Camera**: Functioning rear camera for ID scanning
- **Authentication**: Face ID or Touch ID capability recommended

### Network Requirements

- Internet connection required only for initial installation
- No internet required for daily operation (local-only app)

## Installation Process

Follow these steps to install IconInk on your iOS device:

### App Store Installation

```mermaid
flowchart TD
    A[Open App Store] --> B[Search for IconInk]
    B --> C[Tap GET/Download]
    C --> D[Authenticate with Apple ID]
    D --> E[Wait for Download]
    E --> F[App Installed]
```

1. Open the **App Store** on your iOS device
2. Tap the **Search** tab at the bottom
3. Type "IconInk" in the search field
4. Locate IconInk in the search results and tap **GET** or download icon
5. Authenticate with Face ID, Touch ID, or Apple ID password if prompted
6. Wait for the download and installation to complete
7. Once installed, the IconInk icon will appear on your home screen or App Library

### TestFlight Installation (Beta Testers)

If you've been invited to test a pre-release version:

1. Receive TestFlight invitation email
2. Tap the invitation link from your iOS device
3. If prompted, download TestFlight from the App Store
4. Once TestFlight is installed, return to the invitation and tap "Accept"
5. Tap "Install" to download IconInk beta version
6. The TestFlight version will appear with an orange dot on the app icon

## Initial Setup

When launching IconInk for the first time, you'll need to complete several setup steps:

### First Launch Setup

1. Locate and tap the IconInk app icon on your home screen or App Library
2. Read the welcome screen and tap "Get Started"
3. Review and accept the Terms of Service and Privacy Policy
4. Set up app permissions when prompted:

```mermaid
sequenceDiagram
    participant User
    participant App as IconInk App
    participant iOS

    User->>App: Launch App
    App->>User: Display Welcome Screen
    User->>App: Tap "Get Started"
    App->>User: Show Terms & Privacy
    User->>App: Accept Terms
    App->>iOS: Request Camera Permission
    iOS->>User: Camera Permission Dialog
    User->>iOS: Allow Camera Access
    iOS->>App: Permission Granted
    App->>iOS: Request Face ID Permission
    iOS->>User: Face ID Permission Dialog
    User->>iOS: Allow Face ID
    iOS->>App: Permission Granted
    App->>User: Setup Security
    User->>App: Configure PIN
    App->>User: Show Shop Info Setup
    User->>App: Enter Shop Information
    App->>User: Setup Complete
```

### Permission Setup

IconInk requires specific permissions to function properly:

#### Camera Permission

1. When prompted "IconInk Would Like to Access the Camera", tap **Allow**
2. This permission is required for ID scanning functionality
3. If denied, you can enable it later in iOS Settings > Privacy > Camera

#### Face ID / Touch ID Permission

1. When prompted "IconInk Would Like to Use Face ID", tap **OK**
2. This permission enables secure authentication for accessing the app
3. If denied, you can use PIN authentication instead

### Security Setup

1. Create a backup PIN code:
   - This PIN is used when biometric authentication is unavailable
   - Choose a secure 6-digit PIN that isn't easily guessable
   - Confirm the PIN by entering it a second time
   - Store this PIN securely - you'll need it if biometric authentication fails

### Shop Information

1. Enter your shop's details (can be updated later):
   - Business name
   - Address
   - Phone number
   - Email (optional)
   - Website (optional)
2. Tap "Save" to continue

## Verification

After installation and setup, perform these steps to verify the application is working correctly:

### Functionality Check

1. Navigate through each main tab to ensure they load properly:

   - Clients
   - Scan ID
   - Forms
   - Settings

2. Test the camera functionality:

   - Tap the Scan ID tab
   - Ensure the camera activates
   - Try scanning a sample ID (doesn't need to be real for testing)

3. Test form creation:
   - Go to Forms tab
   - Tap "+" to start a new form
   - Ensure form templates load properly

### Troubleshooting Installation Issues

#### App Won't Download

- Ensure you have sufficient storage space
- Check your internet connection
- Verify your Apple ID is properly signed in
- Restart your device and try again

#### Permissions Issues

- If you accidentally denied a permission:
  1. Go to iOS Settings
  2. Scroll down and tap on "IconInk"
  3. Enable the required permissions

#### App Crashes on Launch

1. Force close the app:
   - On Face ID devices: Swipe up from the bottom and hold
   - On Home button devices: Double-click Home and swipe up on the app
2. Restart your device
3. Try launching the app again
4. If problems persist, uninstall and reinstall the app

## Multiple Device Setup

IconInk is designed to work as a standalone application on individual devices. If you need to use IconInk on multiple devices in your shop:

### Setting Up Additional Devices

1. Install IconInk on each device following the installation steps above
2. Complete the setup process on each device
3. Note that each installation is independent - data is not automatically synchronized between devices

### Data Consistency Considerations

Since IconInk doesn't use cloud synchronization (by design for privacy), consider these tips for multiple device deployments:

1. **Designate Primary Devices**: Assign specific devices for specific purposes:

   - Front desk device for client check-in
   - Artist stations for form completion

2. **Manual Data Transfer**: For transferring client data between devices:
   - Use the export/import functionality in Settings > Data Management
   - Securely transfer the encrypted backup file between devices
   - Import on the target device

## Updating IconInk

IconInk will receive periodic updates to add features, improve performance, and fix issues.

### Regular Updates

1. Updates are available through the App Store:

   - You'll receive a notification when updates are available
   - Or check manually in the App Store under the Updates tab

2. To update:
   - Open the App Store
   - Tap your profile icon at the top right
   - Scroll down to see available updates
   - Tap "Update" next to IconInk, or tap "Update All"

### Beta Updates (TestFlight Users)

1. If you're a TestFlight tester:
   - You'll receive notifications in TestFlight when new beta versions are available
   - Open TestFlight and tap "Update" to install the latest beta version

### Post-Update Steps

After updating IconInk, it's recommended to:

1. Review any new features in the "What's New" section
2. Check settings to configure any new options
3. Verify all functionality works as expected

## Uninstallation

If you need to uninstall IconInk:

1. **IMPORTANT**: Back up your data first:

   - Go to Settings > Data Management > Create Backup
   - Export the backup file to a secure location

2. Uninstall the app:

   - Touch and hold the IconInk app icon
   - Tap "Remove App"
   - Tap "Delete App" to confirm
   - Tap "Delete" again

3. NOTE: Uninstalling the app will permanently delete all client records and forms from the device

## Security Recommendations

To ensure the security of client data stored in IconInk:

1. **Device Security**:

   - Enable device passcode/Face ID/Touch ID
   - Configure auto-lock to a short duration
   - Enable "Find My" to remotely erase the device if lost

2. **App Access**:

   - Use a strong PIN for IconInk backup authentication
   - Don't share the PIN with unauthorized personnel
   - Configure IconInk to lock when the app goes to background

3. **Physical Security**:
   - Ensure devices running IconInk are not left unattended
   - Store devices in secure locations when not in use
   - Limit access to devices with IconInk installed

## Additional Resources

- **User Manual**: For detailed usage instructions
- **Frequently Asked Questions**: For common questions and issues
- **Support Contact**: support@iconink.app for installation assistance
- **Website**: www.iconink.app for the latest information and guides
