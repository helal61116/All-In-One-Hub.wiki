Welcome to the All-In-One-Hub wiki!
# Privacy Policy for Cow Farm Manager: Dairy & Cattle

**Effective Date:** October 20, 2026  
**Last Updated:** October 20, 2026

Welcome to **Cow Farm Manager: Dairy & Cattle** ("we," "our," or "the App"). We are firmly committed to protecting your privacy and ensuring your farm data remains secure, confidential, and in your full control.

---

## 1. Summary (Offline-First Guarantee)

- **100% Offline Storage**: All cattle profiles, lactation curves, milk yields, sales ledger, breeding records, health history, and financial statements are stored locally in an encrypted SQLite database on your device.
- **No Cloud Accounts or Telemetry**: We do not require account registration, passwords, or emails to manage your herd.
- **Zero Data Selling**: We will never sell, rent, trade, or transfer your farm data to any third-party advertisers, brokers, or external entities.

---

## 2. Information We Collect

### A. Farm Data (Stored Exclusively on Your Device)
- Herd Inventory: Cow Ear Tag ID, Name, Breed, Weight, Date of Birth, Gender, Sire/Dam Lineage.
- Milk Production: Daily morning, afternoon, evening yields and commercial bulk sales.
- Breeding & Gestation: Insemination logs, sire/bull IDs, expected calving dates, pregnancy checks.
- Health & Treatment: Vaccination records, medical treatments, medication withholding periods.
- Financial Accounting: Income streams, categorized expenses, profit/loss ledger.

*None of this data leaves your local device unless you explicitly initiate an encrypted backup to your own personal Google Drive account.*

### B. Third-Party Services & Automated Data Collection

The App integrates trusted third-party SDKs that may collect technical information solely for ad serving and payment processing:

#### 1. Google Mobile Ads (AdMob)
- **Purpose**: Displays non-intrusive banner and interstitial advertisements to support ongoing free development.
- **Data Collected**: Device identifiers (Android Advertising ID / IDFA), IP address, app performance metrics, crash logs, and general geographic location.
- **AdMob Privacy Policy**: [https://policies.google.com/technologies/ads](https://policies.google.com/technologies/ads)
- **Opt-Out / Removal**: Users can completely and permanently remove all advertisements through our one-time **Remove Ads** in-app purchase ($99.00 USD).

#### 2. Google Play In-App Billing (Google Play Store)
- **Purpose**: Facilitates secure one-time purchases (e.g., lifetime Remove Ads).
- **Data Collected**: Google handles all credit card details, billing addresses, and payment authentication. We only receive purchase entitlement tokens and order status confirmations from Google Play.
- **Google Play Privacy Policy**: [https://policies.google.com/privacy](https://policies.google.com/privacy)

---

## 3. Permissions Requested & Why

| Permission | Android Identifier | Purpose |
| :--- | :--- | :--- |
| **In-App Billing** | `com.android.vending.BILLING` | Enables secure one-time in-app purchases through Google Play Billing. |
| **Internet Access** | `android.permission.INTERNET` | Loads Google AdMob advertisements and connects to Google Play store servers for IAP validation. |
| **Network State** | `android.permission.ACCESS_NETWORK_STATE` | Checks network availability before attempting ad or store connection. |

---

## 4. Google Drive Cloud Backups

When you use the **Google Drive Backup** feature in Settings:
- The app generates a local encrypted JSON backup file and opens the official Android system share sheet.
- The file is transferred directly between your device and your personal Google account.
- We have no access to your Google credentials, Drive files, or backup storage.

---

## 5. Children's Privacy

Cow Farm Manager is a professional agricultural and business management application intended for dairy farmers, herdsmen, and livestock operators aged 18 and older. The App does not knowingly collect or solicit personal information from children under the age of 13.

---

## 6. How to Delete Your Data

Because your farm records are stored locally:
- You can clear all data anytime by navigating to your device's **Settings > Apps > Cow Farm Manager > Storage > Clear Data**.
- Uninstalling the application completely deletes the local SQLite database and all cached records from your device.

---

## 7. Changes to This Privacy Policy

We may update this Privacy Policy periodically. Any modifications will be posted within the application and published on this page with an updated "Last Updated" date.

---

## 8. Contact Us

If you have questions, feedback, or concerns regarding this Privacy Policy or your data, please contact:

- **Developer / Support:** Cow Farm Manager Support Team  
- **Email:** support@cowfarmmanager.com *(or your developer email)*  
- **App Package Name:** `com.cowfarm.app.cow_farm_manager`
