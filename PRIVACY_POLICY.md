# Queueline Privacy Policy

**Effective date:** December 24, 2026  
**Developer:** Foxhound Labs  
**Apps covered:** Queueline for Android (`com.foxhoundlabs.queueline`) and Queueline Web / PWA  
**Contact:** `support.foxhoundlabs@gmail.com`

> **Summary:** Queueline is an ad-free, offline-first podcast player. You do not need an account to listen or download podcasts. We never show ads, never sell your data, and disable the Google Advertising ID on Android. Optional Google Sign-In is used solely to sync your podcast library across your own devices.

---

## 1. Data Stored Locally on Your Device (No Account Required)

By default, Queueline stores your podcast subscriptions, episode metadata, playback positions, Up Next queue, downloaded audio files, app settings, and local crash/diagnostic logs exclusively on your own device (Room SQLite, Android DataStore, and private app storage on Android; browser storage and Cache API on Web).

Even if you enable Cloud Sync, the following remain **strictly local on your device** and are never uploaded to our servers:
- Downloaded podcast audio files (MP3/AAC) and compressed offline files
- On-device crash logs, download queue diagnostics, and install diagnostics (unless you explicitly choose to attach diagnostics to a bug report)
- Home screen launcher icon preferences, widget artwork caches, and Google Play rating prompt eligibility timers

---

## 2. Optional Google Sign-In & Cloud Sync (Firebase)

Signing in with Google in **Settings → Google Sync** is completely optional. If you choose to sign in, Queueline uses **Firebase Authentication** and **Google Cloud Firestore** to sync your library across your devices:

- **Account Information:** Your Firebase User ID (UID), verified Google email address, and display name/profile photo are used solely to authenticate your session and isolate your private cloud data.
- **Synced Library & Preferences:** Stored privately under `/users/{yourUid}` and locked by Firestore security rules so only your verified account can access your records:
  - Subscribed podcast RSS feed URLs, titles, authors, artwork URLs, and categories
  - Episode playback positions and played/completed status
  - Ordered Up Next queue episode IDs
  - Synced offline download manifest (episode IDs and public audio URLs so your other signed-in devices can download the same episodes directly — audio files are never uploaded)
  - App settings (brightness & colour theme, font, display size, layout, playback speed, skip intervals, sleep timer default, download retention/network/storage preferences, background refresh interval, and any Car Mode Bluetooth device names you configure)

All Cloud Sync traffic is encrypted in transit via HTTPS/TLS. You can sign out anytime from Settings or request permanent deletion via our [Account & Data Deletion](./ACCOUNT_DELETION.md) process.

---

## 3. Anonymous, Privacy-First Usage Analytics

Queueline collects limited, anonymous product analytics via **Firebase Analytics (Android)** and a first-party server relay to **Google Analytics 4 (Web)** solely to understand high-level feature usage (such as screen views, episode play/completion/download counts, show subscribe/unsubscribe counts, search/OPML usage, setting category changes, and rating prompt triggers) so we can improve the app.

- **No Ads & Advertising ID Disabled:** Queueline contains zero advertising SDKs. On Android, we explicitly strip `com.google.android.gms.permission.AD_ID` and disable Advertising ID collection, App-Set/SSAID collection, and all ad storage, ad user data, and ad personalization signals (Consent Mode v2 denied).
- **No Personal Identifiers Logged:** Queueline never calls `setUserId` and enforces an allowlist and PII filter that drops email addresses, user IDs, tokens, and Bluetooth device names before any event is sent.
- **Web Do Not Track:** Queueline Web respects the browser *Do Not Track* (`DNT`) setting.

---

## 4. User-Submitted Bug Reports

Sending a bug report from **Settings → Report a bug** is voluntary. Reports contain the title, category, description, optional reproduction steps, app platform/version, and—only if you opt in—non-sensitive technical diagnostics (such as screen size, theme/layout settings, or crash details you include).

Reports are sent through Queueline's server (or temporarily queued in Firestore when offline) to our issue tracker so Foxhound Labs can investigate and fix bugs. Please avoid including sensitive personal information in bug descriptions.

---

## 5. Third-Party Podcast Feeds, Directories & Platform Services

| Service | Purpose | Data Handled |
| :--- | :--- | :--- |
| **Third-Party Podcast Hosts & RSS Feeds** | Loading show episodes, cover art, and streaming/downloading audio | Connects to the podcast publisher's server (directly on Android, or via Queueline Web's stateless HTTPS audio proxy), which receives standard web request metadata (IP address, User-Agent) under that publisher's own privacy policy. Publishers may also embed ads inside their own audio files. |
| **Apple iTunes Search API** | Searching public podcast directories | Search terms entered in the Add Podcasts search box. |
| **Google Firebase (Auth, Firestore, Analytics)** | Optional Cloud Sync & anonymous product analytics | Account identity & synced library (only if signed in); anonymous app interaction events without Advertising ID. |
| **Google Play In-App Review (Android)** | Optional app rating prompt | Handled directly by Google Play Services under Google's Privacy Policy. |

---

## 6. Android Permissions Explained

- **Internet & Network State:** Fetch podcast RSS feeds, artwork, audio streams/downloads, and optional Cloud Sync.
- **Media Playback Foreground Service & Notifications:** Keep audio playing reliably in the background, on the lock screen, and on Android Auto.
- **Bluetooth (`BLUETOOTH_CONNECT`) — Optional:** Requested only if you enable Car Mode Bluetooth auto-launch, used solely on-device to recognize your selected car stereo.
- **Run at Startup (`RECEIVE_BOOT_COMPLETED`):** Restores your scheduled background RSS feed refresh after your phone restarts.

---

## 7. Data Retention, Security & Your Choices

- **No Data Selling or Ad Sharing:** We never sell your personal data or share it with data brokers or ad networks.
- **Local Deletion:** Uninstall Queueline or clear app storage in Android settings (or clear site data on Web) to delete all local data immediately.
- **Cloud Account & Data Deletion:** Request permanent deletion of your Firebase Authentication account and all Cloud Firestore data anytime — see [`ACCOUNT_DELETION.md`](./ACCOUNT_DELETION.md) or `/account-deletion`.
- **Regional Privacy Rights (UK GDPR, EU GDPR, CCPA):** Email `support.foxhoundlabs@gmail.com` to request access, correction, export (OPML export is also built into Settings), or deletion of your data.

---

## 8. Children's Privacy

Queueline is intended for general audiences aged **13 and older** and does not knowingly collect personal data from children under 13.

---

## 9. Changes & Contact

Updates to this Privacy Policy will be posted with a new effective date. Contact **Foxhound Labs** at **`support.foxhoundlabs@gmail.com`** with any questions.
