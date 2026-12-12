---
name: anki-direct
description: Preferred Anki interaction workflow via AnkiConnect (http://127.0.0.1:8765) for reading, searching, adding, updating, styling, and exporting collections while preserving card scheduling and IDs.
---

# Anki Direct (AnkiConnect)

**AnkiConnect (`http://127.0.0.1:8765`, API v6) is the preferred mode of interaction with Anki.**
Always prefer AnkiConnect over direct SQLite edits (`collection.anki2`), intermediate `.apkg`/`.tsv` exports, or manual UI workarounds when reading, auditing, adding, updating, styling, or backing up notes and decks.

## Connection & preflight

- Verify AnkiConnect is reachable before any read or write using `POST http://127.0.0.1:8765` with `{"action": "version", "version": 6}` (expect `{"result": 6, "error": null}`).
- If AnkiConnect is unreachable, ask the user to open Anki with AnkiConnect enabled rather than silently falling back to direct SQLite edits.
- Only use direct SQLite edits (`anki-note-sync`, with Anki closed) or an `.apkg`/`.tsv` export if AnkiConnect cannot perform the operation or the user explicitly requests a fallback; never imply that a live Anki write occurred during a fallback.

## Safe interaction workflow

- Confirm the target deck and note type (`deckNames`, `modelNames`, `modelFieldNames`) before writing.
- Search for existing notes (`findNotes`, `notesInfo`) before adding new ones; avoid duplicates (`allowDuplicate: false`, `duplicateScope: "deck"`).
- For in-place edits, use `updateNoteFields` (or targeted tag actions) so existing scheduling, note IDs, card IDs, templates, and media are preserved—never delete and recreate notes. Anki handles `csum`, `mod`, and AnkiWeb sync metadata (`usn`) automatically.
- Before batch or structural mutations, export a recoverable `.apkg` backup with scheduling (`exportPackage` with `includeSched: true`).
- After mutation, verify via `notesInfo` and resulting note/card counts, and report exact IDs and changes.

