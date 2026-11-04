# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Kati: a Luminus (reitit + mount + conman/MySQL) web app for SBS (Swiss Library for the Blind). Librarians upload a MARC21 XML export from the library system (Vubis). Kati then turns it into catalogs of new items as accessible PDFs (Apache FOP), DTBook XML for Braille production, DTBook/NCC for Obi audio production, and plain text. Domain terms, keywords and the spec are in German.

## Commands

```sh
lein test                                  # all tests (CI runs exactly this)
lein test :only catalog.handler-test/test-app   # single test
lein uberjar                               # -> target/uberjar/catalog.jar
java -Dconf=dev-config.edn -jar target/uberjar/catalog.jar
lein repl                                  # starts in `user` ns (env/dev/clj/user.clj): (start) (stop) (restart) (migrate) (rollback)
lein release :minor                        # bumps version, tags, pushes; tag push triggers the GitHub release workflow
lein kibit / lein eastwood / lein codox    # lint / lint / API docs
```

`dev-config.edn` and `test-config.edn` (gitignored) supply `:database-url`. `handler_test.clj` reads `/2021/3` from the DB, so the tests need a reachable database.

## Architecture

Data flow: **MARC XML → `vubis` → EDN in DB → `vubis` order/group → `layout.*` → response**.

- `catalog.vubis`: the core.
  - `read-file` parses MARC XML (field mapping in `param-mapping`) into sorted maps. Raw codes are translated through lookup tables (`genre-raw-to-genre`, `genre-raw-to-subgenre`, `format-raw-to-format`, …).
  - `collate-all-duplicate-items` merges the same title across formats.
  - `order` sorts with the `de_CH` collator.
  - `group` / `order-and-group` build a nested tree keyed by `[format genre subgenre]`. Where an item lands in the tree is decided by a `get-update-keys` function. Each catalog type that needs different chapter structure passes its own variant: `get-update-keys-neu-als-hörbuch` groups by language, and there are also `-hörfilm`, `-ludo`, `-taktil` and `-print-and-braille`. Change the chapter structure of one catalog there, not in the layout code.
- `catalog.validation`: prismatic/schema definitions for items. Upload validates against them.
- `catalog.db.core` plus `resources/sql/queries.sql` (HugSQL via conman). The DB works as a document store: each issue's item seq is stored as one EDN string. Editorials and recommendations are markdown, keyed by `(year, issue, catalog_type)`. Migrations are in `resources/migrations`.
- `catalog.layout.*`: renderers that take the grouped tree.
  - `fop`: hiccup → XSL-FO → PDF, with heavy attention to PDF accessibility: roles, artifacts, `fox:alt-text`.
  - `dtbook`: DTBook for Braille.
  - `obi`: DTBook for Obi/NCC.
  - `text`: plain text.
  - `common`: canonical `formats`/`genres`/`subgenres` ordering and German `translations`. A new genre or subgenre must be added there as well as in `vubis` and `validation`.
- `catalog.routes.home` → `catalog.web.views`: one view function per catalog. Each one is the pipeline above wired with a specific grouping fn and layout. Routes are `/:year/:issue/...` (6 issues per year, see `catalog.issue`) and `/:year/full/...` for yearly full catalogs.
- `catalog.repl`: helpers for generating catalogs from the REPL while debugging.

## Spec

`doc/Aufbau_Katalogangebot.org` is the authoritative description of each catalog's structure, chapter order and entry format. Check it before changing grouping or layout. Older specs and meeting notes are in `specs/`.
