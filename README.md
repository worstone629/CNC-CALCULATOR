# CNC Graphite – Nipple Calculator (Web)

A mobile-first website version of the **CNC Calculator Offline** Android app. It is a single static page (`index.html`), with no build step, backend, or login.

## Features
- **Calculator tab:** Taper Length Correction (separate Head and Tail, saved), Thread Size Correction, Boss Dia Rectification, and the Chaser Quick Reference card.
- **CNC Offset tab (dark):** Machine 24 (Facing), Machine 26 (Turning), Machine 21 (Threading), with IN HAND and RELEASE IN STEPS for Machine 24.
- Values are saved in the browser (`localStorage`) on each device. They don't sync between devices.

## Publish with GitHub Pages
1. Create a new repository on GitHub and upload these files (keep `.nojekyll`).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/` in a minute or two.

To try it locally, open `index.html` in a browser. Inter loads from Google Fonts when online and falls back to the system font offline.

Developed by Shambhu Nath.
