# mangalens-web

This repository is the GitHub Pages copy of MangaLens, the phone page that translates one
manga page in the browser at https://fresh711.github.io/mangalens-web/.

The app itself is built and published from the live address
https://mangalens-web-puk0ff.freebuff.site. The workflow in `.github/workflows/copy-live-app.yml`
copies the files that address serves (`index.html`, `app.css`, `app.js`) into this
repository, so this copy is always the same app. It runs on every push and can be started
by hand from the Actions tab.

The copy was refreshed after the two-scan fix of 14 December 2026, and again after the
area-isolation fix of the same day.
