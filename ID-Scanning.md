# ID Scanning

## Overview

ID Scanning is a core feature of IconInk that allows tattoo and piercing shop staff to quickly capture and verify client identification documents. Using the device's camera and Apple's Vision framework, IconInk can extract relevant client information from government-issued IDs and automatically populate client records.

## Key Functionality

The ID Scanning module offers the following capabilities:

### Document Capture

```mermaid
flowchart TD
    A[User Interface] --> B[Camera Access]
    B --> C[Document Framing Guide]
    C --> D[Auto-Capture]
    D --> E[Image Processing]
```

- High-resolution camera capture optimized for ID documents
- Visual guide overlay to help position the ID properly
- Auto-capture when ID is properly framed and focused
- Image processing to enhance readability

### Text Recognition and Extraction

```mermaid
flowchart TD
    A[Captured Image] --> B[Vision Framework OCR]
    B --> C[Text Recognition]
    C --> D[Field Extraction]
    D --> E[Data Validation]
    E --> F[Client Information]
```

- Uses Apple's Vision framework for on-device Optical Character Recognition (OCR)
- Recognizes and extracts key fields from common ID formats:
  - Full name
  - Date of birth
  - ID number
  - Address
  - Expiration date
  - Issuing state/authority

### Validation

- Age verification (minimum age requirement check)
- Expiration date validation
- Format verification for ID numbers
- Visual inspection mode for staff to confirm accuracy

## Implementation

### Technical Components

#### VisionKit Integration

IconInk uses VisionKit's `VNDocumentCameraViewController` for the document scanning interface:

```swift
import VisionKit

class IDScannerViewController: UIViewController, VNDocumentCameraViewControllerDelegate {
    
    func scanID() {
        let documentCameraViewController = VNDocumentCameraViewController()
        documentCameraViewController.delegate = self
        present(documentCameraViewController, animated: true)
    }
    
    func documentCameraViewController(_ controller: VNDocumentCameraViewController, didFinishWith scan: VNDocumentCameraScan) {
        // Process the scanned document
        let image = scan.imageOfPage(at: 0)
        processIDImage(image)
        controller.dismiss(animated: true)
    }
    
    // Other delegate methods...
}
```

#### Vision Framework for OCR

The Vision framework is used to perform on-device text recognition:

```swift
import Vision

func processIDImage(_ image: UIImage) {
    guard let cgImage = image.cgImage else { return }
    
    let requestHandler = VNImageRequestHandler(cgImage: cgImage, options: [:])
    let request = VNRecognizeTextRequest(completionHandler: recognizeTextHandler)
    request.recognitionLevel = .accurate
    
    do {
        try requestHandler.perform([request])
    } catch {
        print("Failed to perform text recognition: \(error)")
    }
}

func recognizeTextHandler(request: VNRequest, error: Error?) {
    guard let observations = request.results as? [VNRecognizedTextObservation] else { return }
    
    let recognizedStrings = observations.compactMap { observation in
        observation.topCandidates(1).first?.string
    }
    
    // Process recognized text to extract ID information
    extractIDInformation(from: recognizedStrings)
}
```

#### Data Extraction

Once text is recognized, pattern matching and NLP techniques extract the relevant information:

```swift
func extractIDInformation(from textLines: [String]) {
    var idInfo = IDInformation()
    
    for line in textLines {
        // Name extraction (typically follows "NAME:" or is in a specific format)
        if line.contains("NAME:") || isNameFormat(line) {
            let name = extractName(from: line)
            idInfo.firstName = name.firstName
            idInfo.lastName = name.lastName
        }
        
        // DOB extraction (looks for date patterns)
        if line.contains("DOB:") || line.contains("DATE OF BIRTH:") || isDateFormat(line) {
            idInfo.dateOfBirth = extractDate(from: line)
        }
        
        // ID Number extraction
        if line.contains("ID:") || line.contains("DL:") || isIDNumberFormat(line) {
            idInfo.idNumber = extractIDNumber(from: line)
        }
        
        // Address extraction
        if line.contains("ADDRESS:") || isAddressFormat(line) {
            idInfo.address = extractAddress(from: line)
        }
        
        // Expiration date extraction
        if line.contains("EXP:") || line.contains("EXPIRES:") {
            idInfo.expirationDate = extractDate(from: line)
        }
    }
    
    // Process the extracted information
    validateAndSaveIDInformation(idInfo)
}
```

### User Experience

The ID scanning experience follows this flow:

1. User taps "Scan ID" button
2. Camera interface opens with framing guide
3. User positions ID within the guide
4. Camera automatically captures when properly framed
5. Processing indicator appears while text is being recognized
6. Extracted information is displayed for verification
7. User confirms or edits information
8. Information is saved to client record

### Privacy Considerations

- All processing happens on-device
- Images are not sent to any external servers
- ID images are stored securely with iOS Data Protection
- Users can delete ID images at any time
- App requires explicit camera permissions

## Best Practices for ID Scanning

- **Good Lighting**: Ensure adequate lighting when scanning IDs
- **Flat Surface**: Place ID on a dark, flat surface for best results
- **Avoid Glare**: Position to minimize reflections and glare
- **Complete Visibility**: Ensure the entire ID is visible in the frame
- **Manual Review**: Always review extracted information for accuracy

## Limitations

- Accuracy depends on ID condition and lighting
- Some specialty or uncommon ID formats may not extract correctly
- Certain security features (holograms, etc.) may interfere with scanning
- Non-English IDs may have limited support

## Future Enhancements

- Support for international ID formats
- Enhanced validation using more security features
- Barcode/QR code scanning for compatible IDs
- ML improvements for increased accuracy 