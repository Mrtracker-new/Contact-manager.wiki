# 📱 Contact Manager Wiki

Welcome to the **Contact Manager** Wiki! This comprehensive guide will help you understand, install, use, and contribute to the Contact Manager project.

![Contact Manager Banner](https://img.shields.io/badge/Contact%20Manager-v2.0.0-blue?style=for-the-badge&logo=contacts&logoColor=white)

## 🌟 Quick Navigation

| Section | Description |
|---------|-------------|
| [🚀 Getting Started](#-getting-started) | Installation and setup guide |
| [📖 User Guide](#-user-guide) | How to use the application |
| [🔧 Developer Guide](#-developer-guide) | Development and technical details |
| [📱 Platform Guides](#-platform-guides) | Platform-specific instructions |
| [🛠️ API Reference](#-api-reference) | Technical API documentation |
| [❓ FAQ](#-faq) | Frequently asked questions |
| [🐛 Troubleshooting](#-troubleshooting) | Common issues and solutions |

---

## 📖 What is Contact Manager?

**Contact Manager** is a modern, privacy-focused contact management application that helps you organize and manage your personal and professional contacts with ease. Built with React, TypeScript, and Capacitor, it works seamlessly across web, mobile, and desktop platforms.

### 🎯 Key Features

- **🔒 Privacy-First**: All data stored locally, no external servers
- **📱 Cross-Platform**: Web, Android, iOS, and desktop support
- **🎨 Modern UI**: Clean, intuitive interface with dark/light themes
- **📸 Rich Profiles**: Photos, custom fields, tags, and attachments
- **🔍 Smart Search**: Fuzzy search with advanced filtering
- **📊 Export/Import**: Backup with encryption support
- **⚡ Fast Performance**: IndexedDB for lightning-fast operations

---

## 🚀 Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v18 or higher) - [Download here](https://nodejs.org/)
- **npm** or **yarn** package manager
- **Git** for version control
- **Android Studio** (for Android development)
- **Xcode** (for iOS development - macOS only)

### Installation Steps

#### 1. Clone the Repository

```bash
git clone https://github.com/Mrtracker-new/Contact-manager.git
cd contact-manager
```

#### 2. Install Dependencies

```bash
npm install
```

#### 3. Start Development Server

```bash
npm run dev
```

The application will be available at `http://localhost:5173`

#### 4. Build for Production

```bash
npm run build
```

### First Run Setup

1. **Open the application** in your browser
2. **Welcome screen** will guide you through initial setup
3. **Import existing contacts** (optional) or start fresh
4. **Configure settings** to your preference

---

## 📖 User Guide

### Creating Your First Contact

1. Click the **"+" floating action button** or navigate to **Add Contact**
2. Fill in the contact details:
   - **Name** (required)
   - **Email and Phone** (optional)
   - **Profile Picture** - upload or take a photo
   - **Custom fields** - add any additional information
   - **Tags** - organize with colorful labels
3. Click **Save** to create the contact

### Managing Contacts

#### Viewing Contacts
- **List View**: Browse all contacts in a scrollable list
- **Search**: Use the search bar for quick filtering
- **Favorites**: Star important contacts for quick access

#### Editing Contacts
- Click on any contact to view details
- Use the **Edit** button to modify information
- Changes are automatically saved

#### Adding Attachments
- Open a contact's detail page
- Scroll to the **Attachments** section
- Click **Add Attachment** to upload files
- Supported formats: PDF, images, documents

#### Notes and Links
- Add **personal notes** about the contact
- Save **important links** (websites, social profiles)
- Organize information with timestamps

### Search and Filtering

The search functionality supports:
- **Name matching**: Search by first or last name
- **Email search**: Find contacts by email address
- **Phone search**: Search by phone number
- **Tag filtering**: Filter by assigned tags
- **Fuzzy search**: Finds partial matches

### Export and Backup

#### Creating Backups
1. Go to **Settings** → **Backup & Data**
2. Choose backup format:
   - **JSON** (recommended) - includes all data
   - **Excel** - for spreadsheet compatibility
3. Select **encryption** option for security
4. Click **Export** and save the file

#### Importing Data
1. Go to **Settings** → **Backup & Data**
2. Click **Import Data**
3. Select your backup file (.json or .xlsx)
4. Enter password (if encrypted)
5. Confirm import - existing data will be merged

---

## 🔧 Developer Guide

### Project Structure

```
contact-manager/
├── src/
│   ├── components/     # Reusable UI components
│   ├── pages/         # Main application pages
│   ├── db/            # Database layer (Dexie)
│   ├── store/         # State management (Zustand)
│   ├── utils/         # Utility functions
│   ├── types/         # TypeScript definitions
│   └── services/      # Business logic services
├── android/           # Android-specific files
├── public/           # Static assets
└── dist/             # Build output
```

### Technology Stack

#### Frontend
- **React 18** with TypeScript
- **Tailwind CSS** for styling
- **Vite** for fast development and building
- **React Router** for navigation

#### State Management
- **Zustand** for global state
- **React Hooks** for local state

#### Database
- **Dexie.js** (IndexedDB wrapper)
- **Local storage** for settings

#### Cross-Platform
- **Capacitor** for mobile apps
- **PWA** capabilities for web

### Development Workflow

#### Setting up Development Environment

1. **Clone and install** (see Getting Started)
2. **Configure your IDE** with TypeScript support
3. **Install browser extensions**:
   - React Developer Tools
   - Redux DevTools (for Zustand)

#### Running Tests

```bash
npm run test
```

#### Code Style and Linting

```bash
# Check code style
npm run lint

# Auto-fix issues
npm run lint --fix
```

#### Building for Different Platforms

##### Web Build
```bash
npm run build
npm run preview  # Test production build
```

##### Android Build
```bash
npm run build
npx cap sync android
npx cap open android  # Opens Android Studio
```

##### iOS Build
```bash
npm run build
npx cap sync ios
npx cap open ios  # Opens Xcode
```

### Adding New Features

#### Creating a New Component

1. Create file in `src/components/`
2. Use TypeScript interfaces for props
3. Follow existing naming conventions
4. Add proper documentation

Example component structure:
```typescript
interface MyComponentProps {
  title: string;
  onAction: () => void;
}

export const MyComponent: React.FC<MyComponentProps> = ({ 
  title, 
  onAction 
}) => {
  return (
    <div className="p-4">
      <h2 className="text-lg font-semibold">{title}</h2>
      <button onClick={onAction}>Action</button>
    </div>
  );
};
```

#### Database Operations

The app uses Dexie for database operations. Key patterns:

```typescript
// Get all contacts
const contacts = await db.contacts.toArray();

// Add new contact
const id = await db.contacts.add(contactData);

// Update contact
await db.contacts.update(id, { name: 'New Name' });

// Delete contact
await db.contacts.delete(id);

// Complex queries
const results = await db.contacts
  .where('name')
  .startsWithIgnoreCase(query)
  .toArray();
```

---

## 📱 Platform Guides

### Web Application

#### PWA Features
- **Offline support** - works without internet
- **Install prompt** - add to home screen
- **Background sync** - sync when connection returns
- **Push notifications** (planned feature)

#### Browser Compatibility
| Browser | Version | Support Level |
|---------|---------|---------------|
| Chrome | 90+ | ✅ Full |
| Firefox | 88+ | ✅ Full |
| Safari | 14+ | ✅ Full |
| Edge | 90+ | ✅ Full |
| IE | Any | ❌ Not supported |

### Android Application

#### Building APK

1. **Prepare environment**:
   ```bash
   # Install Android Studio
   # Setup Android SDK
   # Create keystore for signing
   ```

2. **Build the app**:
   ```bash
   npm run build
   npx cap sync android
   cd android
   ./gradlew assembleRelease
   ```

3. **Sign the APK**:
   ```bash
   # Using your keystore
   jarsigner -keystore your-keystore.jks app-release-unsigned.apk your-key-alias
   ```

#### Android-Specific Features
- **File sharing** integration
- **Native file picker**
- **Camera access** for profile photos
- **System share sheet**

### iOS Application

#### Building for iOS

1. **Requirements**:
   - macOS computer
   - Xcode installed
   - Apple Developer account (for distribution)

2. **Build process**:
   ```bash
   npm run build
   npx cap sync ios
   npx cap open ios
   ```

3. **In Xcode**:
   - Configure signing & capabilities
   - Set deployment target (iOS 13+)
   - Archive and distribute

#### iOS-Specific Features
- **Files app** integration
- **Native share sheet**
- **Camera and photo library** access
- **Face ID/Touch ID** support (planned)

---

## 🛠️ API Reference

### Database Schema

#### Contacts Table
```typescript
interface Contact {
  id?: number;
  name: string;
  email?: string;
  phone?: string;
  birthday?: Date;
  profilePicture?: string;
  isFavorite: boolean;
  customFields: CustomField[];
  tags: string[];
  createdAt: Date;
  updatedAt: Date;
}
```

#### Custom Fields
```typescript
interface CustomField {
  id: string;
  label: string;
  value: string;
  type: 'text' | 'email' | 'phone' | 'url' | 'date';
}
```

### Core Services

#### Database Operations
```typescript
// Contact operations
await dbOperations.getAllContacts();
await dbOperations.getContact(id);
await dbOperations.addContact(contact);
await dbOperations.updateContact(id, updates);
await dbOperations.deleteContact(id);

// Search operations
await dbOperations.searchContacts(query);
await dbOperations.getContactsByTag(tag);
await dbOperations.getFavoriteContacts();

// Backup operations
await dbOperations.exportData();
await dbOperations.importData(data);
```

#### Attachment Service
```typescript
// File operations
await attachmentService.addAttachment(contactId, file);
await attachmentService.getContactAttachments(contactId);
await attachmentService.deleteAttachment(attachmentId);
await attachmentService.openFile(attachment);
```

#### Settings Service
```typescript
// Settings management
await settingsService.getSetting(key);
await settingsService.setSetting(key, value);
await settingsService.resetSettings();
```

---

## ❓ FAQ

### General Questions

**Q: Is my data secure?**
A: Yes! All data is stored locally on your device. No information is sent to external servers. You can also encrypt your backups for additional security.

**Q: Can I sync data between devices?**
A: Currently, data is stored locally per device. You can use the export/import feature to transfer data between devices. Real-time sync is planned for a future update.

**Q: What file formats are supported for import/export?**
A: We support JSON (recommended for full data) and Excel formats. JSON preserves all data including images and attachments.

**Q: Is there a limit to the number of contacts?**
A: No hard limit, but performance may vary with very large datasets (10,000+ contacts). The app is optimized for typical personal/professional use.

### Technical Questions

**Q: Which databases does the app use?**
A: The app uses IndexedDB (via Dexie.js) for primary data storage and localStorage for settings.

**Q: Can I customize the appearance?**
A: Yes! The app supports light/dark themes that follow your system preference. More customization options are planned.

**Q: Does it work offline?**
A: Absolutely! The app is designed to work completely offline. All features are available without an internet connection.

### Development Questions

**Q: How do I contribute to the project?**
A: Please read our [Contributing Guide](Contributing) for detailed instructions on how to contribute.

**Q: Can I create plugins or extensions?**
A: The app is built with a modular architecture. Plugin support is planned for future versions.

**Q: Is there an API for third-party integration?**
A: Not currently, but it's on our roadmap for version 2.0.

---

## 🐛 Troubleshooting

### Common Issues

#### Application Won't Start

**Symptoms**: Error messages during startup, white screen
**Solutions**:
1. Clear browser cache and data
2. Check browser console for errors
3. Ensure you're using a supported browser
4. Try incognito/private mode

#### Import/Export Problems

**Symptoms**: Files won't import, export fails
**Solutions**:
1. Check file format (JSON or Excel only)
2. Verify file isn't corrupted
3. For encrypted files, ensure correct password
4. Check available storage space

#### Performance Issues

**Symptoms**: App running slowly, lag during operations
**Solutions**:
1. Check number of contacts (large datasets may be slow)
2. Clear old attachments to free up space
3. Restart the application
4. Close other browser tabs

#### Mobile App Issues

**Symptoms**: Features not working on mobile
**Solutions**:
1. Ensure app has necessary permissions
2. Update to latest version
3. Restart the app
4. Check device storage space

### Getting Help

If you can't find a solution here:

1. **Check GitHub Issues**: [Link to Issues](https://github.com/Mrtracker-new/Contact-manager/issues)
2. **Create a Bug Report**: Include steps to reproduce
3. **Contact Support**: rolanlobo901@gmail.com
4. **Community Discussions**: [GitHub Discussions](https://github.com/Mrtracker-new/Contact-manager/discussions)

### Reporting Bugs

When reporting bugs, please include:

- **Device/Browser information**
- **Steps to reproduce** the issue
- **Expected vs actual behavior**
- **Screenshots** (if applicable)
- **Console errors** (if any)

---

## 🏗️ Architecture Deep Dive

### Component Architecture

The app follows a clean, modular architecture:

```mermaid
graph TB
    subgraph "UI Layer"
        A[Pages] --> B[Components]
        B --> C[Hooks]
    end
    
    subgraph "State Layer"
        D[Zustand Store] --> E[Local State]
    end
    
    subgraph "Data Layer"
        F[Database Service] --> G[IndexedDB]
        H[Settings Service] --> I[LocalStorage]
    end
    
    subgraph "Platform Layer"
        J[Capacitor Plugins] --> K[Native APIs]
    end
    
    A --> D
    D --> F
    F --> J
```

### Data Flow

1. **User Action**: User interacts with UI component
2. **State Update**: Component calls store action
3. **Database Operation**: Store triggers database service
4. **Data Persistence**: Service writes to IndexedDB
5. **UI Update**: Store notifies components of changes
6. **Re-render**: React updates the UI

### Performance Optimizations

- **Virtual scrolling** for large contact lists
- **Image compression** for profile pictures
- **Lazy loading** of attachments
- **Debounced search** to reduce queries
- **Memoized components** to prevent unnecessary re-renders

---

## 🔄 Version History

### Version 2.0.0 (Current)
- ✅ Complete rewrite with TypeScript
- ✅ Modern UI with Tailwind CSS
- ✅ Cross-platform support
- ✅ Enhanced security features
- ✅ Improved performance

### Version 1.0.0 (Previous)
- ✅ Basic contact management
- ✅ Simple UI
- ✅ Web-only support

### Upcoming Features (Roadmap)

#### Version 2.1.0 (Planned)
- [ ] Real-time sync between devices
- [ ] Advanced contact grouping
- [ ] Calendar integration
- [ ] Email templates

#### Version 3.0.0 (Future)
- [ ] Team collaboration features
- [ ] API for third-party integrations
- [ ] Advanced analytics
- [ ] Cloud backup options

---

## 📝 Contributing to the Wiki

This wiki is maintained by the community! Here's how you can help:

### Editing Guidelines

1. **Keep it clear**: Use simple, concise language
2. **Use examples**: Include code samples where helpful
3. **Stay updated**: Remove outdated information
4. **Be consistent**: Follow the existing style and format

### Adding New Pages

When creating new wiki pages:

1. **Use descriptive titles**
2. **Add navigation links**
3. **Include a table of contents** for long pages
4. **Cross-reference related pages**

### Content Standards

- **Accuracy**: Verify all technical information
- **Completeness**: Cover topics thoroughly
- **Accessibility**: Use clear headings and formatting
- **Searchability**: Include relevant keywords

---

## 📞 Support and Community

### Getting Support

- **📧 Email**: rolanlobo901@gmail.com
- **🐛 Bug Reports**: [GitHub Issues](https://github.com/Mrtracker-new/Contact-manager/issues)
- **💬 Discussions**: [GitHub Discussions](https://github.com/Mrtracker-new/Contact-manager/discussions)
- **📖 Wiki**: You're here! Browse other pages for more info

### Community Guidelines

When participating in our community:

1. **Be respectful** to all members
2. **Stay on topic** in discussions
3. **Help others** when you can
4. **Report issues** responsibly
5. **Follow** our code of conduct

---

<div align="center">

**📱 Contact Manager Wiki**

*Your complete guide to the Contact Manager application*

**Made with ❤️ by [Rolan](https://rolan-rnr.netlify.app/)**

*Always learning, always building*

---

**Quick Links**: [Home](Home) | [User Guide](User-Guide) | [Developer Guide](Developer-Guide) | [API Reference](API-Reference) | [FAQ](FAQ) | [Troubleshooting](Troubleshooting)

</div>
