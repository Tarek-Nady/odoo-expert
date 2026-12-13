# Tarek Nady — Odoo Systems Portfolio

Personal portfolio site for **Tarek Nady Mansour**, Senior Odoo Systems Engineer.

**Live:** https://tarek-nady.github.io/odoo-expert/

## Stack
Static site for GitHub Pages — HTML, CSS, JS. No build step.

## Structure
```
index.html              Portfolio
thank-you.html          Fallback thanks page
assets/css/main.css     Design system
assets/js/main.js       Nav, reveal, case toggles
assets/img/             Production proof images
assets/Tarek-Nady-CV.pdf
notebooklm/             Source packs for NotebookLM video overviews
```

## NotebookLM videos
See `notebooklm/README.md` — upload the markdown briefs to Google NotebookLM and generate Video/Audio Overviews, then swap the YouTube embeds in `#demos`.

## Local preview
```bash
cd ~/odoo-expert
python3 -m http.server 8765
# open http://127.0.0.1:8765/
```

## Deploy
Push `master` to `origin` — GitHub Pages serves from the root of this repo.
