# Privacy Policy for CashFlow Compass

**Effective Date:** December 4, 2026  
**Developer:** CashFlow Compass  
**Contact Email:** KAMALNSINGHAL10@gmail.com  

CashFlow Compass ("we," "our," or "the App") is committed to protecting your financial privacy. This Privacy Policy explains what information is processed when you use the CashFlow Compass Android application, how it is stored on your device, and what limited data third-party Google services process for advertising and subscription billing.

---

## 1. Local-First Financial Data (No Account or Cloud Upload Required)

- **Financial Statements & Entries:** All personal financial statement items (Earned Income, Passive Income, Monthly Expenses, Cash-Flowing Assets, Liabilities, notes, portfolios, and monthly Freedom Ratio snapshots) are stored **locally on your device** in a private application SQLite database (Room) and Preferences DataStore.
- **No Bank Logins Required:** You do not need to create an account or connect bank credentials to use CashFlow Compass. Automated bank and brokerage syncing connectors (Plaid / Salt Edge) are currently **Coming Soon** and inactive in this release; no banking credentials or account tokens are collected or transmitted.
- **On-Device Encryption:** Financial statement snapshots and cached subscription entitlement state are sealed locally on your device using **Android Keystore AES-256-GCM** encryption where supported by device hardware.
- **Cloud Backup Exclusion:** Keystore-bound encrypted vault files (`statement_vault.enc`, `entitlement_cache.enc`) are explicitly excluded from Android Auto Backup and device-to-device data extraction rules so encrypted secrets are never transferred in unrecoverable form.

---

## 2. Biometric App Lock

- If you enable **Biometric App Lock** inside Onboarding or the Security tab, authentication is handled locally by the Android operating system (`androidx.biometric.BiometricPrompt` using fingerprint, face unlock, or your device PIN/pattern).
- CashFlow Compass **never** accesses, collects, stores, or transmits raw biometric templates or hardware sensor data.

---

## 3. In-App Subscriptions (Google Play Billing)

- CashFlow Compass offers optional paid upgrades (**Freedom Pro** monthly and annual subscriptions, including a 7-day free trial where eligible) processed exclusively through **Google Play Billing**.
- We do **not** receive or store your credit card, debit card, or billing address details. Google Play processes all payments under the [Google Privacy Policy](https://policies.google.com/privacy).
- The App receives anonymous subscription status/product identifiers and purchase tokens from Google Play solely to verify active Pro entitlements and restore purchases across installs.

---

## 4. Advertising (Google AdMob — Free Tier Only)

- In the **Free** (ad-supported) tier, CashFlow Compass uses the **Google Mobile Ads SDK (AdMob)** to display an adaptive banner ad on the Statement screen and optional user-initiated rewarded video ads (e.g., to unlock a complimentary export or a single What-If Simulator session).
- **Pro Suppression:** Users with an active Freedom Pro subscription have all ads hidden and suppressed; no ad requests are made while Pro is active.
- When ads are enabled on the Free tier, Google AdMob may automatically collect device and usage signals—such as your Android Advertising ID, coarse IP-based location, device model, OS version, app interaction events, and crash/diagnostic telemetry—to serve and measure ads in accordance with the [Google Privacy Policy](https://policies.google.com/privacy) and [Google Advertising Technologies](https://policies.google.com/technologies/ads).
- You can reset or opt out of personalized ads at any time via **Android Settings > Privacy > Ads** (or Google Settings > Ads).

---

## 5. Exporting Statements (PDF & CSV)

- When you tap **Export PDF** or **Export CSV**, CashFlow Compass generates the file locally inside private app cache storage and opens the standard Android Share Sheet using a scoped `FileProvider` URI.
- Files are only shared with external apps or recipients you explicitly choose.

---

## 6. Permissions Used

CashFlow Compass requests only the minimum permissions strictly required:
- `INTERNET` and `ACCESS_NETWORK_STATE`: Used for Google Play Billing verification and Free-tier Google AdMob delivery.
- `USE_BIOMETRIC`: Used locally when you opt in to Biometric App Lock.

We do **not** request camera, microphone, contacts, SMS, call log, precise GPS location, or broad external storage permissions.

---

## 7. Data Retention & Deletion

- Because your financial statement data resides locally on your device, you maintain full control over it at all times.
- You can reset your statement inside the app, clear app storage in **Android Settings > Apps > CashFlow Compass > Storage & cache > Clear storage**, or uninstall the App to permanently remove all local financial entries and preferences.
- To cancel or manage a Freedom Pro subscription, visit **Google Play Store > Payments & subscriptions > Subscriptions**.

---

## 8. Children's Privacy

CashFlow Compass is a personal finance utility designed for adults and is **not** directed to children under the age of 13 (or the applicable age of digital consent in your jurisdiction). We do not knowingly collect personal information from children.

---

## 9. Changes to This Privacy Policy

We may update this Privacy Policy from time to time as new features (such as optional future bank sync integrations) are introduced. Updated versions will be posted with a revised **Effective Date** before taking effect.

---

## 10. Contact Us

If you have any questions or privacy inquiries regarding CashFlow Compass, please contact:

- **Email:** KAMALNSINGHAL10@gmail.com
