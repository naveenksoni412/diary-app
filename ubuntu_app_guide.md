# Creating Ubuntu Desktop App from Your Diary

## Method 1: Electron (Recommended)

### Step 1: Install Prerequisites
```bash
# Install Node.js and npm
sudo apt update
sudo apt install nodejs npm -y

# Verify installation
node --version
npm --version
```

### Step 2: Create Project Structure
```bash
# Create project folder
mkdir private-diary-app
cd private-diary-app

# Copy your HTML file
# (Copy index.html to this folder)
```

### Step 3: Create package.json
Create a file named `package.json`:

```json
{
  "name": "private-diary",
  "version": "1.0.0",
  "description": "Private Diary with GitHub Backend",
  "main": "main.js",
  "scripts": {
    "start": "electron .",
    "build": "electron-builder",
    "build-deb": "electron-builder --linux deb",
    "build-appimage": "electron-builder --linux AppImage"
  },
  "keywords": ["diary", "journal", "github"],
  "author": "Your Name",
  "license": "MIT",
  "devDependencies": {
    "electron": "^27.0.0",
    "electron-builder": "^24.6.4"
  },
  "build": {
    "appId": "com.privatdiary.app",
    "productName": "Private Diary",
    "linux": {
      "target": ["deb", "AppImage"],
      "category": "Office",
      "icon": "icon.png"
    },
    "files": [
      "index.html",
      "main.js",
      "icon.png"
    ]
  }
}
```

### Step 4: Create main.js (Electron Entry Point)
Create a file named `main.js`:

```javascript
const { app, BrowserWindow } = require('electron');
const path = require('path');

function createWindow() {
  const win = new BrowserWindow({
    width: 1200,
    height: 800,
    webPreferences: {
      nodeIntegration: false,
      contextIsolation: true
    },
    icon: path.join(__dirname, 'icon.png')
  });

  win.loadFile('index.html');
  
  // Uncomment to open DevTools
  // win.webContents.openDevTools();
}

app.whenReady().then(createWindow);

app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') {
    app.quit();
  }
});

app.on('activate', () => {
  if (BrowserWindow.getAllWindows().length === 0) {
    createWindow();
  }
});
```

### Step 5: Create Icon (Optional)
```bash
# Download or create a 512x512 PNG icon and name it icon.png
# Or use a simple placeholder
```

### Step 6: Install Dependencies
```bash
npm install
```

### Step 7: Run the App
```bash
npm start
```

### Step 8: Build Distributable Package

#### Build .deb package (for Ubuntu/Debian)
```bash
npm run build-deb
```

#### Build AppImage (universal Linux)
```bash
npm run build-appimage
```

Your built apps will be in the `dist` folder!

### Step 9: Install the .deb Package
```bash
sudo dpkg -i dist/private-diary_1.0.0_amd64.deb
```

Or double-click the AppImage to run it directly.

---

## Method 2: NW.js (Alternative)

### Step 1: Install NW.js
```bash
npm install -g nw
```

### Step 2: Create package.json
```json
{
  "name": "private-diary",
  "main": "index.html",
  "window": {
    "title": "Private Diary",
    "width": 1200,
    "height": 800,
    "icon": "icon.png"
  }
}
```

### Step 3: Run
```bash
nw .
```

---

## Method 3: Simple Wrapper Script (Quickest)

### Create a launcher script
Create `diary.sh`:

```bash
#!/bin/bash
xdg-open "file://$(pwd)/index.html"
```

Make it executable:
```bash
chmod +x diary.sh
```

Run:
```bash
./diary.sh
```

### Create Desktop Entry
Create `~/.local/share/applications/private-diary.desktop`:

```desktop
[Desktop Entry]
Name=Private Diary
Comment=Personal diary with GitHub backend
Exec=/path/to/your/diary.sh
Icon=/path/to/icon.png
Terminal=false
Type=Application
Categories=Office;
```

---

## Troubleshooting

### Issue: "electron: command not found"
```bash
sudo npm install -g electron
```

### Issue: Build fails
```bash
# Install build dependencies
sudo apt install build-essential
npm install --save-dev electron-builder
```

### Issue: Permission denied
```bash
chmod +x main.js
chmod +x diary.sh
```

---

## File Structure Summary
```
private-diary-app/
├── index.html          # Your diary app
├── main.js            # Electron entry point
├── package.json       # Project config
├── icon.png          # App icon (optional)
└── dist/             # Built apps (after build)
```

---

## Quick Commands Reference

```bash
# Run in development
npm start

# Build .deb package
npm run build-deb

# Build AppImage
npm run build-appimage

# Install built package
sudo dpkg -i dist/*.deb

# Remove installed app
sudo apt remove private-diary
```

---

Your Ubuntu app is ready! 🎉