# Roadmap

This document outlines the planned development trajectory for IconInk, providing visibility into upcoming features, enhancements, and long-term direction. The roadmap is subject to change based on user feedback, industry requirements, and technological advancements.

## Development Philosophy

IconInk follows these guiding principles for feature prioritization:

1. **Privacy First**: All features must maintain our commitment to local-only data storage
2. **Minimalist Design**: Focus on essential features that deliver real value
3. **Intuitive UX**: Every feature must be easy to understand and use
4. **Performance**: Ensure the application remains responsive and efficient
5. **Accessibility**: Make the application usable by everyone

## Release Schedule

```mermaid
gantt
    title IconInk Release Timeline
    dateFormat  YYYY-MM-DD

    section Current
    Version 1.0.0 (Current Release)  :done, v1, 2023-06-15, 90d

    section Short-Term
    Version 1.1.0                    :active, v1.1, after v1, 60d
    Version 1.2.0                    :v1.2, after v1.1, 90d

    section Mid-Term
    Version 1.3.0                    :v1.3, after v1.2, 90d
    Version 1.5.0                    :v1.5, after v1.3, 120d

    section Long-Term
    Version 2.0.0                    :v2, after v1.5, 180d
```

## Short-Term Roadmap (Next 6 Months)

### Version 1.1.0 (Q3 2023)

**Theme: Quality of Life Improvements**

#### Planned Features:

- **Enhanced ID Scanning**

  - Improved OCR accuracy for challenging ID formats
  - Real-time feedback on scan quality
  - Support for more state ID formats

- **Form Template Expansion**

  - Additional consent form templates
  - Template customization options
  - Support for shop logo inclusion

- **Export Enhancements**

  - Batch export functionality
  - Additional file format options
  - Enhanced sharing capabilities

- **Client Management Improvements**

  - Advanced search capabilities
  - Client record merging
  - Custom client fields

- **User Experience Refinements**
  - Streamlined navigation
  - Improved form creation workflow
  - Enhanced visual design

#### Technical Improvements:

- Performance optimization for large client databases
- Reduced memory usage during PDF generation
- Enhanced error handling and recovery

### Version 1.2.0 (Q4 2023)

**Theme: Advanced Client Management**

#### Planned Features:

- **Aftercare Instructions Management**

  - Customizable aftercare templates
  - Client-specific aftercare instructions
  - Attachment to consent forms

- **Client Notes & History**

  - Session notes capability
  - Service history timeline
  - Photo attachments for work documentation

- **Enhanced Security**

  - Granular app lock settings
  - Data export/import encryption improvements
  - Session timeout configurations

- **Signature Improvements**
  - Improved signature validation
  - Multiple signature capture options
  - Enhanced signature rendering in PDFs

#### Technical Improvements:

- SwiftData optimization for large datasets
- Enhanced backup/restore functionality
- Reduced app size

## Mid-Term Roadmap (6-12 Months)

### Version 1.3.0 (Q1 2024)

**Theme: Workflow Optimization**

- **Multiple User Profiles**

  - Staff-specific app configurations
  - Artist profiles for form attribution
  - Permission-based access (device-level)

- **Advanced Form Logic**

  - Conditional sections in forms
  - Dynamic field validation
  - Form templates with variable content

- **Statistics & Insights**

  - Basic reporting functionality
  - Client acquisition metrics
  - Service type distribution

- **ID Verification Enhancements**
  - Additional document type support
  - Improved hologram handling
  - ID validation enhancements

### Version 1.5.0 (Q2 2024)

**Theme: Expansion of Core Functionality**

- **Appointment Scheduling Integration**

  - Basic scheduling features
  - Client appointment history
  - Appointment-to-form linking

- **Client Communication**

  - In-app message templates
  - Form sharing enhancements
  - Communication logging

- **Enhanced Form Design**

  - Rich text formatting in forms
  - Advanced layout options
  - Custom form fields

- **Accessibility Improvements**
  - Enhanced VoiceOver support
  - Improved dynamic type compatibility
  - Color contrast enhancements

## Long-Term Vision (Beyond 12 Months)

### Version 2.0.0 (2025)

**Theme: Next Generation Platform**

- **Cross-Device Synchronization**

  - Private local network sync
  - NO cloud dependency
  - Multi-device consistency

- **Advanced Analytics**

  - Comprehensive reporting
  - Business insights
  - Trend identification

- **Enhanced Media Management**

  - Portfolio functionality
  - Before/after comparisons
  - Advanced media organization

- **Intelligent Assistance**
  - On-device suggestions
  - Process optimization
  - Workflow recommendations

## Feature Consideration List

The following features are under consideration but not yet scheduled:

- **iPad-Optimized Interface**

  - Enhanced layouts for larger screens
  - Multi-pane views
  - Apple Pencil optimization

- **Client Self-Service Module**

  - QR code for form preview
  - Client pre-registration
  - Custom client portal

- **Advanced ID Verification**

  - Enhanced security feature detection
  - Additional document type support
  - Improved validation algorithms

- **Performance Mode for Older Devices**
  - Optimized for limited resources
  - Reduced graphical effects
  - Streamlined functionality

## Providing Feedback

We actively encourage user feedback to shape our roadmap. To suggest features or provide input:

1. Email feedback@iconink.app with your suggestions
2. Use the in-app feedback form (Settings > Help > Suggest Feature)
3. Participate in our quarterly user surveys

## Release Policy

- Major versions (e.g., 2.0) may introduce significant architectural changes
- Minor versions (e.g., 1.2) add new features and enhancements
- Patch versions (e.g., 1.1.2) address bugs and minor improvements
- All updates will maintain our core commitment to privacy and local storage
