# Battery Companion catalog

Static files for the online animation catalog in the Battery Companion app, served by GitHub Pages.

- `v1/manifest.json`: the list the app reads. Generated; do not edit by hand.
- `v1/packs/<packId>/`: `pack.json` plus five Lottie files, one per battery level.

Everything here is public. Only free animations belong in this repository.

Change a published animation by raising `version` in its `pack.json`, then regenerating the list.

Artwork © Ashutosh Wahane. All rights reserved.
