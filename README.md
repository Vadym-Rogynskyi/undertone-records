# Undertone Records

A label for quiet, strange music. Every sleeve is drawn by code and every record plays, because the music is made in your browser.

**Live site:** https://vadym-rogynskyi.github.io/undertone-records/

![Screenshot of Undertone Records](cover.jpg)

> This is a design concept. The company, its products and its prices are fictional, and nothing here takes payment.

## What it does

- Ten records with generated sleeve art and generated music
- Turntable with a needle you drop yourself
- Speed, crackle and tone controls
- Sleeves that respond to the sound
- Crate to flip through on touch

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
