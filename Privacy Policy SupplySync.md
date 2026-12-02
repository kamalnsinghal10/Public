# Privacy Policy for SupplySync

**Effective Date:** December 1, 2026  
**Application Name:** SupplySync (`com.fintratech.supplysync`)  
**Developer Contact:** kamalnsinghal10@gmail.com  

---

## 1. Overview

SupplySync is an offline-first kitchen inventory, recipe costing (COGS), batch production, and supplier purchase order application designed for bakeries, cafés, and cloud kitchens. Your privacy is central to how SupplySync works: we do **not** operate user accounts, cloud tracking servers, behavioral analytics, or third-party advertising networks.

---

## 2. Information Stored on Your Device

All business records you enter into SupplySync—including ingredients, suppliers, finished products, recipes, production batch logs, purchase orders, and app preferences—are stored **locally on your Android device** inside a private SQLite database (Room) and `SharedPreferences`.

- **No Cloud Collection by Developer:** We do not collect, transmit, read, or sell your inventory, recipes, supplier pricing, or sales margin data on any developer-controlled server.
- **Android System Backup:** If your device has Android Auto Backup enabled in your Google account settings, Android may back up your local app database using Google's encrypted device backup framework. You can disable this anytime in Android device settings.

---

## 3. Permissions Used

SupplySync requests only the minimum permission required for optional user-enabled alerts:

- **`POST_NOTIFICATIONS` (Android 13+, Optional):** Requested only when you toggle **Daily Low-Stock Alerts** on inside the Orders tab. Used solely to schedule local on-device WorkManager notifications reminding you when ingredients or finished products fall at or below your configured reorder par levels.
- **No Camera, Location, Contacts, or Broad Storage Permissions:** SupplySync does not request `READ_EXTERNAL_STORAGE`, `READ_MEDIA_IMAGES`, location, microphone, or contacts permissions.

---

## 4. User-Initiated File Exports & Sharing

When you tap **Share PDF**, **Share via WhatsApp / Text**, or **Export Cost & Stock CSV**, SupplySync generates a temporary file inside the app's private cache directory (`FileProvider`) and opens Android's standard share sheet. Files are shared strictly to the recipient app or contact you explicitly choose.

---

## 5. In-App Subscriptions (Google Play Billing)

Optional upgrades to **SupplySync Pro** (`supplysync_pro_monthly` and `supplysync_pro_annual`) are processed securely through **Google Play Billing** (`com.android.billingclient`).

- Payment credentials, credit cards, and billing addresses are handled exclusively by Google Play and are never visible to or stored by SupplySync.
- SupplySync receives only purchase entitlement confirmation and SKU status from Google Play Services to unlock Pro features on your device.
- Please review [Google's Privacy Policy](https://policies.google.com/privacy) for details on how Google Play processes transactions.

---

## 6. Data Retention & Deletion

Because all operational data is stored locally on your device:

- You can edit or delete individual ingredients, products, suppliers, and recipes inside the app at any time.
- Uninstalling SupplySync or choosing **Clear Storage / Clear Data** in Android Settings permanently deletes all local application data from your device.

---

## 7. Children's Privacy

SupplySync is a commercial kitchen and business operations utility and is not directed at children under the age of 13. We do not knowingly collect personal information from children.

---

## 8. Changes to This Privacy Policy

We may update this Privacy Policy from time to time to reflect app improvements or legal requirements. Updates will be posted on this page with an updated effective date.

---

## 9. Contact Us

If you have questions about this Privacy Policy or data handling in SupplySync, please contact:

- **Email:** kamalnsinghal10@gmail.com
