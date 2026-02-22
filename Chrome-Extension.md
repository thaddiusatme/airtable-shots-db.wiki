# Chrome Extension

A Manifest V3 Chrome extension that extracts YouTube video transcripts directly from the browser and saves them to Airtable.

## Why a Chrome Extension?

YouTube's transcript API aggressively blocks server-side requests (IP blocking). The Chrome extension bypasses this by extracting transcripts from the DOM using the user's authenticated browser session — the same approach used by the Glasp extension.

## Features

- **DOM-based transcript extraction** with 5 fallback strategies for finding the transcript panel
- **Auto-creates video records** in Airtable if the video hasn't been imported via CLI
- **Grabs thumbnails** automatically using predictable YouTube thumbnail URLs
- **Links Channel records** by extracting channel info from the YouTube page and upserting in Airtable
- **Settings page** for managing Airtable credentials (API Key + Base ID)
- **Test Connection** button to verify credentials before saving

## File Structure

```
chrome-extension/
├── manifest.json     # Manifest V3 config, permissions, content scripts
├── content.js        # Injected into YouTube pages — extracts transcript + channel info
├── popup.html        # Extension popup UI
├── popup.js          # Popup logic, Airtable API calls, channel upsert
├── settings.html     # Credential management page
├── settings.js       # Save/load/test/clear credentials via chrome.storage.sync
└── README.md         # Detailed extension documentation
```

## Data Flow

```
YouTube Page DOM
      │
      ├── Video ID, Title (from URL + page)
      ├── Transcript segments (from transcript panel)
      ├── Channel name, ID, URL (from owner element)
      │
      ▼
popup.js
      │
      ├── upsertChannel() → Airtable Channels table
      ├── Find or create Video record → Airtable Videos table
      │     Fields: Title, ID, URL, Platform, Thumbnail, Channel link,
      │             Transcript, Language, Source
      └── Done ✓
```

## Installation

1. Go to `chrome://extensions/`
2. Enable Developer Mode
3. Click "Load unpacked" → select the `chrome-extension/` folder
4. Click the extension icon → Settings → enter your Airtable API Key and Base ID

## Related Issues

- [#6](https://github.com/thaddiusatme/airtable-shots-db/issues/6) — Core implementation
- [#7](https://github.com/thaddiusatme/airtable-shots-db/issues/7) — Settings page (closed)
- [#8](https://github.com/thaddiusatme/airtable-shots-db/issues/8) — Partial transcript bug (open)
- [#9](https://github.com/thaddiusatme/airtable-shots-db/issues/9) — Transcript Source field (closed)
- [#10](https://github.com/thaddiusatme/airtable-shots-db/issues/10) — Thumbnail extraction (closed)
- [#11](https://github.com/thaddiusatme/airtable-shots-db/issues/11) — Channel linking (closed)
