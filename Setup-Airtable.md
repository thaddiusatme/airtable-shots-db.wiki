# Setup Airtable

`setup_airtable.py` creates a fully normalized Airtable base from scratch using the Airtable Schema API.

## What It Creates

**Base name:** "Video Swipe File"

### Channels Table
| Field | Type |
|-------|------|
| Channel Name | Single Line Text (primary) |
| Channel URL | URL |
| Platform | Single Select (YouTube, TikTok, Instagram, X, Other) |
| Channel Handle | Single Line Text |

### Videos Table
| Field | Type |
|-------|------|
| Video Title | Single Line Text (primary) |
| Video URL | URL |
| Video ID | Single Line Text |
| Channel | Linked Record → Channels |
| Platform | Single Select |
| Thumbnail URL | Single Line Text |
| Thumbnail (Image) | Attachment |
| Triage Status | Single Select (Queued, Done, Declined, Skipped) |
| Transcript (Full) | Long Text |
| Transcript Language | Single Line Text |
| Transcript Source | Single Select (youtube-transcript-api, youtube-web-ui-dom) |

### Shots Table
| Field | Type |
|-------|------|
| Shot Label | Single Line Text (primary) |
| Video | Linked Record → Videos |
| Shot Image | Attachment |
| Timestamp (sec) | Number |
| Timestamp (hh:mm:ss) | Single Line Text |
| Shot Function | Single Select (Hook, Proof, Payoff, B-roll, Transition, CTA, Other) |
| Shot Type | Single Select (Wide, Medium, Close-up, POV, OTS, Insert, Establishing, Screen, Drone, Other) |
| Camera Angle | Single Select (Eye-level, High, Low, Top-down, Dutch, Other) |
| Movement | Multiple Select (Static, Pan, Tilt, Push-in, Pull-out, Handheld, Gimbal, Zoom, Whip-pan, Other) |
| Lighting | Single Select (Natural-soft, Natural-hard, Studio-soft, Backlit, Mixed, Neon, Other) |
| Setting | Single Line Text |
| Subject | Single Line Text |
| On-screen Text | Long Text |
| Description (Manual) | Long Text |
| Tags | Multiple Select (talking-head, b-roll, text-overlay, transition, screen-recording) |
| AI Status | Single Select (Queued, Processing, Done, Error) |
| AI Description (Local) | Long Text |
| AI JSON | Long Text |

## Running

```bash
# Requires AIRTABLE_API_KEY and AIRTABLE_WORKSPACE_ID in .env
python setup_airtable.py
```

## Manual Step

The Airtable API sometimes blocks attachment field creation. After running the script, manually add the **Shot Image** attachment field in the Shots table if it wasn't created automatically.

## Design Rationale

The **normalized schema** (Channels → Videos → Shots) exists so that:
- Channel metadata is stored once, not duplicated per video
- Video metadata and transcripts are stored once, not duplicated per shot
- A local VLM processing shot screenshots doesn't need to re-fetch or re-process video-level context
- Querying "all shots from videos by creator X" is a single Airtable filter
