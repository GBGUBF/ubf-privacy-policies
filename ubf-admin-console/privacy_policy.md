# Privacy Policy - UBF Adminverktyg

**Last updated:** December 9, 2026 (applies to version 1.18.0 and later)

## Overview

UBF Adminverktyg is a Chrome extension developed for Utbildningsförvaltningen Göteborgs Stad (UBF) to give IT support staff tools for account administration. It opens in the Chrome side panel and has three tools:

| Tool | What it does |
|------|--------------|
| **Two-factor authentication (2FA)** | Looks up a Google Workspace account, moves it to the organizational unit "Ej 2fa" and emails 2FA setup instructions to the account |
| **Limbo** | Looks up a suspended account in the /Limbo organizational unit and temporarily unsuspends it for 14 days |
| **Device information** | Reads device details from the open ServiceNow page and looks up the assigned user's contact details in MMD |

Only staff with an admin or support role can use the tools.

## What data is collected?

**About the signed-in user:**
- Email address, name and profile, through the Google scopes `openid`, `userinfo.email` and `userinfo.profile` (for sign-in)
- Role (admin or support), as determined by UBF Auth API from Google Groups membership (for access control)

**About the account being handled, from Google Workspace (Admin SDK):**
- 2FA tool: name, email address, organizational unit and whether 2FA is enabled
- Limbo tool: name, email address, organizational unit, whether the account is suspended, the suspension reason and the last sign-in time

**From the open ServiceNow page (`*.service-now.com`):**
- The device's serial number, anti-theft tag, model, status, hardware type, owner, unit and assigned user (name and username), and whether the user is a student or staff member

**From MMD005 and MMD006 (Göteborgs Stad's master data):**
- Student: private email address and phone number
- Staff: work email address and mobile phone number

## What data is NOT collected?

- No browsing history
- No content from web pages other than ServiceNow. The extension reads only the active tab, only when the user starts the device lookup, and only if the tab is an HTTPS page on `service-now.com`
- No activity tracking or analytics
- No cookies

## How is the data used?

Data is used **only** for:
- **Sign-in:** The extension gets a Google token through `chrome.identity` and exchanges it for a token from UBF Auth API (`auth.digitalsupport.nu`). Only that token is sent to the extension's Cloud Functions, never the Google token.
- **2FA:** The account is moved to the organizational unit "Ej 2fa", and the account and its original organizational unit are saved in Firestore. A scheduled job moves the account back once 2FA has been enabled. The setup instructions are emailed to the account via Infobip.
- **Limbo:** The account is unsuspended and moved to `/Limbo/Tillfälligt återställda`. The unsuspension is saved in Firestore, and a scheduled job suspends the account and moves it back to its original organizational unit after 14 days.
- **Device information:** The data from ServiceNow and MMD is shown in the side panel, where it can be edited. Sending a message to the user has no backend yet, so nothing is sent.

Every action that changes something is confirmed by the user before it is carried out.

## Where is data stored?

| Storage | Data | Retention |
|---------|------|-----------|
| **Browser (`chrome.storage.local`)** | Refresh token from UBF Auth API | Until the session expires or the extension is removed |
| **Browser (memory)** | Access token from UBF Auth API and the tools' search results | While the side panel is open |
| **Browser (`localStorage`)** | Light or dark mode preference | Until the extension is removed |
| **Firestore** `moved-users` (Google Cloud project `ubf-admin-console`, region europe-west1) | Email address, original organizational unit, time and who moved the account | Until 2FA is enabled and the account has been moved back |
| **Firestore** `reactivated-limbo-users` (same project and region) | Email address, original organizational unit, time, expiry time and who unsuspended the account | Until the account is suspended again after 14 days |
| **Cloud Logging** | Events per action. Accounts are logged only as a pseudonym (a shortened SHA-256 hash of the email address), never by email address | According to the project's log retention |

The Google token is cached by Chrome (`chrome.identity`). Data from ServiceNow and MMD is not stored, neither in the extension nor in the backend. Credentials for MMD and Infobip are kept in Google Secret Manager.

## Third parties

| Service | Purpose | Data sent |
|---------|---------|-----------|
| **Google Identity (`chrome.identity`)** | Sign-in with Google Workspace | Handled by Chrome |
| **UBF Auth API** (`auth.digitalsupport.nu`, Google Cloud) | Authentication and access control | Google token |
| **UBF Adminverktyg Cloud Functions** (Google Cloud, europe-north1) | The tools' backend | Token from UBF Auth API, the email address looked up |
| **Google Admin SDK Directory API** (called by the Cloud Functions) | Looking up, moving, unsuspending and suspending accounts | Email address, organizational unit |
| **MMD005 and MMD006** (Göteborgs Stad, called by the Cloud Functions) | Contact details for students and staff | Email address |
| **Infobip** (called by the Cloud Functions) | Emailing 2FA setup instructions | Recipient's email address and the instruction text |
| **ServiceNow** (`*.service-now.com`) | Source of device details | Nothing is sent; the extension only reads the page |

The extension can only connect to UBF Auth API and its own Cloud Functions (`connect-src` in the manifest's Content Security Policy). All communication is encrypted via HTTPS. No data is sold or shared with other parties.

## Permissions

The extension requests the following permissions:
- **identity:** To authenticate with Google Workspace and UBF Auth API
- **storage:** To keep the user signed in between sessions
- **sidePanel:** To display the interface in the Chrome side panel
- **activeTab:** To read the active tab when the user starts the device lookup
- **scripting:** To run the device lookup in the ServiceNow page
- **Host permission `https://*.service-now.com/*`:** To read the ServiceNow page

## Access control

- The extension is restricted to IT staff with an admin or support role
- Authentication is handled via Google Workspace and UBF Auth API
- Access is controlled through Google Groups membership

## Your rights

As a data subject you have the right to:
- Request information about what data is processed
- Request correction of incorrect data
- Request deletion of data (contact system administrator)

Users of the extension can remove it at any time, and revoke its access in their Google account settings.

## Contact

For questions about this privacy policy, contact Utbildningsförvaltningen Göteborgs Stad.

## Changes

We may update this policy as needed. Changes will be published on this page.

---

**Developer:** Utbildningsförvaltningen Göteborgs Stad  
**Support:** [ServiceNow - UBF](https://intraservice.service-now.com/ubf)
