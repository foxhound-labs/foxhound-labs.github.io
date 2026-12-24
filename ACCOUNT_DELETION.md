# Queueline Account & Data Deletion

**App:** Queueline (`com.foxhoundlabs.queueline` & Web / PWA)  
**Developer:** Foxhound Labs  
**Updated:** December 24, 2026  
**Contact:** `support.foxhoundlabs@gmail.com`

> **Never signed in to Google Sync?** Queueline does not store any account or cloud data for you—everything stays strictly on your device. Uninstall the app (or clear browser site data on Web) to remove all local data immediately.

---

## How to Request Deletion of Your Queueline Account & Cloud Data

If you signed in with Google to use Queueline's optional Cloud Sync, you can request permanent deletion of your Queueline account and all associated cloud data anytime:

1. Email **`support.foxhoundlabs@gmail.com`** from the **Google email address** associated with your Queueline sign-in.
2. Use the subject line: `Queueline Account & Data Deletion Request`.
3. Specify whether you want **full account and cloud data deletion** (default) or **partial cloud data deletion** (for example, deleting your synced library while keeping your sign-in).

---

## What Data Is Deleted

Once we confirm your request matches your Queueline account, we permanently delete:

- **Firebase Authentication Account:** Your Queueline authentication record (UID, email link, and display profile reference). *(This only removes your Queueline sign-in and does not affect your Google account.)*
- **Cloud Firestore Synced Library (`/users/{uid}`):**
  - All synced podcast RSS feed subscriptions
  - All episode playback positions and played history
  - Your synced Up Next queue order
  - All synced offline download manifest entries
  - All synced app settings and Car Mode Bluetooth device preferences
  - Any user-linked bug report records stored under your account

---

## Deleting Local Data on Your Device

Downloaded podcast audio files and local caches live strictly on your device:
- **Android:** Sign out in **Settings → Google Sync**, then uninstall Queueline or go to **App info → Storage → Clear storage**.
- **Web / PWA:** Sign out in **Settings → Google Sync** and clear site storage for Queueline in your browser settings.

---

## Processing Timeline & Non-Personal Exceptions

- **Timeline:** Requests are acknowledged promptly and permanently completed within **30 days** (typically within 7 days).
- **Non-Personal Exceptions:** Anonymous, aggregated analytics in Google Analytics 4 are not linked to your email or user ID and contain no personal account data. If you previously submitted a bug report that was relayed to our issue tracker without personal details, it remains anonymized; if you inadvertently included personal information in a bug report, mention it in your email and we will remove it as well.

See [`PRIVACY_POLICY.md`](./PRIVACY_POLICY.md) (or `/privacy`) for full privacy details.
