# One Wrong Hole

An entry for the haX.baby 404 Hackathon, Old Computer world.

- Live site: https://one-wrong-hole.netlify.app
- Broken URL to try: https://one-wrong-hole.netlify.app/projekts

## Story
A fictional college computer centre reads every address from a punched card. A missing
URL jams the reader. The visitor repairs the wrong columns and feeds the card back in.
The era borrowed is 1970s punched-card computing, shown on an amber console.

## How it works
- `404.html` turns the missing path into a card using IBM 029 style hole patterns.
- The card is punched column by column, then the reader jams. Any action skips this,
  and reduced-motion settings turn it off.
- Edit distance picks the closest real page and lists the column repairs.
- If nothing is close, a spare card with one blank column is offered.
- Feeding the card prints a job ticket that records how the repair went.
- One hidden address holds a note. The ticket hints at it.
- "Skip repair" and "Home" work without playing.
- "List surviving decks" shows every real page as a file listing, even without JavaScript.
- Keys: row numbers, `-` and `+`, arrows, Enter, `F` to fix a column, `L` to list decks.

## Stack
Plain HTML, CSS, JavaScript and SVG. No build step, no libraries, no trackers.

## Run locally
    python3 -m http.server 8000
Open http://localhost:8000/404.html. This server does not serve the custom page for
missing URLs, and the repair view then reads the path `/404.html`. Test routing on the
deployed site.

## 404 routing (Netlify)
The root `404.html` is served for missing URLs. Publish directory is the repo root,
with no build command. Do not add a catch-all redirect.

## Check
    curl -I https://one-wrong-hole.netlify.app/ghost
    curl -I https://one-wrong-hole.netlify.app/deep/lost/page
    curl -I https://one-wrong-hole.netlify.app/favicon.svg

The first two must return 404 and the last one 200. In Windows PowerShell, use `curl.exe`.

## Adding a page
In `404.html`, add its path to `ROUTES` and a link to the surviving decks list.

## AI disclosure
- Claude (Anthropic): concept pitches, step-by-step guidance, the website code and
  copy, favicon, README, story draft and automated Chromium tests on a local
  stand-in server.
- GitHub Copilot: merged and pushed one update, ran live HTTP and browser checks,
  updated the README disclosure and drafted the video script.
- Jaisharan K: chose the Old Computer world, set up the repo and Netlify hosting,
  ran manual checks on the live site and reported keyboard problems that were then fixed.

## Asset credits
No third-party libraries, fonts, images or audio. Sounds are generated in the browser.
