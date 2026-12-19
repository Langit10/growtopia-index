# Growtopia Index

A simple browser-based index for Growtopia worlds.

## Included data
- Imported and deduplicated world names from the provided chat exports.
- Category markers: Password Door, Public Path, Public Door, Open Door, Public, and Uncategorized.
- Lock type, favorite marker, date, and world code when a pipe-delimited code was present.
- Personal contact details, email addresses, account passwords, API tokens, and the specifically excluded notes were omitted.

## Run
Open the GitHub Pages site or serve this folder with any static web server. The app loads `worlds.json` on first visit and stores later edits in the browser's localStorage. Use Export JSON to back up edits.

## Privacy notice
This repository is public. World names and any included world access codes are visible to anyone who can view the repository. Do not store account passwords, email addresses, phone numbers, or API tokens here.
