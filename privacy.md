---
title: Privacy Policy
permalink: /privacy/
---

# Privacy Policy — FReader

Last updated: 2026-12-13

FReader is an offline-first e-book reader. We do not operate backend servers, do not require user accounts, do not display ads, and do not collect, sell, or share personal data or analytics.

## Data stored on your device
- Imported books, book covers, library metadata, reading progress and statistics, bookmarks, highlights and notes, imported fonts, dictionaries, voice packs, and app preferences are stored locally on your device.
- If you link a folder from your device or from Files (including iCloud Drive), FReader accesses only the folder you explicitly select through the system document picker.
- Passwords for WebDAV servers and OPDS catalogs and translation API keys are kept in the system Keychain (iOS) or Keystore (Android) and are never included in backup exports.

## Sync and cloud sources (optional)
- **Sync**: if you turn on sync in Settings, your reading positions and reading time, bookmarks, highlights and notes, favorites, ratings, collections, and book deletions — and, depending on your settings, book files and covers — are stored in the storage you choose: a hidden app folder in your iCloud Drive, the app data folder of your Google Drive (after you sign in with your Google account; FReader requests access only to this app-specific folder), or your own WebDAV server. The data goes directly from your device to that storage; we have no access to it. You can clear it from Settings at any time.
- **Cloud sources**: when you add a WebDAV server as a library source, FReader lists the folder you choose and downloads book files from it when you open a book, and over Wi-Fi to fetch covers and metadata.
- **Device clock check**: to resolve sync conflicts correctly, FReader reads the `Date` header of HTTPS responses it already receives. With iCloud sync, if no such response arrived within the last 24 hours, it sends one request to raw.githubusercontent.com (the voice-pack manifest). The request contains no personal data beyond what any HTTPS request reveals, such as your IP address.

## Network requests initiated by you
FReader connects to external services only when you trigger a specific feature:
- **OPDS catalogs**: requests are sent directly to the OPDS catalog servers you browse or add.
- **Cover search**: book titles, authors, or ISBNs are sent to your configured OPDS catalogs, Google Books API, and Open Library API to retrieve book cover images.
- **Translation**: depending on your selected provider in Settings, selected text is either translated locally on your device (Apple Translation on iOS / Google ML Kit on Android) or sent directly to the online translation service you chose (Google Translate, DeepL API, or your configured OpenAI-compatible API endpoint). With Google ML Kit the text stays on the device, but ML Kit may send Google diagnostic and usage information about the feature under its own terms.
- **Voice packs**: AI voices are downloaded from github.com/freader-public/tts-packs, or from a web address you enter.
- **Dictionaries**: dictionaries from the built-in catalog are downloaded from freedict.org and gitlab.com, or from a web address you enter.

Each third-party service is governed by its own privacy policy.

## Contact
If you have questions about this policy, email freader.dev@gmail.com or open an issue at https://github.com/freader-public/freader-public.github.io/issues.
