# KING MOTION rebrand

The supplied app logo has been installed and the visible product name has been
changed from AbsentMotion to KING MOTION.

## Assets

- `king-motion-logo.png`: source logo
- `king-motion-rebrand.patch`: application source and asset changes

## Changed areas

- Android app label
- Android adaptive launcher foreground
- Desktop window titles
- Desktop package name
- iOS display name
- iOS document descriptions
- Windows product metadata
- English and localized Android UI strings
- README and project documentation branding

## Integration note

Internal Kotlin, Java, MIME, native library, and Android application package
identifiers remain unchanged to avoid breaking the existing native bridge.
Renaming those identifiers is a separate migration and should include:

1. Android namespace and application ID
2. Kotlin/Swift package namespaces
3. Native JNI symbol names
4. iOS/macOS/Windows bundle identifiers
5. Existing project and media file associations
