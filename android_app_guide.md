# Creating Android App from Your Diary

## Method 1: Cordova (Recommended for Beginners)

### Step 1: Install Prerequisites

#### On Ubuntu:
```bash
# Install Node.js and npm
sudo apt update
sudo apt install nodejs npm -y

# Install Java Development Kit
sudo apt install openjdk-17-jdk -y

# Install Android SDK via Android Studio
# Download from: https://developer.android.com/studio
```

#### Install Cordova:
```bash
sudo npm install -g cordova
```

### Step 2: Set Up Android SDK

#### Install Android Studio
1. Download from https://developer.android.com/studio
2. Install and open Android Studio
3. Go to Tools → SDK Manager
4. Install:
   - Android SDK Platform 33 (or latest)
   - Android SDK Build-Tools
   - Android SDK Command-line Tools
   - Android Emulator

#### Set Environment Variables
Add to `~/.bashrc`:

```bash
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/tools
export PATH=$PATH:$ANDROID_HOME/tools/bin
export PATH=$PATH:$ANDROID_HOME/platform-tools
export PATH=$PATH:$ANDROID_HOME/emulator
```

Apply changes:
```bash
source ~/.bashrc
```

### Step 3: Create Cordova Project
```bash
# Create new project
cordova create MyDiary com.mydiary.app MyDiary
cd MyDiary

# Copy your HTML file
cp /path/to/index.html www/index.html

# Add Android platform
cordova platform add android
```

### Step 4: Configure App

#### Edit `config.xml`:
```xml
<?xml version='1.0' encoding='utf-8'?>
<widget id="com.mydiary.app" version="1.0.0" xmlns="http://www.w3.org/ns/widgets">
    <name>Private Diary</name>
    <description>Personal diary with GitHub backend</description>
    <author email="you@example.com" href="https://example.com">Your Name</author>
    
    <content src="index.html" />
    
    <preference name="Orientation" value="default" />
    <preference name="android-minSdkVersion" value="24" />
    <preference name="android-targetSdkVersion" value="33" />
    
    <platform name="android">
        <icon density="ldpi" src="res/icon/android/ldpi.png" />
        <icon density="mdpi" src="res/icon/android/mdpi.png" />
        <icon density="hdpi" src="res/icon/android/hdpi.png" />
        <icon density="xhdpi" src="res/icon/android/xhdpi.png" />
        <icon density="xxhdpi" src="res/icon/android/xxhdpi.png" />
        <icon density="xxxhdpi" src="res/icon/android/xxxhdpi.png" />
        
        <allow-intent href="market:*" />
    </platform>
    
    <access origin="*" />
    <allow-intent href="http://*/*" />
    <allow-intent href="https://*/*" />
</widget>
```

### Step 5: Build the App

#### Debug Build (for testing):
```bash
cordova build android
```

#### Release Build (for distribution):
```bash
cordova build android --release
```

### Step 6: Run on Device/Emulator

#### On Connected Device:
```bash
# Enable USB debugging on your Android phone
# Connect via USB
cordova run android
```

#### On Emulator:
```bash
# Start emulator from Android Studio or:
emulator -avd Pixel_5_API_33

# Run app
cordova run android --emulator
```

### Step 7: Sign APK for Release

#### Generate Keystore:
```bash
keytool -genkey -v -keystore my-release-key.keystore \
  -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000
```

#### Sign the APK:
```bash
jarsigner -verbose -sigalg SHA256withRSA -digestalg SHA-256 \
  -keystore my-release-key.keystore \
  platforms/android/app/build/outputs/apk/release/app-release-unsigned.apk \
  my-key-alias
```

#### Optimize APK:
```bash
zipalign -v 4 \
  platforms/android/app/build/outputs/apk/release/app-release-unsigned.apk \
  MyDiary.apk
```

Your signed APK is ready: `MyDiary.apk`

---

## Method 2: Capacitor (Modern Alternative)

### Step 1: Install Capacitor
```bash
npm install @capacitor/core @capacitor/cli
npx cap init
```

### Step 2: Add Android Platform
```bash
npm install @capacitor/android
npx cap add android
```

### Step 3: Copy Web Assets
```bash
# Copy your index.html to a www folder
mkdir www
cp index.html www/

# Sync to Android
npx cap sync
```

### Step 4: Open in Android Studio
```bash
npx cap open android
```

### Step 5: Build in Android Studio
- Click Build → Build Bundle(s) / APK(s) → Build APK(s)
- APK will be in `android/app/build/outputs/apk/`

---

## Method 3: WebView App (Custom Native)

If you want more control, create a simple WebView app:

### Create Android Project in Android Studio

#### MainActivity.java:
```java
package com.mydiary.app;

import android.app.Activity;
import android.os.Bundle;
import android.webkit.WebView;
import android.webkit.WebSettings;

public class MainActivity extends Activity {
    private WebView webView;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        
        webView = new WebView(this);
        setContentView(webView);
        
        WebSettings settings = webView.getSettings();
        settings.setJavaScriptEnabled(true);
        settings.setDomStorageEnabled(true);
        settings.setAllowFileAccess(true);
        
        webView.loadUrl("file:///android_asset/index.html");
    }
}
```

#### Put index.html in:
```
app/src/main/assets/index.html
```

---

## Quick Setup Script (Ubuntu)

Save as `setup-android.sh`:

```bash
#!/bin/bash

echo "Setting up Android app..."

# Install Cordova
sudo npm install -g cordova

# Create project
cordova create MyDiary com.mydiary.app MyDiary
cd MyDiary

# Copy HTML file
echo "Please copy your index.html to www/ folder"
echo "Then run: cordova platform add android"
echo "Then run: cordova build android"
```

---

## Testing on Real Device

### Enable Developer Options:
1. Go to Settings → About Phone
2. Tap "Build Number" 7 times
3. Go back to Settings → Developer Options
4. Enable "USB Debugging"

### Connect and Test:
```bash
# Check if device is connected
adb devices

# Install APK
adb install platforms/android/app/build/outputs/apk/debug/app-debug.apk

# View logs
adb logcat | grep "MyDiary"
```

---

## Troubleshooting

### Issue: "ANDROID_HOME not set"
```bash
export ANDROID_HOME=$HOME/Android/Sdk
```

### Issue: "Gradle build failed"
```bash
cd platforms/android
./gradlew clean
cd ../..
cordova build android
```

### Issue: "SDK not found"
- Open Android Studio
- Install required SDK components via SDK Manager

### Issue: App crashes on launch
```bash
# Check logs
adb logcat | grep "chromium"
```

---

## File Structure
```
MyDiary/
├── www/
│   └── index.html          # Your diary app
├── platforms/
│   └── android/           # Android build files
├── config.xml             # App configuration
└── package.json           # Project info
```

---

## Build Commands Reference

```bash
# Add Android platform
cordova platform add android

# Build debug APK
cordova build android

# Build release APK
cordova build android --release

# Run on device
cordova run android

# Run on emulator
cordova run android --emulator

# Clean build
cordova clean android
```

---

## APK Location

Debug APK:
```
platforms/android/app/build/outputs/apk/debug/app-debug.apk
```

Release APK:
```
platforms/android/app/build/outputs/apk/release/app-release-unsigned.apk
```

---

Your Android app is ready! 🎉📱

Transfer the APK to your phone and install it!
