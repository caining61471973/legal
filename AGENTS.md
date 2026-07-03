# legal

Static HTML legal documents (privacy policy + terms of service, Chinese) for the "Echo" (思念回响 Echoes of Yearning) app.

## Cursor Cloud specific instructions

- This repo is a pure static site: `privacy.html` and `terms.html`. There is no build system, package manager, tests, or lint config, so there are no dependencies to install.
- To run it in development, serve the repo root with any static file server, e.g. `python3 -m http.server 8000` (Python 3 is preinstalled), then open `http://localhost:8000/privacy.html` or `http://localhost:8000/terms.html`. There is no index page, so navigate to a specific `.html` file.
- Editing an HTML file only requires a browser refresh to see changes (no rebuild/restart needed).
