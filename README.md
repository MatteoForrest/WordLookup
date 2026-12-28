# Word Lookup

Word Lookup is a lightweight, installable web app that helps English learners find meanings, examples, translations, and pronunciations for a word. Enter a word once and open your chosen resource in a new tab.

## Features

- Quick lookup for an English word
- Separate English-to-Italian and Italian-to-English lookup tabs
- Italian and English dictionary links
- Context examples and idioms
- American English pronunciation examples
- Light and dark theme support
- Progressive Web App (PWA) support for installation and offline app-shell access

## Resources

Each lookup opens the matching search page on an external website:

- **Definitions:** WordReference, Cambridge Dictionary, Oxford Learner's Dictionaries, and Longman
- **Usage:** Reverso Context
- **Pronunciation:** YouGlish (American English)
- **Italian to English:** WordReference and Cambridge Italian-English Dictionary

An internet connection is required to search these external services.

## Run locally

The app has no build step or package dependencies.

From the project directory, start a local HTTP server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in a browser.

## Install as an app

Because the app registers a service worker, serve it over `http://localhost` or HTTPS. In a supported browser, use the browser menu to select **Install app** or **Add to Home Screen**.

The PWA manifest defines the app name, colors, start URL, and 192 px and 512 px icons.

## Automatic updates

The app checks for a newer service worker when it launches and when it returns to the foreground. App assets use a network-first cache policy, so new files are downloaded and stored automatically. If the network is unavailable, the previously cached app shell remains available.

No cache version or PWA reinstallation is required after publishing changes.

## Project files

- `index.html` — app interface and lookup logic
- `manifest.webmanifest` — PWA metadata
- `sw.js` — offline cache and service-worker behavior
- `icon-192.png` — small app icon
- `icon-512.png` — large app icon