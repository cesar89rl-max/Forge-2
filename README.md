# FORGE 2.0

A private, installable workout and body-progress tracker.

## Features
- Workout sessions with exercises, working-set weights and reps
- Body-weight history and a simple trend chart
- Chest, waist, arm and thigh measurements
- Weekly progress photo check-ins (stored locally in your browser)
- Full JSON export/import backup
- Offline caching after first successful online load

## Make it installable on your iPhone
A Progressive Web App must be served over HTTPS (or localhost). The easiest route:
1. Create a free account at GitHub if you do not already have one.
2. Create a new public repository named `forge-2`.
3. Upload every file and folder in this package (keep the folder structure).
4. In the repository, open Settings → Pages.
5. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
6. Wait for the Pages URL to appear. Open that URL in **Safari** on your iPhone.
7. Tap Share → Add to Home Screen → Add.

You can also host these files on any static HTTPS host. On your MacBook, you can test locally by running a local web server, but iPhone installation needs an HTTPS-hosted URL.

## Important privacy / backup notes
- No account or cloud sync is included. Your records and photos stay in this browser on this device.
- Export a backup regularly. Importing a backup replaces the current data.
- If you clear Safari website data, change browsers, or lose the device, local data may be lost unless backed up.
- The app does not upload or analyze photos. It only stores resized copies locally.
