# 🚀 Installation Guide

This comprehensive installation guide will help you set up Contact Manager on your preferred platform. Choose the installation method that best suits your needs.

---

## 🌐 Web Application (Recommended for beginners)

### Direct Access
The easiest way to use Contact Manager is through your web browser:

1. **Visit the application**: [Contact Manager Web App](https://your-app-url.netlify.app)
2. **Allow permissions**: Grant necessary permissions for file access
3. **Install as PWA**: Click "Install" when prompted for app-like experience
4. **Start using**: No additional setup required!

### Benefits of Web Version
- ✅ **No installation required**
- ✅ **Automatic updates**
- ✅ **Works on any device with a browser** 
- ✅ **Full offline functionality**
- ✅ **Progressive Web App (PWA) capabilities**

---

## 💻 Local Development Setup

### Prerequisites

Before installing for development, ensure you have:

#### Required Software
- **Node.js** (v18.0.0 or higher) - [Download here](https://nodejs.org/)
- **npm** (comes with Node.js) or **yarn**
- **Git** - [Download here](https://git-scm.com/)

#### Optional (for mobile development)
- **Android Studio** - [Download here](https://developer.android.com/studio)
- **Xcode** (macOS only) - Available on Mac App Store
- **Java Development Kit (JDK 11 or higher)**

### Step 1: Clone the Repository

```bash
# Clone the repository
git clone https://github.com/Mrtracker-new/Contact-manager.git

# Navigate to the project directory
cd contact-manager
```

### Step 2: Install Dependencies

```bash
# Using npm
npm install

# Or using yarn
yarn install
```

This will install all necessary dependencies including:
- React and TypeScript
- Tailwind CSS
- Capacitor for mobile development
- Dexie.js for database operations
- All other required packages

### Step 3: Start Development Server

```bash
# Start the development server
npm run dev

# Or with yarn
yarn dev
```

The application will be available at:
- **Local**: `http://localhost:5173`
- **Network**: `http://[your-ip]:5173` (for testing on other devices)

### Step 4: Build for Production

```bash
# Create production build
npm run build

# Preview production build
npm run preview
```

---

## 📱 Mobile Installation

### Android APK Installation

#### Option 1: Download Pre-built APK (Recommended)
1. **Download APK**: Get the latest APK from [Releases](https://github.com/Mrtracker-new/Contact-manager/releases)
2. **Enable Unknown Sources**: 
   - Go to Settings → Security → Unknown Sources
   - Toggle ON to allow APK installations
3. **Install APK**: 
   - Open the downloaded APK file
   - Follow installation prompts
   - Grant necessary permissions

#### Option 2: Build APK Yourself

**Prerequisites:**
- Android Studio installed
- Android SDK configured
- Java Development Kit (JDK 11+)

**Build Steps:**
```bash
# 1. Build the web app
npm run build

# 2. Sync with Capacitor
npx cap sync android

# 3. Open in Android Studio
npx cap open android
```

In Android Studio:
1. **Build the project**: Build → Make Project
2. **Generate APK**: Build → Build Bundle(s)/APK(s) → Build APK(s)
3. **Install on device**: Connect device and click "Run"

### iOS Installation

#### Option 1: TestFlight (When Available)
- Download via TestFlight invitation
- No developer account required
- Automatic updates

#### Option 2: Build from Source (Requires macOS)

**Prerequisites:**
- macOS computer
- Xcode 14.0 or later
- Apple Developer Account (for device installation)

**Build Steps:**
```bash
# 1. Build the web app
npm run build

# 2. Sync with Capacitor
npx cap sync ios

# 3. Open in Xcode
npx cap open ios
```

In Xcode:
1. **Configure signing**: Select your development team
2. **Set deployment target**: iOS 13.0 or later
3. **Connect device**: Use USB cable
4. **Build and run**: Click the play button

---

## 🖥️ Desktop Installation

### Electron App (Coming Soon)

Desktop versions using Electron are planned for future releases.

### Web App as Desktop App

You can install the web version as a desktop app:

#### Chrome/Edge
1. Open the web app in Chrome or Edge
2. Click the **install icon** in the address bar
3. Click **"Install"** in the popup
4. The app will be added to your applications

#### Firefox
1. Visit the web app
2. Click the **menu button** (three lines)
3. Select **"Install this site as an app"**
4. Follow the installation prompts

### Benefits of Desktop PWA
- ✅ **Native app experience**
- ✅ **Offline functionality**
- ✅ **System integration**
- ✅ **Automatic updates**

---

## 🔧 Platform-Specific Setup

### Windows Setup

#### Prerequisites Installation
```powershell
# Install Node.js using Chocolatey (optional)
choco install nodejs

# Install Git
choco install git

# Verify installation
node --version
npm --version
git --version
```

#### Android Development on Windows
1. **Install Android Studio**
2. **Set environment variables**:
   ```
   ANDROID_HOME=C:\Users\[username]\AppData\Local\Android\Sdk
   JAVA_HOME=C:\Program Files\Java\jdk-11.0.x
   ```
3. **Add to PATH**:
   ```
   %ANDROID_HOME%\platform-tools
   %ANDROID_HOME%\tools
   %JAVA_HOME%\bin
   ```

### macOS Setup

#### Prerequisites Installation
```bash
# Install Homebrew (if not already installed)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Node.js
brew install node

# Install Git
brew install git

# Verify installation
node --version
npm --version
git --version
```

#### iOS Development Setup
1. **Install Xcode**: From Mac App Store
2. **Install Xcode Command Line Tools**:
   ```bash
   xcode-select --install
   ```
3. **Accept Xcode license**:
   ```bash
   sudo xcodebuild -license accept
   ```

### Linux Setup

#### Ubuntu/Debian
```bash
# Update package list
sudo apt update

# Install Node.js and npm
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Install Git
sudo apt install git

# Verify installation
node --version
npm --version
git --version
```

#### Android Development on Linux
1. **Install Android Studio**:
   ```bash
   # Download from https://developer.android.com/studio
   # Extract and run studio.sh
   ```
2. **Set environment variables** in `~/.bashrc`:
   ```bash
   export ANDROID_HOME=$HOME/Android/Sdk
   export PATH=$PATH:$ANDROID_HOME/platform-tools
   export PATH=$PATH:$ANDROID_HOME/tools
   ```

---

## 📊 System Requirements

### Minimum Requirements

#### Web Application
- **Browser**: Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- **RAM**: 2GB
- **Storage**: 100MB for app cache
- **Internet**: Only for initial load (works offline after)

#### Mobile Application
- **Android**: Android 7.0 (API level 24) or higher
- **iOS**: iOS 13.0 or higher
- **RAM**: 3GB recommended
- **Storage**: 200MB for app + user data

#### Development Environment
- **RAM**: 8GB minimum, 16GB recommended
- **Storage**: 5GB free space
- **CPU**: Multi-core processor recommended
- **Internet**: Required for downloading dependencies

### Recommended Specifications

#### For Best Performance
- **RAM**: 16GB or more
- **Storage**: SSD with 10GB+ free space
- **CPU**: Modern multi-core processor (Intel i5/AMD Ryzen 5 or better)
- **Display**: 1920x1080 or higher resolution

---

## 🛡️ Security Considerations

### Development Environment
- **Keep dependencies updated**: Run `npm audit` regularly
- **Use secure connections**: Always use HTTPS in production
- **Environment variables**: Store sensitive data in `.env` files
- **Code signing**: Use proper certificates for mobile apps

### Production Deployment
- **HTTPS only**: Never deploy without SSL/TLS
- **Content Security Policy**: Implement proper CSP headers
- **Backup encryption**: Always encrypt production backups
- **Access controls**: Implement proper file permissions

---

## 🔄 Update and Maintenance

### Keeping Your Installation Updated

#### Web Version
- **Automatic updates**: Updates happen automatically
- **Manual refresh**: Force refresh if updates seem delayed
- **Clear cache**: Clear browser cache if experiencing issues

#### Development Environment
```bash
# Update dependencies
npm update

# Check for outdated packages
npm outdated

# Update to latest versions
npm install package-name@latest
```

#### Mobile Apps
- **Play Store/App Store**: Updates via app stores (when available)
- **Manual updates**: Download new APK for Android
- **Development builds**: Rebuild and reinstall

### Maintenance Tasks
- **Regular backups**: Export your data regularly
- **Dependency updates**: Keep packages updated
- **Security patches**: Apply security updates promptly
- **Performance monitoring**: Monitor app performance

---

## ❓ Troubleshooting Installation

### Common Issues and Solutions

#### Node.js/npm Issues
```bash
# Clear npm cache
npm cache clean --force

# Delete node_modules and reinstall
rm -rf node_modules package-lock.json
npm install

# Use different Node version
nvm install 18
nvm use 18
```

#### Permission Issues (macOS/Linux)
```bash
# Fix npm permissions
sudo chown -R $(whoami) ~/.npm
sudo chown -R $(whoami) /usr/local/lib/node_modules

# Alternative: use nvm instead of system Node.js
```

#### Android Build Issues
- **Java version**: Ensure JDK 11 is installed and set in JAVA_HOME
- **Android SDK**: Verify Android SDK is properly installed
- **Gradle daemon**: Stop gradle daemon: `./gradlew --stop`
- **Clean build**: Run `./gradlew clean` in android folder

#### iOS Build Issues
- **Xcode version**: Ensure latest Xcode is installed
- **Provisioning profiles**: Check signing certificates
- **Simulator issues**: Reset iOS Simulator if needed
- **CocoaPods**: Run `pod install` in ios folder if needed

### Getting Help

If you encounter issues not covered here:

1. **Check existing issues**: [GitHub Issues](https://github.com/Mrtracker-new/Contact-manager/issues)
2. **Create new issue**: Provide detailed error messages and system info
3. **Contact support**: rolanlobo901@gmail.com
4. **Community help**: [GitHub Discussions](https://github.com/Mrtracker-new/Contact-manager/discussions)

---

## 🎯 Next Steps

After successful installation:

1. **Read the [User Guide](User-Guide)**: Learn how to use all features
2. **Configure settings**: Set up themes, backup preferences, etc.
3. **Import existing data**: Transfer contacts from other apps
4. **Explore features**: Try attachments, tags, notes, and search
5. **Create backups**: Set up regular backup routine

---

## 📞 Support

Need help with installation?

- **📧 Email**: rolanlobo901@gmail.com
- **🐛 Issues**: [GitHub Issues](https://github.com/Mrtracker-new/Contact-manager/issues)
- **💬 Discussions**: [GitHub Discussions](https://github.com/Mrtracker-new/Contact-manager/discussions)
- **📖 Documentation**: Browse other wiki pages

---

**[← Back to Home](Home)** | **[User Guide →](User-Guide)** | **[Developer Guide →](Developer-Guide)**
