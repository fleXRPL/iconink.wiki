# Digital Signatures

## Overview

Digital signatures are a critical component of IconInk's consent form system, providing a legally binding way for clients to acknowledge and agree to the terms of service. The application offers a smooth, intuitive signature capture experience using Apple's PencilKit framework, allowing clients to sign directly on the iOS device.

## Feature Overview

```mermaid
flowchart TD
    A[Signature Capture] --> B[Validation]
    B --> C[Storage]
    C --> D[Association with Form]
    D --> E[Display & Verification]
```

The digital signature system provides:

- Natural, fluid drawing experience for authentic signatures
- Secure, tamper-evident signature storage
- Timestamp verification for audit purposes
- Integration with consent form generation
- Local-only storage for privacy

## Technical Implementation

### Signature Capture Interface

IconInk uses PencilKit for signature capture, providing a natural drawing experience that supports both finger and Apple Pencil input:

```swift
import SwiftUI
import PencilKit

struct SignatureView: View {
    @State private var canvasView = PKCanvasView()
    @Binding var signatureImage: UIImage?
    @Binding var isPresented: Bool
    var onComplete: (UIImage) -> Void
    
    var body: some View {
        VStack(spacing: 20) {
            Text("Please sign below")
                .font(.headline)
                .padding(.top)
            
            SignatureCanvas(canvasView: $canvasView)
                .frame(height: 200)
                .background(Color(uiColor: .systemBackground))
                .cornerRadius(8)
                .overlay(
                    RoundedRectangle(cornerRadius: 8)
                        .stroke(Color.gray, lineWidth: 1)
                )
                .padding(.horizontal)
            
            HStack(spacing: 40) {
                Button(action: {
                    // Clear signature
                    canvasView.drawing = PKDrawing()
                }) {
                    Text("Clear")
                        .frame(minWidth: 100)
                }
                .buttonStyle(.bordered)
                
                Button(action: {
                    // Save signature
                    if let drawing = renderSignature() {
                        signatureImage = drawing
                        onComplete(drawing)
                        isPresented = false
                    }
                }) {
                    Text("Done")
                        .frame(minWidth: 100)
                }
                .buttonStyle(.borderedProminent)
                .disabled(canvasView.drawing.strokes.isEmpty)
            }
            .padding(.bottom)
        }
        .frame(maxWidth: .infinity)
        .background(Color(uiColor: .systemGroupedBackground))
        .cornerRadius(12)
        .padding()
    }
    
    private func renderSignature() -> UIImage? {
        // Check if the signature is valid (not empty)
        if canvasView.drawing.strokes.isEmpty {
            return nil
        }
        
        // Render the signature as an image
        let bounds = canvasView.bounds
        let renderer = UIGraphicsImageRenderer(bounds: bounds)
        
        let signatureImage = renderer.image { context in
            // Fill with clear background
            UIColor.clear.setFill()
            context.fill(bounds)
            
            // Draw the signature
            canvasView.drawing.image(from: bounds, scale: UIScreen.main.scale).draw(in: bounds)
        }
        
        return signatureImage
    }
}

struct SignatureCanvas: UIViewRepresentable {
    @Binding var canvasView: PKCanvasView
    
    func makeUIView(context: Context) -> PKCanvasView {
        // Configure the canvas
        canvasView.tool = PKInkingTool(.pen, color: .black, width: 2)
        canvasView.backgroundColor = .clear
        canvasView.drawingPolicy = .anyInput
        
        return canvasView
    }
    
    func updateUIView(_ uiView: PKCanvasView, context: Context) {
        // Nothing to update
    }
}
```

### Signature Validation

The application includes validation to ensure signatures meet quality and completeness requirements:

```swift
struct SignatureValidator {
    
    // Checks if a signature is valid based on various criteria
    func isValid(_ signature: UIImage) -> Bool {
        // 1. Check if signature exists
        guard let cgImage = signature.cgImage else {
            return false
        }
        
        // 2. Check minimum pixel count (to prevent simple dots)
        let pixelCount = countPixels(in: cgImage)
        if pixelCount < 100 {
            return false
        }
        
        // 3. Check for minimum dimensions
        if signature.size.width < 50 || signature.size.height < 20 {
            return false
        }
        
        return true
    }
    
    // Count non-transparent pixels to ensure signature has substance
    private func countPixels(in image: CGImage) -> Int {
        let width = image.width
        let height = image.height
        let bytesPerRow = width * 4
        
        guard let context = CGContext(
            data: nil,
            width: width,
            height: height,
            bitsPerComponent: 8,
            bytesPerRow: bytesPerRow,
            space: CGColorSpaceCreateDeviceRGB(),
            bitmapInfo: CGImageAlphaInfo.premultipliedLast.rawValue
        ) else {
            return 0
        }
        
        context.draw(image, in: CGRect(x: 0, y: 0, width: width, height: height))
        
        guard let data = context.data else {
            return 0
        }
        
        let buffer = data.bindMemory(to: UInt8.self, capacity: width * height * 4)
        
        var nonTransparentPixels = 0
        
        for y in 0..<height {
            for x in 0..<width {
                let pixelIndex = (y * bytesPerRow) + (x * 4)
                let alpha = buffer[pixelIndex + 3]
                
                if alpha > 0 {
                    nonTransparentPixels += 1
                }
            }
        }
        
        return nonTransparentPixels
    }
}
```

### Signature Storage

Signatures are stored securely on the device:

```swift
import Foundation
import UIKit

class SignatureStorage {
    private let fileManager = FileManager.default
    
    // Save a signature image to secure storage
    func saveSignature(_ signatureImage: UIImage, signatureId: UUID) -> URL? {
        guard let imageData = signatureImage.pngData() else {
            return nil
        }
        
        let signaturesDirectory = getSignaturesDirectory()
        let signatureURL = signaturesDirectory.appendingPathComponent("\(signatureId.uuidString).png")
        
        do {
            try imageData.write(to: signatureURL, options: .completeFileProtection)
            
            // Create metadata for the signature
            let metadata: [String: Any] = [
                "id": signatureId.uuidString,
                "createdAt": Date().timeIntervalSince1970,
                "originalImageSize": [
                    "width": signatureImage.size.width,
                    "height": signatureImage.size.height
                ]
            ]
            
            // Save metadata
            let metadataURL = signaturesDirectory.appendingPathComponent("\(signatureId.uuidString)_meta.json")
            let metadataData = try JSONSerialization.data(withJSONObject: metadata, options: [.prettyPrinted])
            try metadataData.write(to: metadataURL, options: .completeFileProtection)
            
            return signatureURL
        } catch {
            print("Error saving signature: \(error)")
            return nil
        }
    }
    
    // Load a signature from storage
    func loadSignature(signatureId: UUID) -> UIImage? {
        let signaturesDirectory = getSignaturesDirectory()
        let signatureURL = signaturesDirectory.appendingPathComponent("\(signatureId.uuidString).png")
        
        guard fileManager.fileExists(atPath: signatureURL.path),
              let imageData = try? Data(contentsOf: signatureURL),
              let signatureImage = UIImage(data: imageData) else {
            return nil
        }
        
        return signatureImage
    }
    
    // Delete a signature from storage
    func deleteSignature(signatureId: UUID) -> Bool {
        let signaturesDirectory = getSignaturesDirectory()
        let signatureURL = signaturesDirectory.appendingPathComponent("\(signatureId.uuidString).png")
        let metadataURL = signaturesDirectory.appendingPathComponent("\(signatureId.uuidString)_meta.json")
        
        var success = true
        
        if fileManager.fileExists(atPath: signatureURL.path) {
            do {
                try fileManager.removeItem(at: signatureURL)
            } catch {
                print("Error deleting signature: \(error)")
                success = false
            }
        }
        
        if fileManager.fileExists(atPath: metadataURL.path) {
            do {
                try fileManager.removeItem(at: metadataURL)
            } catch {
                print("Error deleting signature metadata: \(error)")
                success = false
            }
        }
        
        return success
    }
    
    // Get the signatures directory, creating it if necessary
    private func getSignaturesDirectory() -> URL {
        let documentsDirectory = fileManager.urls(for: .documentDirectory, in: .userDomainMask).first!
        let signaturesDirectory = documentsDirectory.appendingPathComponent("signatures")
        
        if !fileManager.fileExists(atPath: signaturesDirectory.path) {
            try? fileManager.createDirectory(at: signaturesDirectory, 
                                           withIntermediateDirectories: true, 
                                           attributes: [FileAttributeKey.protectionKey: FileProtectionType.complete])
        }
        
        return signaturesDirectory
    }
}
```

### Integration with Consent Forms

The signature is embedded into the consent form PDF:

```swift
import PDFKit
import UIKit

extension PDFGenerator {
    
    // Add signature to the PDF document
    func addSignatureToPDF(pdfDocument: PDFDocument, signature: UIImage, at pageIndex: Int) -> Bool {
        guard let page = pdfDocument.page(at: pageIndex) else {
            return false
        }
        
        // Get page bounds
        let pageBounds = page.bounds(for: .mediaBox)
        
        // Create a signature annotation
        let signatureAnnotation = PDFAnnotation(
            bounds: CGRect(x: pageBounds.width * 0.1,
                          y: pageBounds.height * 0.15,
                          width: pageBounds.width * 0.4,
                          height: pageBounds.height * 0.1),
            forType: .stamp,
            withProperties: nil
        )
        
        // Create a scaled signature image
        let renderer = UIGraphicsImageRenderer(size: CGSize(width: pageBounds.width * 0.4, height: pageBounds.height * 0.1))
        let scaledSignature = renderer.image { context in
            // Clear background
            UIColor.clear.setFill()
            context.fill(CGRect(x: 0, y: 0, width: pageBounds.width * 0.4, height: pageBounds.height * 0.1))
            
            // Draw signature proportionally
            let signatureAspect = signature.size.width / signature.size.height
            let maxHeight = pageBounds.height * 0.1
            let targetWidth = maxHeight * signatureAspect
            
            signature.draw(in: CGRect(x: 0, y: 0, width: targetWidth, height: maxHeight))
        }
        
        // Set the signature image as the annotation's appearance
        signatureAnnotation.setValue(scaledSignature, forAnnotationKey: .appearance)
        
        // Add the annotation to the page
        page.addAnnotation(signatureAnnotation)
        
        return true
    }
    
    // Add a timestamp to verify when the signature was made
    func addTimestampToPDF(pdfDocument: PDFDocument, date: Date, at pageIndex: Int) -> Bool {
        guard let page = pdfDocument.page(at: pageIndex) else {
            return false
        }
        
        // Format the date
        let dateFormatter = DateFormatter()
        dateFormatter.dateStyle = .medium
        dateFormatter.timeStyle = .medium
        let dateString = "Signed on: \(dateFormatter.string(from: date))"
        
        // Get page bounds
        let pageBounds = page.bounds(for: .mediaBox)
        
        // Create a text annotation for the timestamp
        let timestampAnnotation = PDFAnnotation(
            bounds: CGRect(x: pageBounds.width * 0.1,
                          y: pageBounds.height * 0.12,
                          width: pageBounds.width * 0.8,
                          height: pageBounds.height * 0.03),
            forType: .freeText,
            withProperties: nil
        )
        
        // Set the timestamp text
        timestampAnnotation.contents = dateString
        timestampAnnotation.font = UIFont.systemFont(ofSize: 10)
        timestampAnnotation.color = UIColor.darkGray
        
        // Add the annotation to the page
        page.addAnnotation(timestampAnnotation)
        
        return true
    }
}
```

## Signature Workflow

```mermaid
sequenceDiagram
    participant C as Client
    participant A as App
    participant F as Form
    participant S as Storage
    
    A->>C: Request Signature
    C->>A: Draw Signature
    A->>A: Validate Signature
    A->>S: Store Signature Image
    S->>A: Return Signature URL
    A->>F: Embed Signature in Form
    A->>F: Add Timestamp to Form
    A->>S: Store Completed Form
    A->>C: Show Confirmation
```

1. The client reviews the form
2. The app presents the signature interface
3. The client signs using finger or Apple Pencil
4. The app validates the signature
5. The signature is saved as an image
6. The signature is embedded in the PDF form
7. A timestamp is added for verification
8. The completed form is saved

## Legal Validity

The digital signatures in IconInk are designed to meet legal standards for electronic signatures:

1. **Intent to Sign**: The app clearly explains to the client that they are signing a legal document
2. **Clear Attribution**: The signature is associated with specific client data and ID verification
3. **Signature Control**: Only the client can create their signature
4. **Document Association**: The signature is embedded in the specific document being signed
5. **Tamper Protection**: The signature is stored securely and embedded in a read-only PDF
6. **Record Retention**: Both the signature and the form are stored securely on the device

## Best Practices

### For Operators

- Ensure the client is the one who physically draws the signature
- Verify the client's identity before requesting their signature
- Allow the client to review the document thoroughly before signing
- Explain the legal implications of the signature
- Review the signature for clarity and completeness
- Provide the client with a digital or printed copy of the signed form

### For Signature Collection

- Ensure adequate screen space for a natural signature
- Position the device at a comfortable angle for signing
- Keep the screen clean to prevent interference with signature
- For better precision, consider using an Apple Pencil if available
- Allow clients to practice before making the final signature
- Provide clear visual feedback during the signature process

## User Experience

The signature capture process is designed to be intuitive:

1. **Clear Instructions**: The app provides clear guidance on how to sign
2. **Visual Feedback**: Real-time display of signature strokes
3. **Error Handling**: Validation to prevent empty or minimal signatures
4. **Confirmation**: Preview of the signature before final submission
5. **Adaptive Layout**: Interface adjusts to different device sizes

## Security Considerations

IconInk employs multiple security measures to protect signatures:

1. **Local Storage Only**: All signatures remain on the device
2. **Data Protection**: iOS Data Protection for at-rest encryption
3. **Secure File Handling**: Signatures are stored with `completeFileProtection`
4. **App-Level Authentication**: Biometric or passcode protection for the app
5. **Secure PDF Generation**: Signatures are embedded into secure PDFs
6. **Metadata Recording**: Timestamps and context information captured

## Limitations and Edge Cases

- **Signature Variability**: Digital signatures may vary from physical signatures
- **Screen Size Limitations**: Smaller devices may constrain signature space
- **Hardware Dependence**: Performance may vary between device models
- **Accessibility Concerns**: May be challenging for users with certain disabilities

## Future Enhancements

- Signature verification against ID document signatures
- Support for stylus devices beyond Apple Pencil
- Enhanced biometric binding (Touch ID/Face ID verification during signing)
- Accessibility improvements for users with motor limitations 