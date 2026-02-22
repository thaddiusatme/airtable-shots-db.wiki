# YouTube Import CLI

`import_watch_later.py` imports videos from a YouTube playlist (typically Watch Later) into the Airtable Videos table, including channel metadata, thumbnails, and optional transcripts.

## Prerequisites

- Google Cloud project with YouTube Data API v3 enabled
- OAuth2 credentials (`client_secret.json`) for installed application
- Airtable API key with `data.records:read` and `data.records:write` scopes

## Environment Variables

```env
AIRTABLE_API_KEY=patXXXXXXXXXXXXXX
AIRTABLE_BASE_ID=appXXXXXXXXXXXXXX
GOOGLE_CLIENT_SECRET_FILE=client_secret.json
```

## Usage

```bash
# Import up to 10 videos from Watch Later
python import_watch_later.py --max-items 10

# Import from a specific playlist
python import_watch_later.py --playlist-id PLxxxxxxxx --max-items 5

# List available playlists first
python scripts/list_my_playlists.py
```

## What It Does

For each video in the playlist:

1. **Extracts metadata** from YouTube Data API: title, video ID, channel ID, channel title, thumbnail URL
2. **Upserts the Channel record** in Airtable (finds by channel ID, creates if missing)
3. **Upserts the Video record** in Airtable (finds by video ID, creates if missing)
4. **Sets fields:** Video Title, Video ID, Platform (YouTube), Video URL, Thumbnail URL, Thumbnail (Image), Channel link, Triage Status (Queued)
5. **Optionally fetches transcripts** via `youtube-transcript-api` (subject to IP blocking)

## Key Functions

- `upsert_channel(channel_id, channel_title)` — Find or create Channel record
- `upsert_video(video_id, title, channel_record_id, thumbnail_url)` — Find or create Video record
- `upsert_video_with_transcript(video_id, transcript_text, language)` — Add transcript to existing record
- `fetch_transcript(video_id)` — Fetch transcript via youtube-transcript-api

## Known Issues

- **IP Blocking** — YouTube blocks transcript API requests from some IPs. The Chrome extension was built specifically to work around this limitation. See `docs/IP_BLOCKING_ROOT_CAUSE_ANALYSIS.md`.
- **YouTube Playlist Auth** — GitHub Issue #5 tracks authentication issues with playlist import.
