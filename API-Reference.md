# 🛠️ API Reference

Complete technical reference for Contact Manager's internal APIs, database operations, and service interfaces.

---

## 📋 Table of Contents

- [Database API](#-database-api)
- [Contact Operations](#-contact-operations)
- [Search and Filtering](#-search-and-filtering)
- [File and Attachment Services](#-file-and-attachment-services)
- [Import/Export Services](#-importexport-services)
- [Settings and Configuration](#-settings-and-configuration)
- [Utility Functions](#-utility-functions)
- [Type Definitions](#-type-definitions)
- [Error Handling](#-error-handling)
- [Performance Considerations](#-performance-considerations)

---

## 🗄️ Database API

### Database Schema

The application uses **Dexie.js** as a wrapper around IndexedDB for client-side data storage.

#### Database Configuration

```typescript
import Dexie, { Table } from 'dexie';

export class ContactDatabase extends Dexie {
  contacts!: Table<Contact>;
  notes!: Table<Note>;
  links!: Table<Link>;
  attachments!: Table<Attachment>;
  settings!: Table<Setting>;

  constructor() {
    super('ContactManagerDB');
    this.version(1).stores({
      contacts: '++id, name, email, phone, isFavorite, *tags, createdAt, updatedAt',
      notes: '++id, contactId, title, content, createdAt, updatedAt',
      links: '++id, contactId, title, url, createdAt',
      attachments: '++id, contactId, name, type, size, createdAt',
      settings: '&key, value, updatedAt'
    });
  }
}

export const db = new ContactDatabase();
```

#### Core Database Operations

```typescript
// Initialize database
await db.open();

// Transaction example
await db.transaction('rw', db.contacts, db.notes, async () => {
  const contactId = await db.contacts.add(contactData);
  await db.notes.add({ contactId, ...noteData });
});

// Bulk operations
await db.contacts.bulkAdd(contactsArray);
await db.contacts.bulkUpdate(updatesArray);
await db.contacts.bulkDelete(idsArray);
```

---

## 👤 Contact Operations

### Core Contact Interface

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

interface CustomField {
  id: string;
  label: string;
  value: string;
  type: 'text' | 'email' | 'phone' | 'url' | 'date';
}
```

### Contact CRUD Operations

#### Create Contact

```typescript
async function createContact(contactData: Omit<Contact, 'id' | 'createdAt' | 'updatedAt'>): Promise<number> {
  const now = new Date();
  const contact: Contact = {
    ...contactData,
    createdAt: now,
    updatedAt: now
  };
  
  try {
    const id = await db.contacts.add(contact);
    return id;
  } catch (error) {
    throw new Error(`Failed to create contact: ${error.message}`);
  }
}
```

#### Read Operations

```typescript
// Get all contacts
async function getAllContacts(): Promise<Contact[]> {
  return await db.contacts.orderBy('name').toArray();
}

// Get contact by ID
async function getContact(id: number): Promise<Contact | undefined> {
  return await db.contacts.get(id);
}

// Get contacts with pagination
async function getContactsPaginated(offset: number, limit: number): Promise<Contact[]> {
  return await db.contacts
    .orderBy('name')
    .offset(offset)
    .limit(limit)
    .toArray();
}

// Get favorite contacts
async function getFavoriteContacts(): Promise<Contact[]> {
  return await db.contacts
    .where('isFavorite')
    .equals(1)
    .sortBy('name');
}
```

#### Update Contact

```typescript
async function updateContact(id: number, updates: Partial<Contact>): Promise<void> {
  const updateData = {
    ...updates,
    updatedAt: new Date()
  };
  
  try {
    await db.contacts.update(id, updateData);
  } catch (error) {
    throw new Error(`Failed to update contact: ${error.message}`);
  }
}

// Batch update
async function updateContacts(updates: Array<{id: number, changes: Partial<Contact>}>): Promise<void> {
  await db.transaction('rw', db.contacts, async () => {
    for (const update of updates) {
      await db.contacts.update(update.id, {
        ...update.changes,
        updatedAt: new Date()
      });
    }
  });
}
```

#### Delete Contact

```typescript
async function deleteContact(id: number): Promise<void> {
  await db.transaction('rw', db.contacts, db.notes, db.links, db.attachments, async () => {
    // Delete related data
    await db.notes.where('contactId').equals(id).delete();
    await db.links.where('contactId').equals(id).delete();
    await db.attachments.where('contactId').equals(id).delete();
    
    // Delete contact
    await db.contacts.delete(id);
  });
}

// Soft delete (mark as deleted)
async function softDeleteContact(id: number): Promise<void> {
  await db.contacts.update(id, { 
    isDeleted: true, 
    deletedAt: new Date(),
    updatedAt: new Date()
  });
}
```

---

## 🔍 Search and Filtering

### Search Implementation

The search functionality uses **Fuse.js** for fuzzy searching combined with native Dexie queries.

```typescript
import Fuse from 'fuse.js';

interface SearchOptions {
  query: string;
  includeScore?: boolean;
  threshold?: number;
  keys?: string[];
}

interface SearchFilters {
  tags?: string[];
  isFavorite?: boolean;
  hasEmail?: boolean;
  hasPhone?: boolean;
  dateRange?: {
    start: Date;
    end: Date;
  };
}
```

#### Fuzzy Search

```typescript
async function fuzzySearchContacts(options: SearchOptions): Promise<Contact[]> {
  const contacts = await db.contacts.toArray();
  
  const fuseOptions = {
    keys: options.keys || ['name', 'email', 'phone', 'customFields.value'],
    threshold: options.threshold || 0.4,
    includeScore: options.includeScore || false,
    minMatchCharLength: 2
  };
  
  const fuse = new Fuse(contacts, fuseOptions);
  const results = fuse.search(options.query);
  
  return results.map(result => result.item);
}
```

#### Advanced Filtering

```typescript
async function searchContactsWithFilters(query: string, filters: SearchFilters): Promise<Contact[]> {
  let collection = db.contacts.toCollection();
  
  // Apply filters
  if (filters.isFavorite !== undefined) {
    collection = collection.filter(contact => contact.isFavorite === filters.isFavorite);
  }
  
  if (filters.tags && filters.tags.length > 0) {
    collection = collection.filter(contact => 
      filters.tags!.some(tag => contact.tags.includes(tag))
    );
  }
  
  if (filters.hasEmail) {
    collection = collection.filter(contact => contact.email && contact.email.trim() !== '');
  }
  
  if (filters.hasPhone) {
    collection = collection.filter(contact => contact.phone && contact.phone.trim() !== '');
  }
  
  if (filters.dateRange) {
    collection = collection.filter(contact => 
      contact.createdAt >= filters.dateRange!.start && 
      contact.createdAt <= filters.dateRange!.end
    );
  }
  
  const filteredContacts = await collection.toArray();
  
  // Apply text search if query provided
  if (query.trim()) {
    return fuzzySearchContacts({ query, keys: ['name', 'email', 'phone'] })
      .then(results => results.filter(contact => 
        filteredContacts.some(filtered => filtered.id === contact.id)
      ));
  }
  
  return filteredContacts;
}
```

#### Tag Operations

```typescript
// Get all unique tags
async function getAllTags(): Promise<string[]> {
  const contacts = await db.contacts.toArray();
  const allTags = contacts.flatMap(contact => contact.tags);
  return [...new Set(allTags)].sort();
}

// Get contacts by tag
async function getContactsByTag(tag: string): Promise<Contact[]> {
  return await db.contacts
    .filter(contact => contact.tags.includes(tag))
    .sortBy('name');
}

// Get tag usage statistics
async function getTagStatistics(): Promise<Array<{tag: string, count: number}>> {
  const contacts = await db.contacts.toArray();
  const tagCount: Record<string, number> = {};
  
  contacts.forEach(contact => {
    contact.tags.forEach(tag => {
      tagCount[tag] = (tagCount[tag] || 0) + 1;
    });
  });
  
  return Object.entries(tagCount)
    .map(([tag, count]) => ({ tag, count }))
    .sort((a, b) => b.count - a.count);
}
```

---

## 📎 File and Attachment Services

### Attachment Interface

```typescript
interface Attachment {
  id?: number;
  contactId: number;
  name: string;
  type: 'document' | 'image' | 'video' | 'other';
  size: number;
  mimeType: string;
  data?: Blob | ArrayBuffer | string;
  filePath?: string;
  thumbnail?: string;
  createdAt: Date;
}
```

### Attachment Operations

#### Add Attachment

```typescript
async function addAttachment(contactId: number, files: FileList): Promise<Attachment[]> {
  const attachments: Attachment[] = [];
  
  for (let i = 0; i < files.length; i++) {
    const file = files[i];
    
    // Validate file
    if (file.size > 50 * 1024 * 1024) { // 50MB limit
      throw new Error(`File ${file.name} is too large (max 50MB)`);
    }
    
    // Convert to attachment
    const attachment: Attachment = {
      contactId,
      name: file.name,
      type: getFileType(file.type),
      size: file.size,
      mimeType: file.type,
      data: await file.arrayBuffer(),
      thumbnail: await generateThumbnail(file),
      createdAt: new Date()
    };
    
    const id = await db.attachments.add(attachment);
    attachments.push({ ...attachment, id });
  }
  
  return attachments;
}

function getFileType(mimeType: string): Attachment['type'] {
  if (mimeType.startsWith('image/')) return 'image';
  if (mimeType.startsWith('video/')) return 'video';
  if (mimeType.includes('pdf') || mimeType.includes('document')) return 'document';
  return 'other';
}
```

#### Generate Thumbnail

```typescript
async function generateThumbnail(file: File): Promise<string | undefined> {
  if (!file.type.startsWith('image/')) return undefined;
  
  return new Promise((resolve) => {
    const canvas = document.createElement('canvas');
    const ctx = canvas.getContext('2d');
    const img = new Image();
    
    img.onload = () => {
      const maxSize = 150;
      const ratio = Math.min(maxSize / img.width, maxSize / img.height);
      
      canvas.width = img.width * ratio;
      canvas.height = img.height * ratio;
      
      ctx?.drawImage(img, 0, 0, canvas.width, canvas.height);
      resolve(canvas.toDataURL('image/jpeg', 0.7));
    };
    
    img.src = URL.createObjectURL(file);
  });
}
```

#### File Operations

```typescript
// Get contact attachments
async function getContactAttachments(contactId: number): Promise<Attachment[]> {
  return await db.attachments
    .where('contactId')
    .equals(contactId)
    .toArray();
}

// Delete attachment
async function deleteAttachment(id: number): Promise<void> {
  await db.attachments.delete(id);
}

// Open/Download file
async function downloadAttachment(attachment: Attachment): Promise<void> {
  if (!attachment.data) throw new Error('Attachment data not available');
  
  const blob = new Blob([attachment.data], { type: attachment.mimeType });
  const url = URL.createObjectURL(blob);
  
  const a = document.createElement('a');
  a.href = url;
  a.download = attachment.name;
  document.body.appendChild(a);
  a.click();
  
  URL.revokeObjectURL(url);
  document.body.removeChild(a);
}
```

---

## 📊 Import/Export Services

### Export Operations

#### JSON Export

```typescript
interface ExportData {
  version: string;
  exportDate: Date;
  contacts: Contact[];
  notes: Note[];
  links: Link[];
  attachments: Attachment[];
  settings: Setting[];
}

async function exportToJSON(includeAttachments: boolean = true): Promise<string> {
  const exportData: ExportData = {
    version: "2.0.0",
    exportDate: new Date(),
    contacts: await db.contacts.toArray(),
    notes: await db.notes.toArray(),
    links: await db.links.toArray(),
    attachments: includeAttachments ? await db.attachments.toArray() : [],
    settings: await db.settings.toArray()
  };
  
  return JSON.stringify(exportData, null, 2);
}

// Encrypted export
async function exportToEncryptedJSON(password: string, includeAttachments: boolean = true): Promise<string> {
  const data = await exportToJSON(includeAttachments);
  return encryptData(data, password);
}
```

#### Excel Export

```typescript
import * as XLSX from 'xlsx';

async function exportToExcel(): Promise<ArrayBuffer> {
  const contacts = await db.contacts.toArray();
  
  // Flatten contact data for Excel
  const excelData = contacts.map(contact => ({
    Name: contact.name,
    Email: contact.email || '',
    Phone: contact.phone || '',
    Birthday: contact.birthday ? contact.birthday.toISOString().split('T')[0] : '',
    Favorite: contact.isFavorite ? 'Yes' : 'No',
    Tags: contact.tags.join(', '),
    'Custom Fields': contact.customFields.map(field => `${field.label}: ${field.value}`).join('; '),
    Created: contact.createdAt.toISOString(),
    Updated: contact.updatedAt.toISOString()
  }));
  
  const worksheet = XLSX.utils.json_to_sheet(excelData);
  const workbook = XLSX.utils.book_new();
  XLSX.utils.book_append_sheet(workbook, worksheet, 'Contacts');
  
  return XLSX.write(workbook, { bookType: 'xlsx', type: 'array' });
}
```

### Import Operations

#### JSON Import

```typescript
async function importFromJSON(jsonData: string): Promise<{imported: number, errors: string[]}> {
  const errors: string[] = [];
  let imported = 0;
  
  try {
    const data: ExportData = JSON.parse(jsonData);
    
    await db.transaction('rw', db.contacts, db.notes, db.links, db.attachments, db.settings, async () => {
      // Import contacts
      for (const contact of data.contacts) {
        try {
          const { id, ...contactData } = contact;
          await db.contacts.add(contactData);
          imported++;
        } catch (error) {
          errors.push(`Failed to import contact ${contact.name}: ${error.message}`);
        }
      }
      
      // Import related data
      await db.notes.bulkAdd(data.notes.map(({id, ...note}) => note));
      await db.links.bulkAdd(data.links.map(({id, ...link}) => link));
      await db.attachments.bulkAdd(data.attachments.map(({id, ...attachment}) => attachment));
      await db.settings.bulkAdd(data.settings);
    });
    
  } catch (error) {
    errors.push(`Invalid JSON format: ${error.message}`);
  }
  
  return { imported, errors };
}

// Encrypted import
async function importFromEncryptedJSON(encryptedData: string, password: string): Promise<{imported: number, errors: string[]}> {
  try {
    const decryptedData = decryptData(encryptedData, password);
    return await importFromJSON(decryptedData);
  } catch (error) {
    return { imported: 0, errors: [`Decryption failed: ${error.message}`] };
  }
}
```

---

## ⚙️ Settings and Configuration

### Settings Interface

```typescript
interface Setting {
  key: string;
  value: any;
  updatedAt: Date;
}

interface AppSettings {
  theme: 'light' | 'dark' | 'system';
  language: string;
  autoBackup: boolean;
  backupFrequency: 'daily' | 'weekly' | 'monthly';
  defaultExportFormat: 'json' | 'excel';
  encryptBackups: boolean;
  contactListDensity: 'compact' | 'comfortable' | 'spacious';
  showProfilePictures: boolean;
  maxFileSize: number; // in bytes
}
```

### Settings Operations

```typescript
// Get setting
async function getSetting<T>(key: string, defaultValue?: T): Promise<T> {
  const setting = await db.settings.get(key);
  return setting ? setting.value : defaultValue;
}

// Set setting
async function setSetting(key: string, value: any): Promise<void> {
  await db.settings.put({
    key,
    value,
    updatedAt: new Date()
  });
}

// Get all settings
async function getAllSettings(): Promise<AppSettings> {
  const settings = await db.settings.toArray();
  const settingsMap = settings.reduce((acc, setting) => {
    acc[setting.key] = setting.value;
    return acc;
  }, {} as Record<string, any>);
  
  return {
    theme: settingsMap.theme || 'system',
    language: settingsMap.language || 'en',
    autoBackup: settingsMap.autoBackup || false,
    backupFrequency: settingsMap.backupFrequency || 'weekly',
    defaultExportFormat: settingsMap.defaultExportFormat || 'json',
    encryptBackups: settingsMap.encryptBackups || false,
    contactListDensity: settingsMap.contactListDensity || 'comfortable',
    showProfilePictures: settingsMap.showProfilePictures || true,
    maxFileSize: settingsMap.maxFileSize || (50 * 1024 * 1024) // 50MB
  };
}

// Reset settings
async function resetSettings(): Promise<void> {
  await db.settings.clear();
}
```

---

## 🔧 Utility Functions

### Data Validation

```typescript
// Contact validation
function validateContact(contact: Partial<Contact>): string[] {
  const errors: string[] = [];
  
  if (!contact.name || contact.name.trim() === '') {
    errors.push('Name is required');
  }
  
  if (contact.email && !isValidEmail(contact.email)) {
    errors.push('Invalid email format');
  }
  
  if (contact.phone && !isValidPhone(contact.phone)) {
    errors.push('Invalid phone format');
  }
  
  return errors;
}

function isValidEmail(email: string): boolean {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return emailRegex.test(email);
}

function isValidPhone(phone: string): boolean {
  const phoneRegex = /^[\+]?[1-9][\d]{0,15}$/;
  return phoneRegex.test(phone.replace(/\s|-|\(|\)/g, ''));
}
```

### Data Transformation

```typescript
// Format contact for display
function formatContactForDisplay(contact: Contact): DisplayContact {
  return {
    ...contact,
    displayName: contact.name.trim(),
    initials: getInitials(contact.name),
    formattedPhone: formatPhoneNumber(contact.phone),
    formattedEmail: contact.email?.toLowerCase(),
    profilePictureUrl: contact.profilePicture || generateAvatarUrl(contact.name)
  };
}

function getInitials(name: string): string {
  return name
    .split(' ')
    .map(part => part.charAt(0).toUpperCase())
    .slice(0, 2)
    .join('');
}

function formatPhoneNumber(phone?: string): string {
  if (!phone) return '';
  
  const cleaned = phone.replace(/\D/g, '');
  const match = cleaned.match(/^(\d{3})(\d{3})(\d{4})$/);
  
  if (match) {
    return `(${match[1]}) ${match[2]}-${match[3]}`;
  }
  
  return phone;
}
```

### Encryption Utilities

```typescript
import CryptoJS from 'crypto-js';

function encryptData(data: string, password: string): string {
  return CryptoJS.AES.encrypt(data, password).toString();
}

function decryptData(encryptedData: string, password: string): string {
  const bytes = CryptoJS.AES.decrypt(encryptedData, password);
  return bytes.toString(CryptoJS.enc.Utf8);
}

function generateSecurePassword(length: number = 12): string {
  const charset = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789!@#$%^&*';
  let password = '';
  
  for (let i = 0; i < length; i++) {
    password += charset.charAt(Math.floor(Math.random() * charset.length));
  }
  
  return password;
}
```

---

## 📝 Type Definitions

### Complete Type Definitions

```typescript
// Core entities
export interface Contact {
  id?: number;
  name: string;
  email?: string;
  phone?: string;
  birthday?: Date;
  profilePicture?: string;
  isFavorite: boolean;
  customFields: CustomField[];
  tags: string[];
  notes?: string;
  createdAt: Date;
  updatedAt: Date;
  isDeleted?: boolean;
  deletedAt?: Date;
}

export interface Note {
  id?: number;
  contactId: number;
  title: string;
  content: string;
  createdAt: Date;
  updatedAt: Date;
}

export interface Link {
  id?: number;
  contactId: number;
  title: string;
  url: string;
  description?: string;
  createdAt: Date;
}

export interface Attachment {
  id?: number;
  contactId: number;
  name: string;
  type: 'document' | 'image' | 'video' | 'other';
  size: number;
  mimeType: string;
  data?: Blob | ArrayBuffer | string;
  filePath?: string;
  thumbnail?: string;
  createdAt: Date;
}

// Utility types
export interface CustomField {
  id: string;
  label: string;
  value: string;
  type: 'text' | 'email' | 'phone' | 'url' | 'date';
}

export interface SearchResult<T> {
  item: T;
  score?: number;
  matches?: Array<{
    indices: [number, number][];
    key: string;
    value: string;
  }>;
}

export interface PaginationOptions {
  page: number;
  limit: number;
  sortField?: keyof Contact;
  sortDirection?: 'asc' | 'desc';
}

export interface ImportResult {
  imported: number;
  errors: string[];
  warnings?: string[];
}

export interface ExportOptions {
  format: 'json' | 'excel';
  includeAttachments: boolean;
  encrypt: boolean;
  password?: string;
  selectedContacts?: number[];
}
```

---

## ❌ Error Handling

### Error Types

```typescript
export class ContactManagerError extends Error {
  constructor(
    message: string,
    public code: string,
    public details?: any
  ) {
    super(message);
    this.name = 'ContactManagerError';
  }
}

export class DatabaseError extends ContactManagerError {
  constructor(message: string, details?: any) {
    super(message, 'DATABASE_ERROR', details);
  }
}

export class ValidationError extends ContactManagerError {
  constructor(message: string, details?: any) {
    super(message, 'VALIDATION_ERROR', details);
  }
}

export class FileError extends ContactManagerError {
  constructor(message: string, details?: any) {
    super(message, 'FILE_ERROR', details);
  }
}
```

### Error Handling Patterns

```typescript
// API wrapper with error handling
async function safeApiCall<T>(
  operation: () => Promise<T>,
  errorContext: string
): Promise<T> {
  try {
    return await operation();
  } catch (error) {
    console.error(`${errorContext}:`, error);
    
    if (error instanceof ContactManagerError) {
      throw error;
    }
    
    // Convert unknown errors
    throw new ContactManagerError(
      `${errorContext}: ${error.message}`,
      'UNKNOWN_ERROR',
      error
    );
  }
}

// Usage example
const contact = await safeApiCall(
  () => createContact(contactData),
  'Failed to create contact'
);
```

---

## ⚡ Performance Considerations

### Database Optimization

```typescript
// Use indexes effectively
await db.contacts.where('name').startsWithIgnoreCase(query).toArray();

// Bulk operations for better performance
await db.contacts.bulkAdd(contacts);

// Limit results for large datasets
await db.contacts.limit(100).toArray();

// Use transactions for multiple operations
await db.transaction('rw', db.contacts, db.notes, async () => {
  // Multiple operations here
});
```

### Memory Management

```typescript
// Clean up large file operations
function processLargeFile(file: File): Promise<void> {
  return new Promise((resolve, reject) => {
    const reader = new FileReader();
    
    reader.onload = (event) => {
      try {
        // Process file data
        const result = event.target?.result;
        // ... processing logic
        resolve();
      } catch (error) {
        reject(error);
      } finally {
        // Clean up
        reader.abort();
      }
    };
    
    reader.onerror = () => reject(new Error('File read error'));
    reader.readAsArrayBuffer(file);
  });
}
```

### Caching Strategies

```typescript
class ContactCache {
  private cache = new Map<number, Contact>();
  private maxSize = 1000;
  
  get(id: number): Contact | undefined {
    return this.cache.get(id);
  }
  
  set(id: number, contact: Contact): void {
    if (this.cache.size >= this.maxSize) {
      const firstKey = this.cache.keys().next().value;
      this.cache.delete(firstKey);
    }
    this.cache.set(id, contact);
  }
  
  clear(): void {
    this.cache.clear();
  }
}
```

---

## 🔗 Integration Examples

### React Hook Integration

```typescript
// Custom hook for contact operations
function useContacts() {
  const [contacts, setContacts] = useState<Contact[]>([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  
  const loadContacts = useCallback(async () => {
    setLoading(true);
    setError(null);
    
    try {
      const data = await getAllContacts();
      setContacts(data);
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  }, []);
  
  const createContact = useCallback(async (contactData: Omit<Contact, 'id' | 'createdAt' | 'updatedAt'>) => {
    try {
      const id = await createContact(contactData);
      await loadContacts(); // Refresh list
      return id;
    } catch (err) {
      setError(err.message);
      throw err;
    }
  }, [loadContacts]);
  
  return {
    contacts,
    loading,
    error,
    loadContacts,
    createContact
  };
}
```

### Service Worker Integration

```typescript
// Register service worker for offline functionality
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js')
    .then(registration => {
      console.log('Service Worker registered:', registration);
    })
    .catch(error => {
      console.error('Service Worker registration failed:', error);
    });
}
```

---

**[← Back to Home](Home)** | **[User Guide](User-Guide)** | **[Developer Guide](Developer-Guide)**
