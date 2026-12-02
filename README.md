# EXPERTZZ Home Cinema Designer - Release Downloads

This repository holds the ready-to-install packages of the EXPERTZZ Home Cinema
Designer. It contains built files only. There is no source code here.

## Download

- **Latest version (always the newest):**
  [expertzz-cinema-deploy-latest.zip](https://github.com/jaroos13/Expertzz_Sound_Studio_Releases/raw/main/expertzz-cinema-deploy-latest.zip)
- The dated zip above is the same file, named with its release date.
- Only the newest release is kept here. Older versions are removed when a new one is published.

## Install on the Laravel site (for the website developer)

1. Download the zip and unzip it. It contains a `cinema/` folder, `README.md` and `LICENSE`.
2. Upload the whole `cinema/` folder into the Laravel project's `public/` folder, so the
   files are at `public/cinema/index.html` and `public/cinema/assets/...`.
3. Open https://expertzz.in/cinema/ and test: fill in the projector and room, press
   Calculate on step 3, enter name, mobile and email, then check the report, 3D view and PDF.
4. Link to `/cinema/` from the site menu.

To update, delete the old `cinema/` folder and upload the new one. No PHP, database,
Node or Laravel route changes are needed. The zip's own `README.md` has the full guide,
including a security check (the web root must be `public/`).

## Licence

Copyright (c) 2026 EXPERTZZ. All rights reserved. See [LICENSE](LICENSE).