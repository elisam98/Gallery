# SafeTelecom Gallery - Release Build Information

## APK Details
- **File**: `app/build/outputs/apk/foss/release/gallery-14-foss-release.apk`
- **Size**: 42MB
- **Version**: 14
- **Package**: org.fossify.gallery

## Signing Certificate
- **Organization**: SafeTelecom
- **Location**: New York City, NY, US
- **Email**: support@safetelecom.net
- **Certificate DN**: CN=SafeTelecom Gallery, OU=Mobile Development, O=SafeTelecom, L=New York City, ST=NY, C=US
- **Certificate SHA-256**: 861c321a41dee0d22aa64fae19d1b9d55d427992ea10ca41fb32413746ec2007
- **Key Algorithm**: RSA 2048-bit
- **Validity**: 10,000 days

## Build Features
✅ Signed with SafeTelecom certificate
✅ Zipaligned for optimal performance
✅ ProGuard/R8 minification enabled
✅ Release optimizations applied
✅ All video functionality removed

## Installation
```bash
# Install on connected device
adb install app/build/outputs/apk/foss/release/gallery-14-foss-release.apk

# Or using the WSL wrapper
./adb-wsl.sh install app/build/outputs/apk/foss/release/gallery-14-foss-release.apk
```

## Security Notes
- Keystore file: `~/safetelecom-gallery-release.jks`
- Configuration: `keystore.properties` (excluded from git)
- Keep keystore and passwords secure - required for future updates!

## Modifications Summary
This is a fork of Fossify Gallery with all video playback functionality removed:
- No video file detection or display
- No video player components
- No video settings or controls
- Pure image gallery/editor functionality only

Built on: $(date)