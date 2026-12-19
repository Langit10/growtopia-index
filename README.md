# Growtopia Index

A browser-based index for Growtopia worlds.

## Data model
Each world is parsed independently. Its own markers are preserved:
- Favorite marker (`*`) as a separate boolean filter.
- Access category: Password Door, Public Path, Public Door, Open Door, Public, or Uncategorized.
- Lock type: HL, SL, BL.
- Pipe-delimited world code where present.
- Date.

## Privacy
Email addresses, phone numbers, account passwords, API tokens, and the specifically excluded DC Genta / `langit1206` notes are omitted. This is a public repository, so world names and any world access codes included in `worlds.json` are visible to anyone.

## Run
Open `index.html` via GitHub Pages or a static web server. On first load of this data revision, the app imports `worlds.json` into browser localStorage. Later edits stay in that browser; use Export JSON for backup.
