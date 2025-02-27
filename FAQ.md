# Frequently Asked Questions

## General Questions

### What is IconInk?

IconInk is a dedicated iOS application for tattoo and piercing shops that digitizes and streamlines client documentation, ID verification, and consent form management. It allows shops to scan client IDs, automatically extract information, generate digital consent forms, and securely store all client records locally on the device.

### What platforms does IconInk support?

IconInk is currently available only for iOS devices running iOS 17.0 or later. We recommend using iPhone X or newer for optimal camera performance during ID scanning.

### Does IconInk store data in the cloud?

No. IconInk is designed with privacy as a core principle, and all data is stored exclusively on your device. There are no cloud servers, no accounts to create, and no data synchronization services. This design choice ensures maximum privacy and security of your clients' sensitive information.

### Why does IconInk require iOS 17?

IconInk uses Apple's SwiftData framework for secure and efficient local data storage, which is only available in iOS 17 and newer. This modern data persistence framework provides significant benefits for performance, security, and reliability.

## Installation & Setup

### How do I install IconInk?

1. Open the App Store on your iOS device
2. Search for "IconInk"
3. Tap "Get" to download and install
4. Follow the on-screen setup instructions

For detailed steps, please refer to the [Installation Guide](./Installation-Guide).

### What permissions does IconInk require?

IconInk requires the following permissions:

- **Camera access**: For scanning ID documents
- **Face ID/Touch ID**: For secure authentication
- **Photo library access** (optional): Only if you want to import existing ID images

### How do I set up multiple devices in my shop?

Each device runs IconInk independently, with its own local database. You can install IconInk on multiple devices, but data is not automatically synchronized between them. You can manually transfer data using the backup/restore functionality in Settings > Data Management.

### Can I change my PIN code?

Yes. Go to Settings > Security > Change PIN, enter your current PIN, then create and confirm your new PIN.

## ID Scanning

### What types of IDs can be scanned?

IconInk can scan and process government-issued identification documents, including:

- Driver's licenses
- State ID cards
- Passport cards
- Military IDs
- Resident alien cards

The scanning works best with US-issued IDs that follow standard formats.

### Why isn't the ID scanning working properly?

Several factors can affect ID scanning performance:

- **Lighting conditions**: Ensure adequate, even lighting without glare
- **Camera focus**: Keep the ID steady and ensure the camera can focus properly
- **ID condition**: Damaged, worn, or faded IDs may be harder to scan
- **ID format**: Unusual or non-standard ID formats may not extract correctly

Try adjusting lighting, using a dark background behind the ID, and ensuring the ID is flat and fully visible in the frame.

### Can I edit information after scanning?

Yes. After scanning, you'll see a review screen where you can verify and edit any incorrect or missing information before saving the client record.

### Is OCR processing done on-device or in the cloud?

All optical character recognition (OCR) processing happens entirely on your device using Apple's Vision framework. Images and extracted data never leave your device.

## Consent Forms

### What form templates are included?

IconInk comes with standard templates for:

- Tattoo consent
- Piercing consent
- Cover-up consent
- Removal consent
- Jewelry consent
- Aftercare instructions

### Can I customize the consent form templates?

Yes. You can customize elements of the consent forms in Settings > Form Customization. You can modify the header, default text, add custom shop information, and include additional legal language.

### Are digital signatures legally binding?

In most jurisdictions, electronic signatures are legally valid for consent forms. IconInk includes key elements that support legal validity:

- Clear intent to sign
- Association with specific client data and ID verification
- Signature control by the client
- Document association
- Tamper protection
- Record retention

However, legal requirements vary by location, so we recommend verifying compliance with your local regulations.

### How do I share a completed consent form with a client?

After finalizing a form, you can tap the share button to:

- Email the form to the client
- Print the form
- AirDrop the form to the client's device
- Share via messaging apps

### Can I import my existing consent form templates?

The current version doesn't support importing custom templates. However, you can customize the existing templates with your specific language and requirements.

## Data Management

### How do I back up my data?

1. Go to Settings > Data Management
2. Tap "Create Backup"
3. Choose a destination (Files app, iCloud Drive, etc.)
4. Enter a password to encrypt the backup
5. Tap "Export"

Always keep backup passwords in a secure location.

### How do I restore my data from a backup?

1. Go to Settings > Data Management
2. Tap "Restore from Backup"
3. Select your backup file
4. Enter the backup password
5. Tap "Restore"

Note that restoring from a backup replaces all existing data in the app.

### What happens to my data if I uninstall the app?

All data stored in IconInk will be permanently deleted if you uninstall the app. Always create a backup before uninstalling.

### Is there a limit to how many client records I can store?

There is no fixed limit imposed by the application. The practical limit depends on your device's available storage space. Most shops will be able to store thousands of client records without issue.

### How secure is my data?

IconInk employs multiple layers of security:

- Device-level authentication (Face ID/Touch ID/PIN)
- iOS Data Protection for file encryption
- Additional encryption for sensitive fields
- Local-only storage (no network transmission)
- Secure data deletion protocols

## Troubleshooting

### The app crashes on startup. What should I do?

1. Force-quit the app and try again
2. Restart your device
3. Ensure you have enough storage space
4. Update to the latest iOS version
5. If problems persist, uninstall and reinstall the app (create a backup first)

### Why isn't the camera working?

1. Check that you've granted camera permissions in Settings > Privacy > Camera
2. Ensure no other app is currently using the camera
3. Restart the app
4. Try restarting your device

### I forgot my PIN code. How can I access the app?

If you've forgotten your PIN and can't use biometric authentication:

1. Try the default PIN if you never changed it (typically 123456)
2. If that doesn't work, you'll need to uninstall and reinstall the app, which will reset security but also delete all data
3. After reinstalling, restore from your most recent backup

### Form generation is failing. What's wrong?

1. Verify the client has complete information
2. Check available storage space on your device
3. Restart the app
4. Try a different form template

### The app is running slowly. How can I improve performance?

1. Restart the app
2. Close other apps running in the background
3. Check available storage space on your device
4. Restart your device
5. If problems persist, export a backup, uninstall, and reinstall the app

## Business Use

### How many staff members can use IconInk?

The app doesn't have user accounts or multi-user support in its current version. Anyone with access to the device and the authentication credentials can use all features of the app.

### Can IconInk integrate with my existing business software?

IconInk is designed as a standalone solution and doesn't directly integrate with other business software. However, you can export client information and forms as PDFs for use in other systems.

### Is there a desktop or Android version?

IconInk is currently available only for iOS devices. Desktop and Android versions are not available at this time.

### Can IconInk handle multiple shop locations?

You can install IconInk on devices at different locations, but each installation is independent. If you need to share client data between locations, you would need to manually transfer backups between devices.

### Does IconInk provide analytics or reporting?

The current version doesn't include analytics or reporting features. This is a planned feature for future updates.

## Updates & Support

### How often is IconInk updated?

We release updates regularly, approximately once every 1-2 months, to add new features, fix bugs, and improve performance.

### How do I update IconInk?

Updates are delivered through the App Store. You'll receive a notification when an update is available, or you can check manually in the App Store under the Updates tab.

### What should I do if I find a bug?

If you encounter a bug or issue:

1. Go to Settings > Help > Report an Issue
2. Describe the problem in detail
3. Include steps to reproduce the issue
4. Tap "Send Report"

Alternatively, you can email support@iconink.app with details about the issue.

### How do I request a new feature?

We welcome feature suggestions! Please send your ideas to:

- Email: feedback@iconink.app
- Settings > Help > Suggest a Feature

### Where can I get help if I have more questions?

For additional assistance:

- Check the [User Manual](./User-Manual) for detailed instructions
- Email support@iconink.app for technical support
- Visit our website at www.iconink.app for additional resources
