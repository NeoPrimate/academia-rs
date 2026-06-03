# academia-rs

A minimal, keyboard-driven reference manager and PDF reader written in Rust. Built for speed and clean file systems.

## PDF Viewer & Annotation
* **Backend Engine:** Powered by PDFium or MuPDF.
* **Navigation:** Helix/Vim keybindings, Sioyek-inspired Portals, and Global Marks.
* **Markup:** Multi-color highlighting and document annotations.
* **Extraction:** Native export capabilities for highlights, annotations, and tags.

## Library Management
* **Search:** Lightning-fast full-text search powered by [Tantivy](https://github.com/quickwit-oss/tantivy).
* **Storage:** Local database management using [Turso](https://github.com/tursodatabase/turso).
* **Bibliography:** Native integration with [Hayagriva](https://github.com/typst/hayagriva) and seamless BibTeX export.

## Automated Ingestion
* **Identifier Resolution:** Instantly fetches metadata from Crossref, DataCite, or arXiv APIs using a DOI, arXiv ID, or ISBN.
* **Auto-PDF Fetching:** Automatically attempts to download open-access PDFs using Unpaywall APIs or custom resolvers.
* **Directory Watcher:** A background daemon that monitors a designated folder, extracts text from dropped PDFs, locates the DOI, fetches metadata, and imports the file automatically.

## File Organization
* **Deterministic Renaming:** Automatically renames and moves PDFs based on custom user templates (e.g., `{year}_{author[0]}_{title}.pdf`).
* **Headless Portability:** No obfuscated directories (like Zotero). If the database is deleted, the library remains a perfectly organized, human-readable file tree.

