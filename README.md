# forfeitfinder.com

The holding page for Forfeit Finder, served by GitHub Pages until the web app
launches. `/` says what Forfeit Finder is; `/bot/` is the crawler page the
scraper's User-Agent can name. The `/bot/` text is the web app's
`webapp/templates/bot.html`, and both must stay true of the scraper's
`mn_land/fetch.py`.

Design: option C5 of the 2026-12-04 design options. The mark is a section
of land split into sixteen 40-acre quarter-quarters, one filled (also
`favicon.svg`). Font: Hanken Grotesk, SIL Open Font License 1.1
(`fonts/OFL-hanken-grotesk.txt`).

Pages tells browsers to cache files for 10 minutes, so a browser can pair a
new page with the stylesheet it saved before. When `style.css` changes,
change the `?v=` date on its `<link>` in every page to match.
