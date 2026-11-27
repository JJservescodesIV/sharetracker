# Share Tracker

**Never send the same link to the same person twice.**

Share Tracker is a single-file, zero-dependency web app that logs every link you send, who you sent it to, when, and (optionally) why. Paste a batch of links and it instantly tells you which ones that person has already received.

**Live app:** `https://YOUR-USERNAME.github.io/share-tracker/` *(replace after enabling GitHub Pages)*

## Why it exists

Sending 40 job links to one person, or a mix of media and unrelated links to a business partner, makes repeats easy to miss. This tool checks every link against your history before you send.

## Features

- **Duplicate check on paste.** Each link is flagged as *New*, *Already sent* (with the date), or *Repeated in your paste*.
- **Smart matching.** Ignores tracking parameters (UTM, `fbclid`, `gclid`, LinkedIn `trackingId`, etc.), `www`/`m.` prefixes, trailing slashes and `#anchors`, and treats `youtu.be` and `youtube.com/watch` links as the same video.
- **Cross-person awareness.** Shows who else has already received a link.
- **Log & copy new links.** One click records the new links and copies only those to your clipboard, ready to paste into your message. `Ctrl/Cmd + Enter` does the same from the keyboard.
- **Per-link notes.** Text beside a link on the same line becomes that link's note; a shared "Why" applies to the rest.
- **History search.** Search links, notes or people, or paste a link to see who has it.
- **People manager.** Counts, last-sent dates, rename, and merge duplicates (rename to an existing name).
- **Safe by design.** Saves automatically to `localStorage`, JSON backup/restore (merge or replace), CSV export, backup reminders, and undo on every delete, merge and import.
- **Imports older data.** Reads backups from the earlier *Share Tracker Pro*.
- Light/dark theme, mobile friendly, keyboard friendly.

## Using it

1. Open the app (or `index.html` locally, no server needed).
2. Type or pick a person, paste links, press **Log & copy new links**.
3. Back up from the **Backup** tab now and then.

Your data never leaves your browser. Clearing site data erases it, so keep a backup.

## Run locally

```bash
git clone https://github.com/YOUR-USERNAME/share-tracker.git
cd share-tracker
open index.html        # or just double-click it
```

No build step, no dependencies. Only the Google Fonts stylesheet is loaded from the network, and the app works without it.

## Deploy with GitHub Pages

1. Push this repo to GitHub.
2. **Settings > Pages > Build and deployment**: Source *Deploy from a branch*, Branch `main`, folder `/ (root)`.
3. Wait a minute, then open `https://YOUR-USERNAME.github.io/share-tracker/`.

## Data format

Backups are plain JSON:

```json
{
  "app": "share-tracker",
  "version": 1,
  "people": [{ "id": "...", "name": "Maya" }],
  "links": [{ "id": "...", "url": "https://...", "key": "normalized-form", "pid": "person-id", "date": "2026-11-27", "why": "optional", "ts": 1764200000000 }]
}
```

Imports re-validate every URL (http/https only) and recompute match keys, so edited or foreign files can't inject unsafe links.

## Tech notes

- Vanilla JavaScript, HTML and CSS in one file; no framework, no build.
- `norm()` canonicalizes URLs for matching; `extract()` pulls links and notes out of pasted text.
- Output is HTML-escaped everywhere; CSV export guards against spreadsheet formula injection.

## Roadmap

- [ ] CSV import
- [ ] "Check only" mode that lists duplicates without logging
- [ ] Per-site normalization rules (job boards)
- [ ] Optional file-based sync for backups

## License

MIT, see [LICENSE](LICENSE).
