# Lift Log

A workout tracker for your four lift days — **Push / Pull / Legs / Bronson** — built from your gym notes. Log weight + reps per set on the day, then review strength progress over time. Runs as an installable app on your iPhone Home Screen, works offline, and stores data on the device.

-----

## Files

|File                          |What it is                    |
|------------------------------|------------------------------|
|`index.html`                  |The entire app (no build step)|
|`manifest.webmanifest`        |Makes it installable as an app|
|`service-worker.js`           |Offline support + caching     |
|`icon-192.png`, `icon-512.png`|App icons                     |
|`icon-180.png`                |iOS Home Screen icon          |

All five (six) files must sit in the **same folder** at the repo root.

-----

## Part 1 — Put it on GitHub Pages (free hosting)

1. Create a GitHub account if you don’t have one, then **New repository**. Name it e.g. `lift-log`. Set it **Public**. (Pages is free for public repos.)
1. On the new repo page, click **uploading an existing file** and drag in all the files above. Commit.
1. Go to repo **Settings → Pages**.
1. Under **Build and deployment → Source**, pick **Deploy from a branch**. Branch: `main`, folder: `/ (root)`. Save.
1. Wait ~1 minute. Pages will show your live URL:
   `https://YOUR-USERNAME.github.io/lift-log/`

> The app uses **relative paths**, so it works correctly under that `/lift-log/` subpath. Don’t rename the inner file references.

**Updating later:** edit a file, re-upload/commit it. If a change doesn’t appear, bump `CACHE = 'liftlog-v1'` to `v2` in `service-worker.js` (this clears the offline cache).

-----

## Part 2 — Add to your iPhone Home Screen

1. Open the Pages URL in **Safari** (must be Safari for install to work on iOS).
1. Tap the **Share** button (square with up-arrow).
1. Scroll down → **Add to Home Screen** → **Add**.
1. Launch it from the icon. It opens full-screen with no browser bar — like a native app, and works offline.

-----

## How to use it

- **Home** → tap a day to start logging. The weight box is **pre-filled with your current weight** (your latest logged set, or the most recent number from your notes), so most sets are one tap to confirm.
- **Add set / ✓** → log each set’s weight and reps; the green check marks it done (same as your Notes habit).
- **Finish workout** → saves the session with today’s date. Empty sets are dropped automatically.
- **Progress** → pick any exercise to see its strength trend, PRs, and full log.
- **History** → every past session; tap to expand, or delete.

### About the numbers from your notes

The parenthetical weights (e.g. `20 → 30 lb`) are shown on each exercise as your **progression so far**, and the latest one seeds the pre-filled weight. Once you start logging, your actual sets become the source of truth.

### “e1RM” on the Progress screen

Estimated one-rep max using the **Epley formula**: `weight × (1 + reps / 30)`. It collapses weight and reps into a single trend line, so a heavier-low-rep set and a lighter-high-rep set stay comparable session to session. Bodyweight moves (Abs) track reps instead.

-----

## Your data + backups

Logs are stored **on the device** (browser `localStorage`) — nothing leaves your phone, no account needed. iOS can occasionally clear web storage if the app goes unused for a long time, so:

- **Backup** (Home screen) → downloads a `liftlog-backup-YYYY-MM-DD.json`. Commit that file to your repo for a versioned, off-device copy.
- **Restore** → load a backup JSON back in (e.g. on a new phone).

-----

## Editing the exercise list

Open `index.html`, find the `const EX = [ ... ]` block near the top of the `<script>`. Each line is one exercise:

```js
{id:'push_incline_db', day:'push', name:'Incline DB Press', group:'Chest', sets:3, reps:'10–15', prog:[30,35]},
```

- `day`: `push` | `pull` | `legs` | `bronson`
- `sets` / `reps`: your target (display only)
- `prog`: noted progression, oldest → newest; last value seeds the weight box
- `bw:true`: bodyweight (reps-only, like Abs)
- `or:'somekey'`: two exercises sharing the same `or` key render as an “— OR —” pair

Give every exercise a unique `id`. Don’t reuse an old `id` for a different lift or its history will merge.