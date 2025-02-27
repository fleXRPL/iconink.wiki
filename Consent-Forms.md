# Consent Forms

## Overview

Consent forms are a critical component of the IconInk application, providing tattoo and piercing shops with legally compliant documentation for their services. The app generates professional, standardized consent forms that include client information, ID verification, service details, and digital signatures. All forms are stored locally on the device for privacy and security.

## Form Types

IconInk supports multiple types of consent forms to cover various services:

| Form Type | Description | Key Elements |
|-----------|-------------|--------------|
| Tattoo Consent | Standard consent for tattoo services | Health warnings, aftercare instructions |
| Piercing Consent | Standard consent for piercing services | Jewelry information, aftercare instructions |
| Cover-up Consent | Specialized form for tattoo cover-up work | Original tattoo details, cover-up expectations |
| Removal Consent | Consent for tattoo removal procedures | Procedure risks, expected outcomes |
| Jewelry Consent | Specific form for jewelry changes/upgrades | Material specifications, sizing details |
| Aftercare Instructions | Supplementary post-procedure care | Detailed care instructions, follow-up information |

## Form Generation Process

```mermaid
flowchart TD
    A[Client Information] --> D[Form Template Selection]
    B[ID Image] --> C[ID Verification]
    C --> D
    D --> E[Form Generation]
    E --> F[Digital Signature]
    F --> G[PDF Creation]
    G --> H[Local Storage]
```

### Form Creation Flow

1. **Client Selection/Creation**: Choose existing client or create new via ID scanning
2. **Template Selection**: Choose appropriate form type based on service
3. **Form Customization**: Add service-specific details
4. **Preview**: Review form content before signature
5. **Digital Signature**: Client signs directly on device
6. **Finalization**: Form is rendered to PDF and stored locally

## Technical Implementation

### Form Templates

Forms are defined using HTML templates with variable placeholders:

```swift
struct FormTemplate {
    let id: String
    let name: String
    let htmlTemplate: String
    
    static let tattooConsent = FormTemplate(
        id: "tattoo-consent",
        name: "Tattoo Consent Form",
        htmlTemplate: """
        <!DOCTYPE html>
        <html>
        <head>
            <title>Tattoo Consent Form</title>
            <style>
                /* CSS styling */
            </style>
        </head>
        <body>
            <div class="header">
                <h1>Tattoo Consent Form</h1>
                <div class="id-image-container">
                    <!-- ID Image will be placed here -->
                </div>
            </div>
            
            <div class="client-info">
                <p><strong>Name:</strong> {{CLIENT_NAME}}</p>
                <p><strong>Date of Birth:</strong> {{CLIENT_DOB}}</p>
                <p><strong>ID Number:</strong> {{CLIENT_ID_NUMBER}}</p>
                <p><strong>Address:</strong> {{CLIENT_ADDRESS}}</p>
            </div>
            
            <div class="consent-content">
                <h2>Consent Agreement</h2>
                
                <p>I, {{CLIENT_NAME}}, hereby consent to receive a tattoo from the artists at this establishment.</p>
                
                <!-- Additional consent content -->
                
                <p>The tattoo I am requesting is: {{SERVICE_DESCRIPTION}}</p>
                
                <!-- Health questions and declarations -->
                
                <p>I acknowledge that I have been given the opportunity to ask questions about the procedure, and I have received satisfactory answers. I understand that tattoos are permanent and that there are risks associated with getting a tattoo.</p>
            </div>
            
            <div class="signature-section">
                <p><strong>Client Signature:</strong></p>
                <div class="signature-box">
                    <!-- Signature will be placed here -->
                </div>
                <p><strong>Date:</strong> {{CURRENT_DATE}}</p>
            </div>
        </body>
        </html>
        """
    )
    
    // Other form templates...
}
```

### PDF Generation

PDF files are generated using PDFKit, which renders the HTML template with populated values and embeds the ID image and signature:

```swift
import PDFKit
import UIKit

class PDFGenerator {
    
    func generateConsentFormPDF(template: FormTemplate, 
                              client: Client, 
                              serviceDescription: String,
                              idImage: UIImage, 
                              signature: UIImage) -> Data? {
        
        // 1. Substitute placeholders in the HTML template
        var htmlContent = template.htmlTemplate
        htmlContent = htmlContent.replacingOccurrences(of: "{{CLIENT_NAME}}", with: "\(client.firstName) \(client.lastName)")
        htmlContent = htmlContent.replacingOccurrences(of: "{{CLIENT_DOB}}", with: formatDate(client.dateOfBirth))
        htmlContent = htmlContent.replacingOccurrences(of: "{{CLIENT_ID_NUMBER}}", with: client.idNumber)
        htmlContent = htmlContent.replacingOccurrences(of: "{{CLIENT_ADDRESS}}", with: formatAddress(client))
        htmlContent = htmlContent.replacingOccurrences(of: "{{SERVICE_DESCRIPTION}}", with: serviceDescription)
        htmlContent = htmlContent.replacingOccurrences(of: "{{CURRENT_DATE}}", with: formatDate(Date()))
        
        // 2. Create a temporary HTML file
        let tempDirectoryURL = FileManager.default.temporaryDirectory
        let htmlURL = tempDirectoryURL.appendingPathComponent("tempForm.html")
        
        do {
            try htmlContent.write(to: htmlURL, atomically: true, encoding: .utf8)
            
            // 3. Convert HTML to PDF
            guard let pdfData = renderHTMLToPDF(htmlURL: htmlURL) else {
                return nil
            }
            
            // 4. Add ID image and signature to PDF
            return addImagesAndFinalizePDF(pdfData: pdfData, idImage: idImage, signature: signature)
            
        } catch {
            print("Error generating PDF: \(error)")
            return nil
        }
    }
    
    private func renderHTMLToPDF(htmlURL: URL) -> Data? {
        // Implementation of HTML to PDF conversion
        // ...
    }
    
    private func addImagesAndFinalizePDF(pdfData: Data, idImage: UIImage, signature: UIImage) -> Data? {
        // Implementation to add images to PDF
        // ...
    }
    
    // Helper methods for formatting
    private func formatDate(_ date: Date) -> String {
        let formatter = DateFormatter()
        formatter.dateStyle = .medium
        return formatter.string(from: date)
    }
    
    private func formatAddress(_ client: Client) -> String {
        var address = ""
        if let streetAddress = client.address {
            address += streetAddress
        }
        
        if let city = client.city, let state = client.state, let zipCode = client.zipCode {
            address += "\n\(city), \(state) \(zipCode)"
        }
        
        return address
    }
}
```

### Signature Capture

Digital signatures are captured using PencilKit:

```swift
import SwiftUI
import PencilKit

struct SignatureView: View {
    @State private var canvasView = PKCanvasView()
    @State private var signatureImage: UIImage?
    @Binding var isPresented: Bool
    var onSave: (UIImage) -> Void
    
    var body: some View {
        NavigationView {
            VStack {
                Text("Please sign below")
                    .font(.headline)
                    .padding()
                
                SignatureCanvas(canvasView: $canvasView)
                    .frame(maxHeight: 300)
                    .border(Color.gray, width: 1)
                    .padding()
                
                HStack {
                    Button("Clear") {
                        canvasView.drawing = PKDrawing()
                    }
                    .buttonStyle(.bordered)
                    
                    Spacer()
                    
                    Button("Save") {
                        if let signatureImage = canvasView.drawing.image(from: canvasView.bounds, scale: UIScreen.main.scale) {
                            onSave(signatureImage)
                            isPresented = false
                        }
                    }
                    .buttonStyle(.borderedProminent)
                }
                .padding()
            }
            .navigationTitle("Signature Capture")
            .navigationBarTitleDisplayMode(.inline)
            .toolbar {
                ToolbarItem(placement: .navigationBarLeading) {
                    Button("Cancel") {
                        isPresented = false
                    }
                }
            }
        }
    }
}

struct SignatureCanvas: UIViewRepresentable {
    @Binding var canvasView: PKCanvasView
    
    func makeUIView(context: Context) -> PKCanvasView {
        canvasView.tool = PKInkingTool(.pen, color: .black, width: 3)
        canvasView.drawingPolicy = .anyInput
        canvasView.backgroundColor = .clear
        return canvasView
    }
    
    func updateUIView(_ uiView: PKCanvasView, context: Context) {
        // No updates needed
    }
}
```

## Form Storage

### File Structure

Consent forms are stored in a dedicated directory structure:

```
/Documents/
  /consent_forms/
    /{client_id}/
      /{form_id}.pdf      # The PDF consent form
      /{form_id}_meta.json # Metadata about the form
```

### Storage Implementation

```swift
class ConsentFormStorage {
    private let fileManager = FileManager.default
    
    func saveConsentForm(_ pdfData: Data, formId: UUID, clientId: UUID) -> URL? {
        // Create directory structure if needed
        let formsDirectory = getFormsDirectory()
        let clientDirectory = formsDirectory.appendingPathComponent(clientId.uuidString)
        
        do {
            if !fileManager.fileExists(atPath: clientDirectory.path) {
                try fileManager.createDirectory(at: clientDirectory, 
                                             withIntermediateDirectories: true, 
                                             attributes: [FileAttributeKey.protectionKey: FileProtectionType.complete])
            }
            
            // Save PDF file
            let pdfURL = clientDirectory.appendingPathComponent("\(formId.uuidString).pdf")
            try pdfData.write(to: pdfURL, options: .completeFileProtection)
            
            return pdfURL
        } catch {
            print("Error saving consent form: \(error)")
            return nil
        }
    }
    
    func getConsentForm(formId: UUID, clientId: UUID) -> Data? {
        let formsDirectory = getFormsDirectory()
        let pdfURL = formsDirectory
            .appendingPathComponent(clientId.uuidString)
            .appendingPathComponent("\(formId.uuidString).pdf")
        
        do {
            return try Data(contentsOf: pdfURL)
        } catch {
            print("Error loading consent form: \(error)")
            return nil
        }
    }
    
    private func getFormsDirectory() -> URL {
        let documentsDirectory = fileManager.urls(for: .documentDirectory, in: .userDomainMask).first!
        let formsDirectory = documentsDirectory.appendingPathComponent("consent_forms")
        
        if !fileManager.fileExists(atPath: formsDirectory.path) {
            try? fileManager.createDirectory(at: formsDirectory, 
                                          withIntermediateDirectories: true, 
                                          attributes: [FileAttributeKey.protectionKey: FileProtectionType.complete])
        }
        
        return formsDirectory
    }
}
```

## Form Interaction

### Viewing Forms

Users can view saved consent forms with the following functionality:

- Browse forms by client
- Search for specific forms
- View form details including signature and ID image
- Print or share forms as needed

### Form Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Preview
    Preview --> Draft: Edit Form
    Preview --> Signed: Client Signs
    Signed --> Completed: Staff Finalizes
    Completed --> [*]
```

## Legal Considerations

The consent forms include key legal elements:

1. **Clear Consent Statement**: Explicit consent language
2. **Health Disclosures**: Health-related questions and risks
3. **Service Description**: Detailed description of the service
4. **Aftercare Instructions**: Post-procedure care details
5. **ID Verification**: ID image to verify identity
6. **Digital Signature**: Legally binding client signature
7. **Timestamp**: Date and time of agreement
8. **Staff Verification**: Staff member who processed the form

## Best Practices

- **Review Before Signing**: Always review form with client before signature
- **Explain Key Points**: Verbally explain important aspects of the form
- **Answer Questions**: Address any client questions before signing
- **Complete All Fields**: Ensure all required fields are completed
- **Verify Identity**: Check that the ID matches the client
- **Maintain Backups**: Regularly backup consent forms
- **Clear Signature**: Ensure signature is clear and complete

## Customization Options

Shop administrators can customize consent forms with:

- Shop logo/branding
- Custom legal text
- Additional health questions
- Service-specific instructions
- Custom form types

## Limitations

- No cloud synchronization (by design for privacy)
- Limited template customization in MVP
- PDF editing not supported after generation 