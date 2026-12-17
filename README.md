# DN KOCHILATHU FRANCIS — Priestly Ordination Invitation

A responsive, bilingual (Malayalam / English) static invitation website. All site assets are included in this folder.

## Files

- `index.html` — invitation page and content
- `css/style.css` — responsive styling, typography and visual effects
- `js/script.js` — language switch, music control, opening interaction and countdown
- `assets/images/` — all seven supplied illustrations and photographs
- `assets/audio/background-music.mp3` — supplied background music
- `assets/fonts/` — supplied Malayalam fonts

## Preview locally

Open `index.html` in a modern browser. For the most reliable local preview, run a simple static server from this folder, for example:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages

1. Extract this ZIP.
2. Open your GitHub repository and upload **the contents of `Priestly-Ordination-Website`** (not the outer folder itself, if the repository root should serve the page).
3. Commit the files to the repository's publishing branch/root.
4. In **Settings → Pages**, select the branch and `/ (root)` folder, then save.
5. Wait for GitHub Pages to publish and open the generated site URL.

## Publish with Netlify

Drag the extracted `Priestly-Ordination-Website` folder into Netlify's manual deploy area, or connect the GitHub repository. No build command is required; the publish directory is `.`.

## Important behavior

- Malayalam is the default language; the language control switches between Malayalam and English.
- Music is offered after the visitor opens the invitation. Browsers may block playback; the visible Play/Pause control remains available. Audio is paused when the page is hidden or unloaded, subject to browser lifecycle behavior.
- The countdown targets **30 December 2026, 9:15 AM India Standard Time (Asia/Kolkata)**.
- The church photograph opens the supplied Google Maps link.
- English web fonts load from Google Fonts; the supplied Malayalam fonts are bundled locally.

## Content note

The Malayalam invitation wording is preserved as supplied, with the church-name correction explicitly provided later by the user applied in the location phrase and headings. Please proofread the final live page once after deployment, especially on the target mobile device.
