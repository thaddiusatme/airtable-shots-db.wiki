# Triage Web UI

`triage_app.py` is a local FastAPI web application for triaging imported videos one at a time.

## Purpose

After importing videos from YouTube, they land in Airtable with `Triage Status = "Queued"`. The triage UI lets you review each video and decide whether to keep it (Done), skip it (Skipped), or decline it (Declined).

## Running

```bash
# From the repo root
.venv/bin/python -m uvicorn triage_app:app --reload --port 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## How It Works

1. On page load, fetches the first video with `{Triage Status}='Queued'` from Airtable
2. Displays the video title, embedded YouTube player, and action buttons
3. User clicks **Done**, **Declined**, or **Skip (Next)**
4. The app writes the new status to Airtable via `PATCH`
5. Redirects back to `/` to show the next queued video
6. When no queued videos remain, shows an empty state message

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/` | Show next queued video or empty state |
| `POST` | `/set-status` | Update a video's Triage Status and redirect |

## Valid Statuses

- **Queued** — Default for newly imported videos
- **Done** — Accepted, worth studying further
- **Declined** — Not relevant, skip permanently
- **Skipped** — Skipped for now, may revisit

## Dependencies

- FastAPI + Uvicorn
- python-multipart (required for `Form(...)` parameters)
- pyairtable
- Jinja2 templates (`templates/index.html`)
