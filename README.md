# nixxane bot website

[nixbot.lol](https://nixbot.lol/)

A standalone static website for [nixxane bot](https://github.com/nixxane/opensro-bot-lean). This repository contains only the website; the bot stays in its own repository.

Pages: `index.html`, `guide.html`, `notes.html` (all patch notes) and one `style.css`. The look (colours, type, header, buttons, footer, favicon) follows the NIX Cloud site's stylesheet; keep the two alike. No JavaScript, no build step, no external fonts or scripts. All three pages share the same `<header>` and `<footer>`; change them together. `concept/` is a separate interactive mock-up of a future panel layout with its own script and stylesheet. GitHub Pages publishes the root of `main` automatically, at the domain in `CNAME`.

The setup guide (`guide.html`) uses the screenshots in `guide/`; regenerate them from the bot repository with `node guide-screenshots.cjs <playwright folder> <this repo>/guide` after a UI change (`01-panel.png` doubles as the Skills tab picture). Give every `<img>` its `width`, `height` and `alt`.

Add each release to `notes.html`, newest first, as one `<article class="release" id="v1-2-306">` at the top of `<section id="patch-notes">`, in the same shape as the entry below it. Reporting-service fixes do not change the bot version.

Local preview: `python -m http.server 4173 --bind 127.0.0.1`, then open http://127.0.0.1:4173.
