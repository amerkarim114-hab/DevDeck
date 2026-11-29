# DevDeck

A working index of the AI developer tools listed in Slack Marketplace, built as a static site.
Owner: **AMER KARIM**.

Search, filter by pricing model and category, sort, read a detail sheet per tool, compare up to
three side by side, and plan a stack that exports as Markdown or JSON. Dark and light theme,
keyboard shortcuts, dialogs that hold focus.

## Files

```
index.html            markup and the build-notes page
styles.css     all styling, one file, no framework
app.js         application logic (vanilla JS, no dependencies)
data.js        generated - do not edit
favicon.svg
tools.json       source of truth for the catalogue
build.py      validates tools.json and regenerates data.js
```

## Build

```
python3 build.py
```

The build fails loudly on duplicate ids, unknown category or pricing ids, missing fields,
broken rank order, or markup inside listing text.

## Run

Open `index.html`, or serve the folder:

```
python3 -m http.server 8000
```

## Data honesty

Listing text and pricing labels are copied from Slack Marketplace screenshots taken on
29 Nov 2026. No prices were inferred. The "use when" and "before you install" lines are the
author's reading, not vendor claims.

Not affiliated with Slack or the vendors listed.
