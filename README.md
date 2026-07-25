# GitHub Private Diary

A beautiful, secure private diary application that stores all your entries in your private GitHub repository.

## Features

- 🔒 **Password Protected** - Secure access with hardcoded password
- 📝 **Rich Markdown Editor** - Full markdown support with live preview
- 🖼️ **Image Support** - Upload and embed images in your entries
- 🔍 **Full-Text Search** - Search across all your diary entries
- 📅 **Date-Based Navigation** - Entries organized by date
- 🔄 **GitHub Sync** - All data stored in your private GitHub repo
- 💾 **Offline-First** - Works offline once loaded
- 🎨 **Beautiful UI** - Clean, diary-like interface

## Quick Start

### 1. Setup GitHub Repository

1. Create a private GitHub repository for your diary
2. Generate a Personal Access Token:
   - Go to https://github.com/settings/tokens
   - Click "Generate new token (classic)"
   - Give it a name like "Diary App"
   - Select scope: `repo` (Full control of private repositories)
   - Click "Generate token"
   - **Copy and save the token** (you won't see it again!)

### 2. Run the Application

#### **For Web Browser:**
```bash
# Simply open index.html in any modern browser
# Or use a local server:
python3 -m http.server 8000
# Then visit: http://localhost:8000
```

#### **For Ubuntu Desktop (Electron):**
```bash
# Install Node.js if not already installed
sudo apt install nodejs npm

# Install Electron
npm install -g electron

# Create package.json (see below)
# Then run:
electron .
```

#### **For Android (Cordova):**
```bash
download android studio
run studio.sh
put index.html in www
run the following commands
# Install Cordova
npm install -g cordova

# Create Cordova project
cordova create NKES_Diary com.nkes.diary NKES_Diary
cd NKES_Diary

# Copy index.html to www/ folder
cp ../index.html www/

# Add Android platform
cordova platform add android

example for so far:
naveenksoni411@naveenksoni411:~/HailTheAlmighty/nkes-diary/JourneyOfGrace/app$ cordova create NKES_Diary com.nkes.diary NKES_Diary
Creating a new cordova project.
naveenksoni411@naveenksoni411:~/HailTheAlmighty/nkes-diary/JourneyOfGrace/app$ ls
index.html  main.js  NKES_Diary  NKES_Diary_ref_for_apk  package.json  README.md  resources  www
naveenksoni411@naveenksoni411:~/HailTheAlmighty/nkes-diary/JourneyOfGrace/app$ cp -R resources/ www/ NKES_Diary_ref_for_apk/* NKES_Diary
naveenksoni411@naveenksoni411:~/HailTheAlmighty/nkes-diary/JourneyOfGrace/app$ cd NKES_Diary
naveenksoni411@naveenksoni411:~/HailTheAlmighty/nkes-diary/JourneyOfGrace/app/NKES_Diary$ ls
config.xml  package.json  resources  www
naveenksoni411@naveenksoni411:~/HailTheAlmighty/nkes-diary/JourneyOfGrace/app/NKES_Diary$ cordova platform add android
Using cordova-fetch for cordova-android@^14.0.1
Adding android project...
Creating Cordova project for the Android platform:
	Path: platforms/android
	Package: com.nkes.diary
	Name: NKES_Diary
	Activity: MainActivity
	Android Target SDK: android-35
	Android Compile SDK: 35
Subproject Path: CordovaLib
Subproject Path: app
Android project created with cordova-android@14.0.1
naveenksoni411@naveenksoni411:~/HailTheAlmighty/nkes-diary/JourneyOfGrace/app/NKES_Diary$ 



... and then:


# if some errors with cordova commands, then take reference from NKES_Diary_ref_for_apk folder for correct package.json and config file.
# and make sure android studio commands above are followed.

# Build
cordova build android

# Run on device
cordova run android
```

### 3. First-Time Configuration

1. **Open the app** - You'll see a password screen
2. **Enter password**: `...` (default - change in code!)
3. **Configure GitHub**:
   - GitHub Token: Your personal access token
   - Repository Owner: Your GitHub username
   - Repository Name: Your diary repo name
   - Branch: `main` (or your default branch)
   - Entries Path: Leave empty if entries are in root, or specify folder like `entries/`

4. **Click Sync** - Your existing entries will load!

## Changing the Password

Edit `index.html` and find this line near the top:
```javascript
const MASTER_PASSWORD = ''; // CHANGE THIS!
```



Then run:
```bash
npm install
npm start
```

## Usage Tips

### Creating New Entries
- Click "New Entry" button
- Entries are automatically named with today's date
- Use the markdown toolbar for formatting

### Markdown Support
- **Bold**: `**text**` or click B button
- *Italic*: `*text*` or click I button
- Headings: `# Heading` or click H button
- Images: `![alt](url)` or click image button
- Links: `[text](url)` or click link button

### Image Uploads
Images in your GitHub repo will work automatically. Use relative or absolute paths:
```markdown
![My Image](./images/photo.jpg)
![From GitHub](https://raw.githubusercontent.com/user/repo/main/images/photo.jpg)
```

### Search
- Type keywords in search box
- Searches both filename and content
- Press Enter or click search button

### Sync
- Click "Sync" button to pull latest changes
- All saves automatically push to GitHub
- Uses proper git operations (not timestamps)

## Security Notes

- Password is hardcoded (client-side only)
- GitHub token is stored in browser localStorage
- For production use, consider:
  - Using environment variables for passwords
  - Implementing proper authentication
  - Encrypting sensitive data

## Troubleshooting

### "GitHub API error"
- Check your token has `repo` scope
- Verify repository owner and name
- Ensure repository exists and is accessible

### "Sync failed"
- Check internet connection
- Verify GitHub token hasn't expired
- Check branch name is correct

### Editor not loading
- Ensure SimpleMDE CDN is accessible
- Check browser console for errors
- Try clearing browser cache

### Images not showing
- Verify image paths are correct
- For GitHub images, ensure they're in the repo
- Check image URLs are accessible

## Building for Production

### Ubuntu Snap Package
```bash
# Install electron-builder
npm install -g electron-builder

# Build
electron-builder --linux snap
```

### Android APK
```bash
# Build release APK
cordova build android --release

# Sign the APK (generate keystore first)
jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 \
  -keystore my-release-key.keystore \
  platforms/android/app/build/outputs/apk/release/app-release-unsigned.apk \
  alias_name
```

## License

MIT License - Feel free to use and modify!

## Support

For issues or questions, check:
- GitHub API docs: https://docs.github.com/en/rest
- SimpleMDE docs: https://simplemde.com/
- Electron docs: https://www.electronjs.org/
- Cordova docs: https://cordova.apache.org/

## Privacy

- All data stored in YOUR private GitHub repository
- No external services or analytics
- No data leaves your control
- Password never transmitted (client-side only)

---

**Happy Journaling! 📔✨**
