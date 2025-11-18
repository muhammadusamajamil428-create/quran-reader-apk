# Quran Reader App - Android APK

Convert your Quran Reader web app (Lovable.dev) to an Android APK using Website-to-APK.

## About This Project

This repository contains the configuration and build files to convert the **Quran Reader** web application (built on Lovable.dev) into a native Android APK file.

**App URL**: https://light-quran-read.lovable.app

## Features

✅ Read the Noble Quran with beautiful interface
✅ Full Arabic text with English translations  
✅ Browse all 114 Surahs (Chapters)
✅ Smooth navigation and responsive design
✅ Offline capable (once cached by the system)
✅ Works on all Android devices (API 24+)

## Files in This Repository

- **webapk.conf** - Configuration file for Website-to-APK tool
- **README.md** - This file with instructions
- **icon.png** - (Optional) App icon for Android Play Store

## How to Build the APK

### Prerequisites

1. **Git** - For cloning the repository
2. **Java 17** - Website-to-APK will download this automatically if needed
3. **Website-to-APK Tool** - Clone from https://github.com/Jipok/website-to-apk

### Step-by-Step Instructions

#### 1. Clone Website-to-APK Repository

```bash
git clone https://github.com/Jipok/website-to-apk
cd website-to-apk
```

#### 2. Copy Configuration File

Copy the `webapk.conf` file from this repository into the website-to-apk directory:

```bash
cp ../quran-reader-apk/webapk.conf .
```

#### 3. Generate Signing Key (One-time)

Generate a keystore for signing your APK (only needs to be done once):

```bash
./make.sh keygen
```

#### 4. Build the APK

```bash
./make.sh build webapk.conf
```

The build process will:
- Download necessary Android SDK tools (if not present)
- Download Java 17 (if needed)
- Configure the app based on webapk.conf
- Build and sign the APK
- Output the final APK file

#### 5. Find Your APK

The generated APK file will be in the current directory:
- **Filename**: `com.quranreader.webtoapk.apk` or similar
- **Size**: Typically 50-80 MB

## Installation

### Option 1: Direct Installation (Recommended)

1. Transfer the APK file to your Android phone
2. On your phone, enable "Unknown Sources" in Settings > Security
3. Open the APK file with your file manager
4. Tap "Install"
5. Launch the app from your home screen

### Option 2: Using Android Debug Bridge (ADB)

```bash
adb install com.quranreader.webtoapk.apk
```

### Option 3: Upload to Google Play Store

To publish on Google Play Store:

1. Create a Google Play Developer account ($25 one-time)
2. Sign the APK with your release key
3. Upload to Google Play Console
4. Fill in store listing details
5. Submit for review

## Configuration Options

Edit `webapk.conf` to customize:

| Option | Description |
|--------|-------------|
| `id` | Application ID (becomes com.ID.webtoapk) |
| `name` | App display name |
| `mainURL` | The website URL to wrap |
| `icon` | Path to app icon (PNG) |
| `requireDoubleBackToExit` | Require 2 back presses to exit |
| `enableExternalLinks` | Allow opening external links |
| `forceLandscapeMode` | Lock to landscape orientation |
| `geolocationEnabled` | Allow location access |

See [Website-to-APK docs](https://github.com/Jipok/website-to-apk) for more options.

## Troubleshooting

### "Java not found"
- Run: `./make.sh get_java` to download Java 17

### "Build failed"
- Ensure you have at least 2GB free disk space
- Check internet connection for downloading SDK tools
- Try: `./make.sh clean` then rebuild

### "APK won't install"
- Ensure unknown sources are enabled
- Check Android version (minimum: Android 7.0)
- Try: `adb install -r apkfile.apk` to replace existing

## Support & Resources

- **Website-to-APK GitHub**: https://github.com/Jipok/website-to-apk
- **Quran Reader App**: https://light-quran-read.lovable.app
- **Android Documentation**: https://developer.android.com/

## License

This APK wrapper uses the MIT license (Website-to-APK).
The Quran Reader app follows its own license terms.

## Contact & Updates

For questions or updates, visit the original repositories.

---

**Last Updated**: November 2025
**APK Target Android Version**: 7.0 and above
