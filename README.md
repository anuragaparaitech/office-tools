# OfficeTools

### One offline-first Android app for PDF, GST invoicing, OCR, image and file management

OfficeTools is an Android productivity application that brings the everyday document and file tools people need into a single, well-organized app. Instead of installing and juggling separate apps for PDF editing, invoice generation, text recognition, image processing and file cleanup, users open OfficeTools and find everything in one place.

Every operation runs **on the device**. Documents, images and invoices are processed locally and are never uploaded to external servers.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Problem Statement](#2-problem-statement)
3. [Objectives](#3-objectives)
4. [Key Features by Module](#4-key-features-by-module)
5. [Technology Stack](#5-technology-stack)
6. [System Architecture](#6-system-architecture)
7. [Project Structure](#7-project-structure)
8. [Database Design](#8-database-design)
9. [User Interface and Experience](#9-user-interface-and-experience)
10. [Offline-First, Privacy and Security](#10-offline-first-privacy-and-security)
11. [Performance and Memory Management](#11-performance-and-memory-management)
12. [Permissions](#12-permissions)
13. [Getting Started](#13-getting-started)
14. [Building the APK and AAB](#14-building-the-apk-and-aab)
15. [Team and Module Ownership](#15-team-and-module-ownership)
16. [Collaboration and Git Workflow](#16-collaboration-and-git-workflow)
17. [Development Milestones](#17-development-milestones)
18. [Testing Strategy](#18-testing-strategy)
19. [Deliverables](#19-deliverables)
20. [Future Scope](#20-future-scope)
21. [FAQ](#21-faq)
22. [License](#22-license)

---

## 1. Project Overview

| | |
|---|---|
| **Project name** | OfficeTools |
| **Platform** | Android smartphones and tablets |
| **Type** | Offline-first productivity application |
| **Frontend** | React.js, HTML, CSS, JavaScript |
| **Native layer** | Java with Capacitor plugins |
| **Local storage** | Room Database on SQLite |
| **Team size** | 5 members, one module each |
| **Distribution** | Installable APK and Android App Bundle (AAB) for Google Play |

OfficeTools is inspired by the "toolbox" concept: a single hub of small, focused utilities. It groups its tools into five modules, each developed and tested independently, then integrated into one React application with shared navigation, theming and routing.

---

## 2. Problem Statement

Everyday office and academic work often needs several small tasks in a row: merge a few PDFs, compress them for email, extract text from a scanned page, create a GST invoice, resize a photo, or clean up a messy folder. Today users typically:

- install many separate apps, each with its own interface and ads
- upload sensitive documents to online tools, which raises privacy concerns
- depend on an internet connection for basic tasks
- struggle with scanned documents in regional languages such as Marathi

OfficeTools addresses these problems with a single app that works offline, keeps data on the device and supports both English and Marathi text recognition.

---

## 3. Objectives

- Provide the most common document, invoice, OCR, image and file tools in one application.
- Process all data locally so user documents stay private.
- Support Marathi and English OCR for Indian users.
- Generate GST invoices with correct CGST, SGST and IGST calculation.
- Handle large files without crashing, through careful memory management.
- Offer a clean, modern interface with light and dark themes on phones and tablets.
- Build the project as five independent modules that integrate cleanly.
- Deliver a tested APK and a Play Store-ready AAB.

---

## 4. Key Features by Module

### Module 1: PDF Tools

Work with PDF files directly on the device.

| Tool | Description |
|---|---|
| **Merge PDF** | Combine multiple PDFs into one document in a user-defined order. Files can be reordered before merging. |
| **Split PDF** | Extract selected pages or page ranges into new PDF files. |
| **Compress PDF** | Reduce file size by optimizing embedded images, so files are easier to share. |
| **Rotate PDF** | Rotate individual pages or the whole document by 90, 180 or 270 degrees. |
| **Sign PDF** | Add a hand-drawn or imported signature image and place it on any page. |
| **Image to PDF** | Convert one or many images into a single PDF with page ordering. |

### Module 2: GST Invoice

Create professional GST invoices for small businesses and freelancers.

- Seller, buyer, invoice number, date and line-item entry
- Per-item HSN/SAC code, quantity, rate and GST rate
- Automatic tax calculation:
  - **Intra-state sale**: tax is split equally into **CGST** and **SGST**
  - **Inter-state sale**: the full tax is charged as **IGST**
- Subtotal, tax breakup and grand total, with amount in words
- Export as a ready-to-share **PDF**
- **Invoice history** stored locally, with search, view and re-export
- Saved customers and items for faster repeat invoicing

> Calculation logic: `taxable value = quantity × rate`; for intra-state, `CGST = SGST = taxable value × GST rate ÷ 2`; for inter-state, `IGST = taxable value × GST rate`. GST rates are configurable per item so the app stays correct if rates change.

### Module 3: OCR Tools

Extract text from images and scanned documents, fully offline.

- **English OCR** and **Marathi OCR** using an offline OCR engine (Tesseract with language data files)
- **Image to text**: pick or capture an image and get editable text
- **Scanned PDF to text**: render PDF pages to images, run OCR page by page and combine the output
- Copy, edit, share or save the extracted text
- OCR history stored locally

### Module 4: Image Tools

Prepare images for sharing, uploading or printing.

| Tool | Description |
|---|---|
| **Image compression** | Reduce file size with adjustable quality and a before/after size preview. |
| **Image resizing** | Resize by pixel dimensions, percentage or common presets, with aspect ratio lock. |
| **Format conversion** | Convert between JPG, PNG and WebP. |
| **Background removal** | Remove the background from an image on-device and export it as a transparent PNG. |

### Module 5: File Tools

Keep files and folders tidy.

| Tool | Description |
|---|---|
| **Batch rename** | Rename many files at once using patterns such as prefix, suffix, numbering and find/replace, with a live preview. |
| **Duplicate finder** | Detect identical files by size and content hash, then review and delete duplicates safely. |
| **File organizer** | Sort files into folders by type or date, with a preview before anything moves. |

### Common features across all modules

- Dashboard with categorized tools and a **tool search**
- System **file picker** for choosing inputs
- **Processing progress** indicators for long tasks
- **Preview and export** before saving results
- Drag-and-drop where supported (for example, reordering files to merge)
- **Dark and light** themes

---

## 5. Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| UI | React.js, HTML, CSS, JavaScript | Screens, components, routing and theming |
| Native bridge | Capacitor | Connects the React app to native Android features |
| Native code | Java (custom Capacitor plugins) | Heavy processing: PDF, OCR, image and file operations |
| Database | Room on SQLite | Local storage for invoices, history and settings |
| OCR | Tesseract (offline) with Marathi and English trained data | Text recognition |
| PDF | Android `PdfRenderer` and a PDF manipulation library | Rendering, merging, splitting, signing |
| Build | Node.js, npm, Gradle, Android Studio | Building and packaging |
| Versioning | Git, GitHub | Source control and collaboration |

---

## 6. System Architecture

OfficeTools separates presentation from processing. The React layer handles what the user sees; native Java plugins do the demanding work on the device.

```
┌────────────────────────────────────────────────────────┐
│                  React Application                      │
│   Dashboard · Search · Routing · Themes · Shared UI     │
│ ┌────────┐ ┌─────────┐ ┌───────┐ ┌────────┐ ┌────────┐ │
│ │  PDF   │ │   GST   │ │  OCR  │ │ Image  │ │  File  │ │
│ │ Tools  │ │ Invoice │ │ Tools │ │ Tools  │ │ Tools  │ │
│ └───┬────┘ └────┬────┘ └───┬───┘ └───┬────┘ └───┬────┘ │
└─────┼───────────┼──────────┼─────────┼──────────┼──────┘
      │           │  Capacitor bridge   │          │
┌─────▼───────────▼──────────▼─────────▼──────────▼──────┐
│              Java Capacitor Plugins                     │
│  PdfPlugin · InvoicePlugin · OcrPlugin · ImagePlugin ·  │
│                      FilePlugin                         │
└─────────────────────────┬──────────────────────────────┘
                          │
┌─────────────────────────▼──────────────────────────────┐
│     Room Database (SQLite) · App-private file storage   │
└────────────────────────────────────────────────────────┘
```

### Typical data flow (example: Merge PDF)

1. The user selects PDFs through the system file picker.
2. React sends the file references and order to `PdfPlugin` through the Capacitor bridge.
3. The plugin processes the files natively and reports progress back to the UI.
4. The result is previewed, then saved or shared by the user.
5. The action is recorded in local history.

### Design principles

- **Modular**: each module owns its UI folder, native plugin and tests.
- **Offline-first**: no feature depends on a network connection.
- **Loosely coupled**: modules communicate only through shared navigation and common services.
- **Non-blocking**: long operations run on background threads, and the UI stays responsive.

---

## 7. Project Structure

```
OfficeTools/
├── src/
│   ├── App.jsx                     # Root component
│   ├── main.jsx                    # Entry point
│   ├── routes/                     # Common navigation and routing
│   ├── components/                 # Shared UI (buttons, cards, progress, file picker)
│   ├── services/                   # Shared helpers (bridge wrappers, utils)
│   ├── theme/                      # Light and dark theme definitions
│   └── modules/
│       ├── pdf-tools/              # Module 1
│       ├── gst-invoice/            # Module 2
│       ├── ocr-tools/              # Module 3
│       ├── image-tools/            # Module 4
│       └── file-tools/             # Module 5
├── android/
│   └── app/src/main/java/<package>/
│       ├── plugins/                # PdfPlugin, InvoicePlugin, OcrPlugin, ImagePlugin, FilePlugin
│       └── db/                     # Room entities, DAOs, database class
├── docs/
│   ├── database-schema.md
│   ├── testing-report.md
│   └── installation-guide.md
├── capacitor.config.json
├── package.json
└── README.md
```

---

## 8. Database Design

OfficeTools uses **Room** (an abstraction over **SQLite**) for local persistence. The database is stored in app-private storage.

### Tables

**`customers`**

| Column | Type | Notes |
|---|---|---|
| id | INTEGER PK | Auto-increment |
| name | TEXT | Customer or business name |
| gstin | TEXT | Optional GST number |
| address | TEXT | |
| state | TEXT | Used to decide CGST/SGST vs IGST |

**`invoices`**

| Column | Type | Notes |
|---|---|---|
| id | INTEGER PK | Auto-increment |
| invoice_no | TEXT | Unique invoice number |
| invoice_date | TEXT | ISO date |
| customer_id | INTEGER FK | References `customers.id` |
| gst_type | TEXT | `INTRA_STATE` or `INTER_STATE` |
| subtotal | REAL | Total taxable value |
| cgst_total | REAL | |
| sgst_total | REAL | |
| igst_total | REAL | |
| grand_total | REAL | |
| pdf_path | TEXT | Path of exported PDF |
| created_at | TEXT | |

**`invoice_items`**

| Column | Type | Notes |
|---|---|---|
| id | INTEGER PK | |
| invoice_id | INTEGER FK | References `invoices.id` |
| description | TEXT | |
| hsn_sac | TEXT | HSN or SAC code |
| quantity | REAL | |
| rate | REAL | |
| gst_rate | REAL | Percentage |

**`ocr_history`**

| Column | Type | Notes |
|---|---|---|
| id | INTEGER PK | |
| source_name | TEXT | Original file name |
| language | TEXT | `eng`, `mar` or both |
| extracted_text | TEXT | |
| created_at | TEXT | |

**`operation_history`**

| Column | Type | Notes |
|---|---|---|
| id | INTEGER PK | |
| module | TEXT | PDF, IMAGE, FILE, etc. |
| action | TEXT | For example `MERGE`, `COMPRESS` |
| output_path | TEXT | |
| created_at | TEXT | |

The complete schema, with relationships and indexes, is maintained in [`docs/database-schema.md`](docs/database-schema.md).

---

## 9. User Interface and Experience

- **Dashboard** with tools grouped by category: PDF, Invoice, OCR, Image and Files
- **Search bar** to find any tool quickly by name
- **Consistent flow** for every tool: choose files, set options, process, preview, export
- **Progress feedback** for long-running tasks, with cancel where possible
- **Responsive layout** for phones and tablets
- **Light and dark themes**, following the system setting with a manual override
- **Drag-and-drop reordering** where supported, such as arranging PDFs before merging
- Clear error messages for unsupported or corrupted files

---

## 10. Offline-First, Privacy and Security

- All processing happens locally; **no documents are uploaded** to any server.
- OCR language data ships with the app, so recognition works without internet.
- The database and generated files are kept in app-private storage by default.
- Files are accessed through the Android system file picker, so the app only sees files the user selects.
- Temporary files created during processing are deleted after the task finishes.
- Release signing keys and keystore passwords are never committed to the repository.

---

## 11. Performance and Memory Management

Mobile devices have limited memory, so OfficeTools is designed to handle large files carefully:

- PDFs are processed **page by page** instead of loading the entire file into memory.
- Large images are **down-sampled** when decoded for previews.
- Bitmaps are recycled and released as soon as they are no longer needed.
- File hashing for duplicate detection uses **streamed reads** with a buffer.
- Heavy work runs on **background threads** so the UI never freezes.
- Scanned PDF OCR processes one page at a time and releases memory between pages.

---

## 12. Permissions

OfficeTools requests the minimum permissions required and prefers the system file picker, which avoids broad storage access.

| Permission | Why it is needed |
|---|---|
| Storage or media access (depending on Android version) | Reading and saving files, mainly for File Tools |
| Camera (optional) | Capturing a photo for OCR or Image to PDF |

Permissions are requested at the moment a feature needs them, with a clear explanation. If a permission is denied, the rest of the app continues to work.

---

## 13. Getting Started

### Prerequisites

- Node.js 18 or later and npm
- Android Studio (latest stable) with the Android SDK
- JDK 17
- Git
- An Android emulator or a physical Android device

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-org>/OfficeTools.git
cd OfficeTools

# 2. Install dependencies
npm install

# 3. Build the React application
npm run build

# 4. Add the Android platform (first time only)
npx cap add android

# 5. Sync web assets and plugins to the Android project
npx cap sync android

# 6. Open the project in Android Studio
npx cap open android
```

Then run the app on an emulator or device from Android Studio.

### Daily development

```bash
npm run dev            # Run the React app in the browser for UI work
npm run build          # Rebuild the web assets
npx cap sync android   # Copy updated assets and plugins to Android
```

> Native features (PDF, OCR, file access) only work inside the Android app, not in the browser. Test them on an emulator or device.

---

## 14. Building the APK and AAB

### Debug APK (for testing)

```bash
npm run build
npx cap sync android
cd android
./gradlew assembleDebug
```

Output: `android/app/build/outputs/apk/debug/app-debug.apk`

### Release build (APK and AAB)

1. Create a signing keystore (keep it private and backed up):
   ```bash
   keytool -genkey -v -keystore officetools.jks -keyalg RSA -keysize 2048 -validity 10000 -alias officetools
   ```
2. Configure signing in `android/app/build.gradle` using local properties, not hard-coded passwords.
3. Build:
   ```bash
   cd android
   ./gradlew assembleRelease   # Signed APK
   ./gradlew bundleRelease     # AAB for Google Play
   ```

Outputs:

- `android/app/build/outputs/apk/release/app-release.apk`
- `android/app/build/outputs/bundle/release/app-release.aab`

Upload the **AAB** to the Google Play Console. Use the **APK** for direct installation and testing.

---

## 15. Team and Module Ownership

The project is divided into five modules, one per team member.

| Module | Owner | Folder | Branch |
|---|---|---|---|
| PDF Tools | _Member 1_ | `src/modules/pdf-tools` | `feature/pdf-tools` |
| GST Invoice | _Member 2_ | `src/modules/gst-invoice` | `feature/gst-invoice` |
| OCR Tools | _Member 3_ | `src/modules/ocr-tools` | `feature/ocr-tools` |
| Image Tools | _Member 4_ | `src/modules/image-tools` | `feature/image-tools` |
| File Tools | _Member 5_ | `src/modules/file-tools` | `feature/file-tools` |

Each owner is responsible for the module's UI, native plugin, tests and documentation.

---

## 16. Collaboration and Git Workflow

We maintain **one common GitHub repository**. Each member works only in their own module folder and branch to avoid conflicts.

1. **Branch**: create your module branch from `main`.
   ```bash
   git checkout -b feature/<module-name>
   ```
2. **Develop and test** your module independently.
3. **Commit** often with clear messages, using the format `type(scope): message`.
   ```bash
   git commit -m "feat(pdf-tools): add merge PDF"
   ```
   Common types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`.
4. **Push** your branch to GitHub.
5. **Open a Pull Request** into `main` once the module is complete and tested.
6. **Review**: at least one teammate reviews and approves before merging.
7. **Integrate**: after all modules are merged, the team connects them in the main React app through common navigation and routing, then tests the whole application.

### Pull Request checklist

- [ ] The module works on its own
- [ ] Tested on an emulator or physical device
- [ ] No unrelated files changed
- [ ] No keystores, passwords or secrets committed
- [ ] Documentation updated where needed

---

## 17. Development Milestones

| # | Milestone | Description |
|---|---|---|
| 1 | UI and architecture | Project setup, dashboard, routing, themes, shared components |
| 2 | PDF tools | Merge, split, compress, rotate, sign, image to PDF |
| 3 | GST invoice module | Invoice form, tax calculation, PDF export, history |
| 4 | OCR and image tools | Marathi and English OCR, image compression, resizing, conversion, background removal |
| 5 | File management | Batch rename, duplicate finder, organizer |
| 6 | Integration and testing | Merge modules, fix integration issues, full testing |
| 7 | APK and AAB generation | Signed release builds |
| 8 | Final documentation | Schema, testing report, installation guide |

Each module is built and tested independently before integration.

---

## 18. Testing Strategy

- **Module testing**: each member tests their module in isolation before opening a Pull Request.
- **Functional testing**: every tool is checked with normal, large and invalid inputs.
- **GST calculation testing**: verified against manually calculated examples for intra-state and inter-state cases.
- **OCR testing**: checked with clear and low-quality samples in both English and Marathi.
- **Integration testing**: navigation, theme switching, shared components and history across modules.
- **Device testing**: phone and tablet screen sizes, light and dark themes, and several Android versions.
- **Large file testing**: confirms the app stays stable with big PDFs and images.
- **Permission testing**: behavior when permissions are granted and denied.

Results are recorded in [`docs/testing-report.md`](docs/testing-report.md).

---

## 19. Deliverables

- [ ] Complete project source code in the GitHub repository
- [ ] Working, installable **APK**
- [ ] Release **AAB** for Google Play
- [ ] Database schema document
- [ ] Testing report
- [ ] Installation and user documentation

---

## 20. Future Scope

- Support for more OCR languages
- PDF password protection and unlocking
- Text annotation and highlighting in PDFs
- Export of invoices and OCR results to additional formats
- Optional encrypted backup and restore of local data
- Additional invoice templates and business branding

---

## 21. FAQ

**Does OfficeTools need an internet connection?**
No. All tools are designed to work offline.

**Are my documents uploaded anywhere?**
No. Files are processed on your device and are not sent to external servers.

**Which languages does OCR support?**
English and Marathi.

**Which Android devices are supported?**
Android smartphones and tablets.

---

## 22. License

This project is licensed under the [MIT License](LICENSE). Update this section if your team chooses a different license.

---

<p align="center">Built with care by the OfficeTools team.</p>
