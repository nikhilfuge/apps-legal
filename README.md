# Apps Legal

Privacy policies (and other legal pages) for Neel Studios apps, published with GitHub Pages.

## Layout

One folder per app, each with a `privacy.html`:

| App | Page | Public URL |
|---|---|---|
| MetaClean | `meta-clean/privacy.html` | https://nikhilfuge.github.io/apps-legal/meta-clean/privacy.html |
| Wildlife Flashback | `wildlife-flashback/privacy.html` | https://nikhilfuge.github.io/apps-legal/wildlife-flashback/privacy.html |
| Printly: Receipt & Label Print | `printly/privacy.html` | https://nikhilfuge.github.io/apps-legal/printly/privacy.html |
| DailyThoughts: Reflect & Journal | `daily-thoughts/privacy.html` | https://nikhilfuge.github.io/apps-legal/daily-thoughts/privacy.html |
| MessageMind | `messagemind/privacy.html` | https://nikhilfuge.github.io/apps-legal/messagemind/privacy.html |
| MeterWise | `meterwise/privacy.html` | https://nikhilfuge.github.io/apps-legal/meterwise/privacy.html |
| Best Frame | `best-frame/privacy.html` | https://nikhilfuge.github.io/apps-legal/best-frame/privacy.html |
| MacMotion: Wildlife Video | `macmotion/privacy.html` | https://nikhilfuge.github.io/apps-legal/macmotion/privacy.html |

## Review files

| App | File | Public URL | Purpose |
|---|---|---|---|
| MeterWise | `meterwise/review/sample-nem12.csv` | https://nikhilfuge.github.io/apps-legal/meterwise/review/sample-nem12.csv | Made-up smart meter data (fake NMI `MWREVIEW01`) for App Review testing |

## Adding an app

1. Create a folder named after the app (lowercase, hyphenated), e.g. `my-app/`.
2. Add `my-app/privacy.html` as a self-contained page (inline CSS, no external scripts).
3. Commit to `main`; the page is served at `https://nikhilfuge.github.io/apps-legal/my-app/privacy.html`.
4. Use that URL in the app and in App Store Connect → App Privacy → Privacy Policy URL.

## Hosting

GitHub Pages → Deploy from a branch → `main`, folder `/ (root)`. `.nojekyll` makes Pages serve
files as they are.
