# Backup and restore

Everything lives in your browser. There is no account, so a backup file is the only copy that
survives clearing site data or moving to another machine.

**Import** and **Export** are at the foot of the sidebar. The full reset is in [[Settings]] › Misc.

## Export

Export writes one JSON file containing your settings and every database table: characters,
personas, lorebook entries, chats, messages, prompt stacks, stories, chapters, palettes, background
images and sampler defs.

The file is named `XeniaNessuvia-<date>-<time>.json`. It carries minutes as well as the date,
because exporting twice in one day is the normal case when moving between devices, and two files
with the same name is how the wrong one gets imported.

### API keys are stripped

`apiKey`, `accessKeyId` and `secretAccessKey` are blanked by name before the file leaves the
browser. A backup gets emailed around, so this is not optional, though it does mean you re-enter
your connection key after a restore.

## Import

A restore **replaces everything**. Every table is cleared and refilled from the file, and settings
are overwritten. The app reloads afterwards so everything rehydrates from disk.

A file that is not a backup is rejected before the database is touched, and so is a backup from a
newer version of the app. A newer file could carry a table this build can clear but not
repopulate, which would lose data rather than fail.

Restoring also suppresses the bundled seeds. The shipped characters, palettes and sampler defs are
not re-written on the next load, so what you get back is exactly your file rather than your file
plus a handful of extras.

## Reset

The reset in Misc clears everything and asks you to type a phrase first. There is no undo, and no
copy anywhere else unless you made one.
