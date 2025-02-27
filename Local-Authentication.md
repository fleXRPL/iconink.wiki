# Local Authentication

## Overview

IconInk implements device-based local authentication to secure access to sensitive client information and consent forms. Using Apple's LocalAuthentication framework, the app leverages biometric authentication (Face ID/Touch ID) and device passcodes to ensure that only authorized users can access the application data.

This approach provides robust security while maintaining the app's local-only design philosophy, with no external authentication servers or cloud dependencies.

## Authentication Flow

```mermaid
flowchart TD
    A[App Launch] --> B{Authentication Required?}
    B -->|Yes| C[Request Authentication]
    B -->|No| J[Access App]
    C --> D{Biometrics Available?}
    D -->|Yes| E[Request Biometric Auth]
    D -->|No| F[Request Passcode]
    E -->|Success| J
    E -->|Failure| G[Fallback to Passcode]
    F -->|Success| J
    F -->|Failure| H[Auth Failed]
    G -->|Success| J
    G -->|Failure| H
    H --> I[Retry or Cancel]
    I --> C
```

## Implementation Details

### LocalAuthentication Integration

IconInk uses the LocalAuthentication framework to implement device-based authentication:

```swift
import LocalAuthentication
import Combine
import Foundation

class AuthenticationService {
    enum AuthenticationError: Error {
        case biometricsNotAvailable
        case authenticationFailed
        case userCancelled
        case systemCancel
        case passcodeNotSet
        case unknown
    }
    
    enum BiometricType {
        case none
        case touchID
        case faceID
    }
    
    // Check which biometric type is available
    func getBiometricType() -> BiometricType {
        let context = LAContext()
        var error: NSError?
        
        guard context.canEvaluatePolicy(.deviceOwnerAuthenticationWithBiometrics, error: &error) else {
            return .none
        }
        
        if #available(iOS 11.0, *) {
            switch context.biometryType {
            case .none:
                return .none
            case .touchID:
                return .touchID
            case .faceID:
                return .faceID
            @unknown default:
                return .none
            }
        } else {
            return context.canEvaluatePolicy(.deviceOwnerAuthenticationWithBiometrics, error: nil) ? .touchID : .none
        }
    }
    
    // Authenticate the user
    func authenticateUser() -> AnyPublisher<Bool, AuthenticationError> {
        return Future<Bool, AuthenticationError> { promise in
            let context = LAContext()
            var error: NSError?
            let canEvaluate = context.canEvaluatePolicy(.deviceOwnerAuthentication, error: &error)
            
            if let error = error {
                switch error.code {
                case LAError.biometryNotAvailable.rawValue:
                    promise(.failure(.biometricsNotAvailable))
                    return
                case LAError.passcodeNotSet.rawValue:
                    promise(.failure(.passcodeNotSet))
                    return
                default:
                    promise(.failure(.unknown))
                    return
                }
            }
            
            guard canEvaluate else {
                promise(.failure(.unknown))
                return
            }
            
            let reason = "Authenticate to access IconInk"
            
            context.evaluatePolicy(.deviceOwnerAuthentication, localizedReason: reason) { success, error in
                DispatchQueue.main.async {
                    if success {
                        promise(.success(true))
                    } else if let error = error as? LAError {
                        switch error.code {
                        case .userCancel:
                            promise(.failure(.userCancelled))
                        case .systemCancel:
                            promise(.failure(.systemCancel))
                        case .authenticationFailed:
                            promise(.failure(.authenticationFailed))
                        default:
                            promise(.failure(.unknown))
                        }
                    } else {
                        promise(.failure(.unknown))
                    }
                }
            }
        }.eraseToAnyPublisher()
    }
}
```

### Authentication View

The application presents an authentication screen at launch using SwiftUI:

```swift
import SwiftUI
import LocalAuthentication

struct AuthenticationView: View {
    @StateObject private var viewModel = AuthenticationViewModel()
    @Environment(\.scenePhase) private var scenePhase
    
    var body: some View {
        ZStack {
            Color(UIColor.systemBackground)
                .ignoresSafeArea()
            
            VStack(spacing: 20) {
                Image(systemName: "lock.shield")
                    .resizable()
                    .scaledToFit()
                    .frame(width: 100, height: 100)
                    .foregroundColor(.accentColor)
                    .padding(.bottom, 20)
                
                Text("IconInk")
                    .font(.largeTitle)
                    .bold()
                
                Text("Secure Authentication Required")
                    .font(.headline)
                    .padding(.bottom, 30)
                
                Button(action: {
                    viewModel.authenticate()
                }) {
                    Label(viewModel.authButtonLabel, systemImage: viewModel.authButtonIcon)
                        .frame(maxWidth: 280)
                        .padding()
                        .background(Color.accentColor)
                        .foregroundColor(.white)
                        .cornerRadius(10)
                }
                .padding(.bottom, 10)
                
                if let errorMessage = viewModel.errorMessage {
                    Text(errorMessage)
                        .foregroundColor(.red)
                        .multilineTextAlignment(.center)
                        .padding(.horizontal)
                }
                
                if viewModel.isAuthenticating {
                    ProgressView()
                        .padding()
                }
            }
            .padding()
        }
        .onAppear {
            viewModel.checkBiometricType()
            viewModel.authenticate()
        }
        .onChange(of: scenePhase) { newPhase in
            if newPhase == .active {
                viewModel.authenticate()
            }
        }
    }
}

class AuthenticationViewModel: ObservableObject {
    private let authService = AuthenticationService()
    
    @Published var isAuthenticating = false
    @Published var isAuthenticated = false
    @Published var biometricType: AuthenticationService.BiometricType = .none
    @Published var errorMessage: String?
    
    var authButtonLabel: String {
        switch biometricType {
        case .touchID:
            return "Authenticate with Touch ID"
        case .faceID:
            return "Authenticate with Face ID"
        case .none:
            return "Authenticate with Passcode"
        }
    }
    
    var authButtonIcon: String {
        switch biometricType {
        case .touchID:
            return "touchid"
        case .faceID:
            return "faceid"
        case .none:
            return "key"
        }
    }
    
    func checkBiometricType() {
        biometricType = authService.getBiometricType()
    }
    
    func authenticate() {
        guard !isAuthenticating else { return }
        
        isAuthenticating = true
        errorMessage = nil
        
        _ = authService.authenticateUser()
            .receive(on: DispatchQueue.main)
            .sink(receiveCompletion: { [weak self] completion in
                guard let self = self else { return }
                self.isAuthenticating = false
                
                switch completion {
                case .finished:
                    break
                case .failure(let error):
                    switch error {
                    case .userCancelled:
                        self.errorMessage = "Authentication cancelled"
                    case .biometricsNotAvailable:
                        self.errorMessage = "Biometric authentication not available"
                    case .authenticationFailed:
                        self.errorMessage = "Authentication failed. Please try again."
                    case .passcodeNotSet:
                        self.errorMessage = "Please set a device passcode to use this app"
                    case .systemCancel:
                        self.errorMessage = "Authentication was cancelled by the system"
                    case .unknown:
                        self.errorMessage = "An unknown error occurred"
                    }
                }
            }, receiveValue: { [weak self] success in
                guard let self = self else { return }
                self.isAuthenticated = success
                
                if success {
                    // Notify the app that authentication was successful
                    NotificationCenter.default.post(name: NSNotification.Name("AuthenticationSuccessful"), object: nil)
                }
            })
    }
}
```

### App Locking

The app implements automatic locking when the app goes to the background:

```swift
import SwiftUI

@main
struct IconInkApp: App {
    @StateObject private var authState = AuthenticationState()
    @Environment(\.scenePhase) private var scenePhase
    
    var body: some Scene {
        WindowGroup {
            if authState.isAuthenticated {
                ContentView()
                    .environmentObject(authState)
            } else {
                AuthenticationView()
                    .environmentObject(authState)
            }
        }
        .onChange(of: scenePhase) { newPhase in
            switch newPhase {
            case .active:
                // App became active
                break
            case .inactive:
                // App became inactive
                break
            case .background:
                // App went to background - lock app if configured to do so
                if authState.lockOnBackground {
                    authState.lockApp()
                }
            @unknown default:
                break
            }
        }
    }
}

class AuthenticationState: ObservableObject {
    @Published var isAuthenticated = false
    @Published var lockOnBackground = true
    
    // UserDefaults for app settings
    private let defaults = UserDefaults.standard
    
    init() {
        // Get lockOnBackground setting from UserDefaults
        self.lockOnBackground = defaults.bool(forKey: "lockOnBackground")
        
        // Default to true if not set
        if !defaults.contains(key: "lockOnBackground") {
            self.lockOnBackground = true
            defaults.set(true, forKey: "lockOnBackground")
        }
    }
    
    func authenticate() {
        self.isAuthenticated = true
    }
    
    func lockApp() {
        self.isAuthenticated = false
    }
    
    func setLockOnBackground(_ shouldLock: Bool) {
        self.lockOnBackground = shouldLock
        defaults.set(shouldLock, forKey: "lockOnBackground")
    }
}

// Extension to check if UserDefaults contains a key
extension UserDefaults {
    func contains(key: String) -> Bool {
        return object(forKey: key) != nil
    }
}
```

## Security Settings

The application provides settings to configure authentication behavior:

```swift
import SwiftUI

struct SecuritySettingsView: View {
    @EnvironmentObject var authState: AuthenticationState
    @StateObject private var viewModel = SecuritySettingsViewModel()
    
    var body: some View {
        List {
            Section(header: Text("App Security")) {
                Toggle("Lock app when in background", isOn: $authState.lockOnBackground)
                    .onChange(of: authState.lockOnBackground) { newValue in
                        authState.setLockOnBackground(newValue)
                    }
                
                Button(action: {
                    viewModel.lockNow()
                }) {
                    Text("Lock Now")
                }
                
                NavigationLink(destination: AuthenticationTimeoutView()) {
                    Text("Authentication Timeout")
                }
            }
            
            Section(header: Text("Biometric Authentication"), 
                    footer: Text("Your biometric data is stored securely by iOS and is never accessible to the application.")) {
                
                HStack {
                    Text("Current Authentication Method")
                    Spacer()
                    Text(viewModel.biometricTypeLabel)
                        .foregroundColor(.secondary)
                }
            }
            
            Section(header: Text("Data Security"), 
                    footer: Text("IconInk uses the highest level of data protection provided by iOS to keep your data secure.")) {
                
                NavigationLink(destination: DataSecurityInfoView()) {
                    Text("About Data Security")
                }
            }
        }
        .navigationTitle("Security")
        .onAppear {
            viewModel.updateBiometricType()
        }
    }
}

class SecuritySettingsViewModel: ObservableObject {
    private let authService = AuthenticationService()
    @Published var biometricType: AuthenticationService.BiometricType = .none
    
    var biometricTypeLabel: String {
        switch biometricType {
        case .touchID:
            return "Touch ID"
        case .faceID:
            return "Face ID"
        case .none:
            return "Device Passcode"
        }
    }
    
    func updateBiometricType() {
        biometricType = authService.getBiometricType()
    }
    
    func lockNow() {
        NotificationCenter.default.post(name: NSNotification.Name("LockAppManually"), object: nil)
    }
}
```

## Authentication Timeout

The app can automatically lock after a period of inactivity:

```swift
import SwiftUI
import Combine

struct AuthenticationTimeoutView: View {
    @AppStorage("authTimeoutMinutes") private var timeoutMinutes = 5
    
    let timeoutOptions = [
        (label: "1 minute", value: 1),
        (label: "5 minutes", value: 5),
        (label: "15 minutes", value: 15),
        (label: "30 minutes", value: 30),
        (label: "1 hour", value: 60),
        (label: "Never", value: 0)
    ]
    
    var body: some View {
        List {
            Section(header: Text("Auto-Lock After"), 
                    footer: Text("The app will automatically lock after the selected period of inactivity.")) {
                
                ForEach(timeoutOptions, id: \.value) { option in
                    Button(action: {
                        timeoutMinutes = option.value
                    }) {
                        HStack {
                            Text(option.label)
                            Spacer()
                            if timeoutMinutes == option.value {
                                Image(systemName: "checkmark")
                                    .foregroundColor(.accentColor)
                            }
                        }
                    }
                    .foregroundColor(.primary)
                }
            }
        }
        .navigationTitle("Timeout Settings")
    }
}

class InactivityManager {
    static let shared = InactivityManager()
    
    private var inactivityTimer: Timer?
    private var timeoutMinutes: Int {
        UserDefaults.standard.integer(forKey: "authTimeoutMinutes")
    }
    
    private init() {
        // Setup observation of app state
        NotificationCenter.default.addObserver(self, 
                                               selector: #selector(appDidBecomeActive), 
                                               name: UIApplication.didBecomeActiveNotification, 
                                               object: nil)
        
        NotificationCenter.default.addObserver(self, 
                                               selector: #selector(userDidInteract), 
                                               name: NSNotification.Name("UserDidInteract"), 
                                               object: nil)
    }
    
    func startMonitoring() {
        resetTimer()
    }
    
    @objc private func appDidBecomeActive() {
        resetTimer()
    }
    
    @objc private func userDidInteract() {
        resetTimer()
    }
    
    private func resetTimer() {
        // If timeout is set to 0 (never), don't start the timer
        guard timeoutMinutes > 0 else {
            return
        }
        
        inactivityTimer?.invalidate()
        
        inactivityTimer = Timer.scheduledTimer(
            timeInterval: TimeInterval(timeoutMinutes * 60),
            target: self,
            selector: #selector(timeoutReached),
            userInfo: nil,
            repeats: false
        )
    }
    
    @objc private func timeoutReached() {
        // Post notification to lock the app
        NotificationCenter.default.post(name: NSNotification.Name("LockAppDueToInactivity"), object: nil)
    }
}

// UIApplication extension to track user interaction
extension UIApplication {
    static func trackUserInteraction() {
        // Swizzle the sendEvent method to track user interaction
        let originalSelector = #selector(UIApplication.sendEvent(_:))
        let swizzledSelector = #selector(UIApplication.swizzledSendEvent(_:))
        
        guard let originalMethod = class_getInstanceMethod(UIApplication.self, originalSelector),
              let swizzledMethod = class_getInstanceMethod(UIApplication.self, swizzledSelector) else {
            return
        }
        
        method_exchangeImplementations(originalMethod, swizzledMethod)
    }
    
    @objc func swizzledSendEvent(_ event: UIEvent) {
        // Call original implementation
        self.swizzledSendEvent(event)
        
        // If it's a touch event, notify about user interaction
        if event.type == .touches {
            NotificationCenter.default.post(name: NSNotification.Name("UserDidInteract"), object: nil)
        }
    }
}
```

## User Experience

The authentication experience is designed to be seamless and user-friendly:

1. **Non-disruptive**: Authentication is only required during app launch or after background timeout
2. **Familiar Interface**: Uses system-provided authentication UI for consistency
3. **Fallback Options**: If biometrics fail, passcode is offered as an alternative
4. **Clear Feedback**: Descriptive error messages if authentication fails
5. **Configurable**: Users can customize security settings

## Security Considerations

IconInk's authentication model provides several security benefits:

### Device-Based Security

- Leverages the device's secure enclave for biometric data
- No passwords stored within the app
- Biometric data never leaves the device or is accessible to the app

### Defense-in-Depth

- Multiple authentication factors (biometrics and passcodes)
- Auto-lock when app is in background
- Configurable timeout for inactivity

### Privacy Protection

- No third-party authentication servers
- No account creation required
- No tracking or analytics for authentication

## Permissions and Requirements

To implement local authentication, the app requires:

1. **Privacy Usage Description**: The `NSFaceIDUsageDescription` key in Info.plist explains why the app uses Face ID
2. **Capability Configuration**: The app must have the "Face ID" entitlement enabled

```xml
<!-- In Info.plist -->
<key>NSFaceIDUsageDescription</key>
<string>IconInk uses Face ID to securely access client information and consent forms.</string>
```

## Best Practices

### For Users

- Enable device biometrics for the most secure experience
- Configure appropriate timeout settings based on usage context
- Ensure device has a strong passcode as fallback authentication

### For Developers

- Always provide a fallback to device passcode
- Use `LAContext.evaluatePolicy(.deviceOwnerAuthentication, ...)` instead of `.deviceOwnerAuthenticationWithBiometrics` to automatically handle fallback
- Handle all potential authentication errors gracefully
- Reset authentication state when the app enters the background

## Limitations

- **Device Dependency**: Requires modern iOS devices with biometric capabilities for best experience
- **Shared Devices**: No support for multiple users on the same device (iOS limitation)
- **Accessibility**: Some users with disabilities may have difficulty with biometric authentication

## Future Enhancements

- **Per-feature authentication**: Optional extra authentication for sensitive operations
- **Audit logging**: Record authentication attempts for security monitoring
- **Authentication strength settings**: Allow configuring stricter authentication for high-security environments 