# Privacy Policy - UBF Klasslistor

**Last updated:** December 15, 2026 (applies to the Chrome extension version 1.20.0 and later)

## Overview

UBF Klasslistor is a Chrome extension developed for Utbildningsförvaltningen Göteborgs Stad (UBF). Staff use it to create class lists from Google Workspace and export them to PDF, Google Docs, Google Sheets or CSV. The extension opens in the Chrome side panel.

## What data is collected?

**About students and teachers in the class the user selects:**
- Name and email address, from Google Workspace
- Whether the person is a student or a teacher, which is determined from the email address

**About schools and classes:**
- Names and codes of the schools the user has access to
- Names, group addresses, descriptions and number of members of the classes and groups at the selected school

**About the signed-in user:**
- Email address and Google account ID, through the Google scopes `openid`, `email` and `profile`, and a name derived from the email address. The extension does not show them
- Role (for example staff) and the schools the user has access to, as determined by UBF Auth API from Google Groups membership

**Usage statistics:**
- Events about how the extension is used, sent to Google Analytics 4 (see "Usage statistics")

## What data is NOT collected?

- No personal identity numbers (personnummer), grades or health information
- No browsing history. The extension cannot read web pages
- No names or email addresses of students, teachers or users in the usage statistics

## How is the data used?

Data is used **only** for:
- **Sign-in:** The extension gets a Google token through `chrome.identity` and exchanges it for a token from UBF Auth API (`auth.digitalsupport.nu`). Only that token is sent to the extension's Cloud Functions, never the Google token. The extension has no sign-out button, because the sign-in follows the user's Chrome profile. When a session has ended, the extension can sign the user in again automatically with the account in the Chrome profile.
- **Showing class lists:** The extension's Cloud Functions fetch schools and classes from UBF Data Platform, and the members of the selected class from Google Workspace through UBF Shared Workspace API. The list is fetched when the user asks for it, and again for each export.
- **Exporting class lists:** See "Exported files".
- **Usage statistics:** To see how the extension is used.

## Exported files

| Format | Content | Where it is created and saved |
|--------|---------|-------------------------------|
| **PDF with QR codes** | School, class, teachers' names, students' names and email addresses, and a QR code with each student's username (the part of the email address before @) | Created in the browser, including the QR codes, and downloaded to the user's computer. The school's logo is fetched from Google Cloud Storage with the school's code in the address |
| **CSV** | Students' names and email addresses | Created in the browser and downloaded to the user's computer |
| **Google Docs** | School, class, teachers' names, and students' names and email addresses | Created in the user's own Google Drive, with the user's own Google account |
| **Google Sheets** | Students' and teachers' names and email addresses, and students' usernames | Created in the user's own Google Drive, with the user's own Google account |

For Google Docs and Google Sheets, the extension sends the content directly to Google's APIs. UBF Klasslistor keeps no copy of exported files. The user is responsible for storing, sharing and deleting them.

## Usage statistics

The extension sends events to Google Analytics 4 (Measurement Protocol):

| Event | Sent when | Content |
|-------|-----------|---------|
| `extension_opened` | The side panel is opened, also before the user is signed in | No details |
| `school_selected` | A school is selected | The school's code |
| `list_generated` | A class list has been fetched | The school's code, the name of the class or group and the number of classes |
| `export_pdf`, `export_csv`, `export_google_docs`, `export_google_sheets` | An export is finished | The school's code, the name of the class or group and the number of classes. For PDF, also whether QR codes are included |

Each event also contains a random ID, created for the installation and stored in the browser, and a fixed technical value for engagement time. The ID makes it possible to see that several events come from the same installation. It is not created from the user's account, and the extension does not send the user's name or email address to Google Analytics.

As with all web requests, Google also receives the computer's IP address and information about the browser when an event is sent. The events are sent to Google Analytics' global address, so they may be received outside the EU.

## Where is data stored?

UBF Klasslistor does not store class lists in a database or in the browser. The information remains in the source systems it is fetched from, such as Google Workspace.

| Storage | Data | Retention |
|---------|------|-----------|
| **Browser (memory)** | Schools, classes, the class list, access token and information about the signed-in user | While the side panel is open. The schools, classes and class list are also cleared when the user is signed out or denied access |
| **Browser (`chrome.storage.local`)** | Refresh token from UBF Auth API | Kept when Chrome is restarted. The session ends after 8 hours without use, and at the latest 7 days after sign-in. The token is then removed or replaced the next time the extension is used. It is also removed when the extension is removed |
| **Browser (`chrome.storage.local`)** | The random installation ID for usage statistics | Created when the first event is sent, and kept until the extension is removed |
| **Browser (`localStorage`)** | The user's choice of light or dark theme. Without a choice, the extension follows the computer's setting | Until the extension is removed |
| **The extension's Cloud Functions (memory)** | Schools and the classes' group addresses. No class members | Used for up to 5 minutes, then fetched again |
| **UBF Shared Workspace API (memory)** | Members of a class, and account information such as name and email address | Up to 5 minutes |
| **Firestore** `auth-sessions` (Google Cloud project `ubf-auth-api`, europe-north1) | The user's email address, Google account ID and session times, and, under a pseudonymous ID, membership in the Google Groups that decide role and schools | The session until 7 days after sign-in, and the group membership until 24 hours after it was last updated. They are then deleted automatically, normally within a day, and can be restored from backup for another 7 days |
| **Cloud Logging** (Google Cloud projects `ubf-student-list-generator`, `ubf-auth-api`, `ubf-data-platform` and `ubf-shared-workspace-api`) | Technical logs (see below) | 30 days |
| **Google Analytics 4** | The events in "Usage statistics" | According to the retention settings in UBF's Google Analytics property |

About the technical logs:
- Requests from the extension are logged with time, address, IP address and browser version. The address can contain the school's code.
- UBF Shared Workspace API logs the class's group address. When the same class is fetched again within a few minutes, for example for an export, or when a lookup fails, it can also log the email addresses of the students and teachers in the class. Their names are not logged.

Earlier versions of the service kept a copy of schools, groups and group members' email addresses in Firestore. That copy was deleted on November 20, 2026. A backup made the same day is kept in a storage bucket that is not public. It is set to be deleted automatically after 30 days, and can then be restored for another 7 days.

The Google token is cached by Chrome (`chrome.identity`).

## Third parties

| Service | Purpose | Data sent |
|---------|---------|-----------|
| **Google Identity (`chrome.identity`)** | Sign-in with Google Workspace | Handled by Chrome |
| **UBF Auth API** (`auth.digitalsupport.nu`, Google Cloud) | Sign-in, role and access to schools | Google token, and the refresh token when the session is renewed |
| **The extension's Cloud Functions** (Google Cloud, europe-north1) | Fetching schools, classes and class members | Token from UBF Auth API, the school's code and the class's group address |
| **UBF Data Platform** (Google Cloud, called by the Cloud Functions) | Source for schools and classes | The school's code |
| **UBF Shared Workspace API** (Google Cloud, called by the Cloud Functions) | Source for class members, from Google Workspace | The class's group address and the members' email addresses |
| **Google Docs API** | Export to Google Docs | Google token and the content of the document |
| **Google Sheets API** | Export to Google Sheets | Google token and the content of the spreadsheet |
| **Google Cloud Storage** (`storage.googleapis.com/ubf-school-logos`) | School logo in a PDF | The school's code |
| **Google Analytics 4** (`www.google-analytics.com`) | Usage statistics | The events in "Usage statistics" |

All communication is encrypted via HTTPS. No data is sold.

## Permissions

The extension requests the following Chrome permissions:
- **identity:** To sign in with the Google account in Chrome, and to create files in Google Docs and Google Sheets
- **storage:** To keep the user signed in between sessions, and to store the random installation ID for usage statistics
- **sidePanel:** To display the extension in the Chrome side panel

The extension requests the following Google scopes:
- **`openid`, `email` and `profile`:** To identify the user at sign-in
- **`drive.file`:** Access to files in Google Drive that the extension has created
- **`documents`:** To create class lists in Google Docs
- **`spreadsheets`:** To create class lists in Google Sheets

Google's `documents` and `spreadsheets` scopes technically also cover the user's other documents and spreadsheets. The extension only uses them for the files it creates itself.

The extension has no host permissions, and does not request access to web page content, tabs, browsing history, bookmarks or downloads. The keyboard shortcut Alt+K opens the extension.

The extension can only connect to the following addresses:
- **`https://auth.digitalsupport.nu`:** UBF Auth API, for sign-in
- **`https://europe-north1-ubf-student-list-generator.cloudfunctions.net`:** The extension's Cloud Functions
- **`https://docs.googleapis.com`:** Export to Google Docs
- **`https://sheets.googleapis.com`:** Export to Google Sheets
- **`https://storage.googleapis.com`:** School logos for PDF export
- **`https://www.google-analytics.com`:** Usage statistics

## Access control

- The extension requires sign-in with a Göteborgs Stad Google Workspace account with the role staff. Students and blocked accounts are denied access
- The Cloud Functions check the user's token for every request, and only return schools and classes that the user has access to

## Your rights

As a data subject you have the right to:
- Request information about what data is processed
- Request correction of incorrect data
- Request deletion of data (contact UBF support)

## Contact

For questions about this privacy policy, contact Utbildningsförvaltningen Göteborgs Stad.

## Changes

We may update this policy as needed. Changes will be published on this page.

---

**Developer:** Utbildningsförvaltningen Göteborgs Stad  
**Support:** [ServiceNow - UBF](https://intraservice.service-now.com/ubf)
