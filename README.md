# Ref-lite

An offline, zero-install Reference Manager for Microsoft Edge (`file://`), built to complement IDE-lite with an SMB-safe plain-file library and one-click `.ide-lite/references.bib` sync.

## Quick Start

No installer, local web server, or internet connection is required.

1. Download or clone this repository.
2. Open `dist/index.html` directly in **Microsoft Edge** (double-click it, or drag it into Edge).
3. Choose **Open / Create Library Folder** to store references on disk, or start immediately in Scratch Mode.

## What's in This Release (`v1.0.0`)

```text
README.md
dist/
  index.html   # App entry point (open this in Microsoft Edge)
  app.js       # Bundled app + offline PDF.js worker
  app.css      # Themes and workbench styles
```

## Key Features

- **SMB-safe plain-file library:** One atomic JSON file per reference (`entries/<citekey>.json`), auto-generated canonical `library.bib`, plain Markdown reading notes (`notes/<citekey>.md`), and organized PDFs (`pdfs/<citekey>-<slug>.pdf`).
- **3-pane workbench:** Resizable sidebar, sortable reference table with drag-resizable columns, and collapsible/resizable inspector with 6 color themes (*Midnight*, *Tokyo Night*, *Nord*, *Gruvbox Dark*, *Paper Light*, *Solarized Light*).
- **Search & organization:** Forgiving multi-token search (including `author:`, `year:`, `tag:`, `fulltext:`), collections, tag manager with auto-tag suggestions, smart views, and keyboard shortcuts (`Ctrl+K`, `Ctrl+Shift+C`, `j`/`k`, `/`, `n`).
- **Import, export & migration:** Paste-Anything Quick Add, `.bib`/`.ris`/CSL-JSON import, in-library Duplicate Finder & Merger, Share Bundles (`.reflite.zip`, `.reflite.json`, `.bib`), and guided migration wizards for Zotero, Mendeley, EndNote, and JabRef.
- **PDF reading & full-text search:** Drag-and-drop PDF filing, inline Edge viewer with Expand PDF mode, inline Markup mode (comment pins & freehand ink saved to SMB-safe sidecars), offline page-1 metadata extraction, and IndexedDB full-text indexing.
- **IDE-lite sync & offline mode:** One-click sync to `<project>/.ide-lite/references.bib`, quick-copy `{@cit:key}` / BibTeX / formatted citations (APA, IEEE, Chicago, MLA, Vancouver), Ref-lite Hub for Personal + Team SMB libraries, and **Take Offline** local mirror sync with PDF clean-up.
- **Explicit online lookup:** User-triggered metadata lookup and batch enrichment via Crossref, OpenAlex, arXiv, PubMed, and Open Library with graceful offline/CORS handling.
