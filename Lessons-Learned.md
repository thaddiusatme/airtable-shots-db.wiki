# Lessons Learned

Key takeaways from building this project, organized by iteration. Full details in [`docs/LESSONS_LEARNED.md`](https://github.com/thaddiusatme/airtable-shots-db/blob/main/docs/LESSONS_LEARNED.md).

## Iteration 1: Triage UI Stabilization

- **FastAPI + `Form()` requires `python-multipart`** — not installed with FastAPI automatically
- **TDD red-green-refactor** caught the missing dependency immediately
- **Writing Triage Status to Airtable** (vs. client-side tracking) keeps Airtable as single source of truth
- **`TestClient(app, follow_redirects=False)`** — needed to test redirect responses

## Iteration 2: Chrome Extension Settings Page

- **Extension pages don't need `web_accessible_resources`** — only required for resources accessed by web pages
- **`chrome.storage.sync`** is the right choice for small config data (API keys); syncs across devices
- **Password fields for API keys** prevent shoulder-surfing even though storage is plaintext
- **Test Connection button** eliminates the save-try-fail-debug cycle
- **TDD for Chrome extensions** adapted to manual test checklists against pre-defined acceptance criteria

## Iteration 3: Auto-Create, Thumbnails, Channel Linking

- **Airtable Single Select fields reject unknown options** unless token has `schema.bases:write` — pre-populate in the UI
- **YouTube thumbnail URLs are predictable** — `https://i.ytimg.com/vi/{id}/hqdefault.jpg`, no DOM scraping needed
- **YouTube channel URLs use two formats** — `/channel/UCxxxxxx` and `/@handle` — extract must handle both
- **Non-blocking secondary operations** — channel upsert fails gracefully, video still saves
- **Self-sufficient extension** — eliminating the CLI dependency for record creation removed the biggest UX friction
- **GitHub Issues before fixes** — filing first creates a paper trail and forces problem articulation
