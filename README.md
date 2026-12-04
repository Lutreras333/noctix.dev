# noctix.dev

The site of NOCTIX, the pre-launch software studio of Lucas Utreras Acevedo.
Hand-written HTML, CSS and JavaScript. No framework, no build step, no
trackers, no cookies.

- `index.html`, `work.html`, `services.html`, `about.html`, `contact.html`,
  `runs.html` and `404.html` are the pages.
- `assets/runs.json` is the run record of the billing system described on the
  site: counts only, transcribed in batches from the reports the run writes
  for itself. `runs.html` renders it, and every figure derived from it (the latest
  cycle's step count, its date and time, and the printed run rows) is
  checked against it before a deploy.
- `assets/fonts` holds Inter and Instrument Serif under the SIL Open Font
  License; see `assets/fonts/OFL.txt`.

Served by GitHub Pages at https://noctix.dev. The source is edited in a
separate private repository and synced here, which is why most commits read
"Update site".

Copyright (c) 2026 Lucas Utreras Acevedo. All rights reserved; see `LICENSE`.
