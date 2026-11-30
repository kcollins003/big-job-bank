# Big Job Bank

A home-screen web app for small kids. A parent records each finished job with a
proof photo and the money earned. Each kid sees a coin pile and an animated
savings goal: rocket, treasure chest, dinosaur egg, race car, castle, or
birthday cake.

## Files

- `index.html`: the full app (markup, styles, script).
- `sw.js`: the offline cache.
- `manifest.webmanifest` and `icon-*.png`: the home-screen name and icon.

## Data

All data stays on the device, in IndexedDB. The app has no server and no
account. The **Back up** button on the home screen saves one file with every
kid, job, goal, payout, and photo. **Restore** replaces the data on the device
with that file.

## Host

Serve the folder from any static host with HTTPS. On GitHub: Settings, Pages,
deploy from the `main` branch, folder `/`.

## Update

Push the changed files. The app shows the new version on the second open after
the push, because the cached copy answers first.
