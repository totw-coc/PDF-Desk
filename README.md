# PDF desk

A PDF viewer and editor that runs entirely in the browser. PDFs are processed on your device and are not uploaded.

- Highlight, underline, sticky notes, photos, typed text and freehand drawing
- Merge PDFs and photos; reorder, rotate, duplicate, delete and extract pages
- Find, zoom, undo and redo

## Put it online with GitHub Pages

1. Add `index.html` to the top level of the repository.
2. Open **Settings > Pages**.
3. Under **Source**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.
4. After a minute or two the app is at `https://USERNAME.github.io/REPOSITORY/`.

## Good to know

- There is nothing to build or install. An internet connection is needed to load
  [PDF.js](https://github.com/mozilla/pdf.js) 5.4.530 and
  [@cantoo/pdf-lib](https://github.com/cantoo-scribe/pdf-lib) 2.6.5 from jsDelivr, and the Rubik font from Google Fonts.
- Unsaved work is kept in the browser on that device until the document is closed.
- Form fields may stop being fillable in the saved copy.
