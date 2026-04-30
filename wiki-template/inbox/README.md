# Inbox

Drop files here for Peri to process on her next heartbeat.

## Supported

- `.md` or `.txt` — pasted articles, discussions, or notes
- `.pdf` — research papers, clinical guidelines, reports
- `.txt` containing only a URL — Peri will fetch and process the URL

## Filename hints (optional)

- `source-…` → treat as a clinical source, run full ingest
- `note-…` → treat as informal note
- No prefix → Peri decides per the topic-vs-note rubric in `WIKI.md`

## After processing

| Outcome | Where the file goes |
|---|---|
| ✅ Success | `inbox/processed/YYYY-MM-DD-HHMMSS-originalname.ext` |
| ⚠️ Partial | `inbox/processed/` with a note in `log.md` |
| ❌ Failed | `inbox/failed/` with reason in `log.md` |

Peri never deletes your originals.

## Other ways to get content to Peri

- **Email:** send to the address in `TOOLS.md` (only allowlisted senders are processed)
- **Discord:** prefix any message with 📥 or react with 📥 (only allowlisted user IDs are processed)
