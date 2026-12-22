# Amelie's Physics Club

A personal GCSE Physics revision site (AQA 8463, Higher), built as a calm, accessible study journal.

## What's inside

| File | What it holds |
|---|---|
| `index.html` | The whole site: design, layout and code (no build step, no frameworks) |
| `data.json` | The 42-session plan, weeks, exam tips, past papers, resources, study habits |
| `content.json` | Revision content for every session: key ideas, key words, worked examples, practice questions and answers, exam warnings |
| `manifest.json`, `sw.js`, `icons/` | App name, icon and offline support for installing it on a phone, tablet or laptop |
| `enrich.json` | Session objectives, hints, number answers, worked solutions, exam-watch pairs, equation cards, question decoder |

## Search

The **Search** button (top of every page) and the box on the home screen find topics by name, key word, equation (e.g. `F = ma`) or AQA spec number (e.g. `4.2`). Small spelling slips are allowed. Extra classroom words for each topic live in `SEARCH_ALIASES` in `index.html`. Tapping "I'm doing this in class" pins up to three topics to the home screen.

## Running it

The site loads its `.json` files with `fetch`, so it needs to be served over the web rather than opened as a local file.

- **GitHub Pages:** Settings → Pages → Source: *Deploy from a branch* → `main` / root. The site appears at `https://<your-username>.github.io/<repo-name>/`.
- **On your computer:** in this folder run `python3 -m http.server`, then open http://localhost:8000.

## Installing it as an app

Once it's on GitHub Pages, open the site's address on the device:

- **iPhone / iPad (Safari):** Share button → **Add to Home Screen** → Add.
- **Android (Chrome):** ⋮ menu → **Install app** (or **Add to Home screen**).
- **Laptop (Chrome or Edge):** the install icon at the right of the address bar → Install.

It opens full-screen with the bow icon, and works offline after the first visit (`sw.js` keeps a copy). The app's name, colours and icons are set in `manifest.json`; the icon artwork is `icons/icon.svg`.

## Progress

Progress, confidence ratings, charms, rewards and past paper scores are saved in the browser (localStorage), so each device keeps its own copy. On claude.ai the same page can also sync progress between devices; that part switches itself off anywhere else.

## Editing content

All revision content lives in the three `.json` files, separate from the design. Questions in `content.json` line up one-to-one with the hints and answers in `enrich.json` (same session number, same order).
