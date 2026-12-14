# Training Tracker

A single-file web app (`index.html`) for lifting, body comp, running, and meals. No server, no account. Data is saved in your phone's browser.

## Publish on GitHub Pages (about 5 minutes)

1. On github.com, create a new repository (for example `training-tracker`). Public is required for free GitHub Pages; your data is never in the repo, only the app code.
2. Click **Add file → Upload files**, drag in `index.html` (and this README if you like), and commit.
3. Go to **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
4. After a minute your app is live at `https://<your-username>.github.io/training-tracker/`.
5. On your phone, open that link in Safari (or Chrome), then **Share → Add to Home Screen**. It opens full-screen like an app.

To update the app later, upload a new `index.html` over the old one. Your data stays put because it lives in the browser, not the file.

## Where your data lives

- Everything is stored in the browser's local storage on the device you use. Phone and laptop do not sync.
- Use the phone as the main logging device, and keep it on the home screen (iOS can clear storage for sites you never open).
- **Data → Export full backup** saves a JSON file. Do this weekly. **Restore / merge** brings it back or onto another device.
- Send the backup or CSVs in the project chat any time you want a progress review.

## What's in it

- **Lift**: start a session from your split (Chest & Triceps, Back & Biceps, Deadlift & Clean, Legs, each with core), log sets as reps × weight, tick **Baseline**. Shows your last numbers for each exercise. Deadlift and Power Clean charts are always on top; any other lift is in a dropdown. Progress is estimated 1-rep max (Epley) from your best set.
- **Body**: seeded with the Dec 14, 2026 DEXA (175.0 lb, 12.0%, lean 152.5 lb, arms 9.5 / 10.18 lb, VAT 229 g). Log weigh-ins or new scans. Shows your weight at 8% if lean mass holds.
- **Run**: 4:20 mile goal by Jan 20, 2027 with your mile log (seeded at 4:36). Import Strava `activities.csv` from the bulk export, Garmin-style CSVs, or `.gpx` / `.tcx` files. Weekly mileage chart and CSV/JSON export. FIT files aren't supported yet.
- **Food**: per-meal protein, carbs, sugar, with daily totals. A shell for now; photo logging happens in the project chat.

## Changing the split or goals

Open `index.html` in any text editor. The `SPLIT`, `CORE`, `MILE_GOAL`, and `BF_GOAL` settings are near the top of the script.
