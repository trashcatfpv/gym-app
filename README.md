# Joey Gym PWA
Offline workout logger — full parity with the Workouts space: split/templates/editor, carry-weight sets, treadmill intervals, Push/Steady/Easy/Pain difficulty, progression targets, same-muscle swaps, rest timer, PR confetti + undo, streaks, week muscle body map, plate calculator, history calendar + volume chart, exercise library/detail/edit, measurements, progress photos, manual watch-health entry with estimated per-exercise split.
Data in IndexedDB on device; Export/Import JSON; optional GitHub auto-backup to a private repo (token entered in Settings, stored only on device).
Seeded 2026-12-23 from Workouts space: 55 exercises, 11 workouts, Chest/Back templates.
Live: https://trashcatfpv.github.io/gym-app/ — Safari > Share > Add to Home Screen.

## Android APK — how saving works

- Workouts save on the phone automatically, offline, no account.
- Every change also auto-saves a backup file to Documents/PF-gym-backup.json. That file survives uninstalling the app.
- Settings shows the last-saved time, with Save to file now and Restore from file buttons.
- Before updating to a newer APK: the old version must be uninstalled first (different signature), which wipes in-app data — the Documents backup file is your safety net. After installing the new version, use Restore from file; if Android won't let the app read the file directly, use Import and pick Documents/PF-gym-backup.json manually.
- A fresh install will not overwrite an existing backup file with starter data — auto-save pauses and warns instead. Restore from file, or Save to file now to override on purpose.
- Data does not sync between devices by itself. Move history with Export/Import or the GitHub backup in Settings.
