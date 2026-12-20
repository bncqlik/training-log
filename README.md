# Jump training tracker

A small phone-friendly page for a 3-week, 3-days-a-week jump and strength program.

- `index.html`: the app. Pick a week and day, tick off each set, see records for all 3 weeks.
- `program.json`: the exercises, sets and reps. Changes to the plan show up in the history of this file.
- `records/`: one JSON file per saved export, named by date, for example `2026-12-21-week-1.json`.

## Saving history

1. Open the app, go to Records, tap **Export records** and copy the text.
2. Save it as a new file in `records/` (on GitHub: Add file, Create new file).
3. Commit it. The commit list is the full history.

## Restoring or resetting

- To restore an old state, open the file in `records/`, copy it, and use **Import records** in the app.
- To reset the phone, tap **Reset all records** in the app. Export first if you want to keep it.
- To remove a saved record from the history, delete or revert that file in the repository.

## Privacy

This repository is public. Keep names, notes about health and anything personal out of the exported files.
Notes written in the app are part of the export.
