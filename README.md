# sparkypocket.com

The Sparky Pocket website: plain HTML and CSS, no build step. Hosted on GitHub Pages at https://sparkypocket.com.

## Files

| File | What it is |
| --- | --- |
| `index.html` | Home page: download buttons, tools, beta instructions, feedback |
| `privacy.html` | Privacy policy (update it if the app adds ads, analytics or accounts) |
| `terms.html` | Terms of use, copied from `src/data/legalText.ts` in the app repo |
| `404.html` | Page shown for a wrong address |
| `assets/site.css` | All styles; colors match `src/theme/theme.ts` in the app |
| `CNAME` | Tells GitHub Pages to serve the site at sparkypocket.com |
| `googled7e8d30ded12dcff.html` | Proves to Google that we own the site. Keep it, or verification is lost |

## Links to fill in later

Search `index.html` for these comments:

- `BETA LINK`: the Google Play testing link (the TestFlight link is already in).
- `STORE LINK`: the App Store and Google Play listings, at launch. Swap in Apple's and Google's official badges then.
- `REVIEW LINKS`: the store review links, at launch.

## Keeping the terms in sync

If the terms change in the app (`src/data/legalText.ts`), update `terms.html` to match.

## Preview locally

Open `index.html` in a browser, or run `python3 -m http.server` in this folder and go to http://localhost:8000.
