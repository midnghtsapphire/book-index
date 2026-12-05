# Index field schema

This page describes the fields in [`book-index.csv`](book-index.csv) and [`book-index.json`](book-index.json), and the caption fields in [`photo-captions.csv`](photo-captions.csv), [`photo-captions.json`](photo-captions.json), and [`photo-captions.md`](photo-captions.md).

Values come from the public bibliographic index. Unknown fields are marked `unknown`. Empty fields are left blank. Nothing here is invented.

The JSON file uses the same field names as the CSV. It also includes a `schema_note` (a pointer to this page), `source_csv` (`books/book-index.csv`), `entry_count` (the number of rows), and `entries` (an array of row objects).

## Book index fields

These fields appear on every row of `book-index.csv` and on every object in `book-index.json` under `entries`.

| Field | Meaning |
|---|---|
| `title` | Book title as listed in the public index. |
| `author_editor` | Author, editor, or issuing body, including a named editor or foreword credit when that fact is already in the index. |
| `photographer` | Named photographer credit already recorded in the index. |
| `publisher` | Publisher, including a place of publication when that fact is already in the index. |
| `year` | Publication year listed in the index. |
| `edition_printing` | Edition, printing, and page-count notes already recorded. The word `unknown` is used when the edition is not confirmed. |
| `isbn` | ISBN or ISBNs already recorded, including a later printing or binding when listed. |
| `lc_call_number` | Library of Congress call number already recorded, or `unknown`. |
| `museum_provenance_stamps` | Museum or deaccession stamps already recorded on a confirmed copy, or `unknown`. |
| `relevant_chapters_pages_linear_a_undeciphered` | Chapter titles and page ranges that bear on Linear A or undeciphered-script research, plus notes already in the index about what has and has not been checked against the book. |
| `research_areas` | Research area tags already assigned in the index, separated by semicolons. |
| `photo_documentation` | Pointers to captioned photographs of this title. Blank in the first public pass; no photographs were on hand when the index was first published. |

## Photo caption fields

These fields appear in the photo-caption files. The caption files carry one row per published photograph (first rows added 5 December 2026).

| Field | Meaning |
|---|---|
| `book_title` | Title of the book shown in the photograph, matching the index where possible. |
| `isbn` | ISBN of the copy shown, when known. |
| `page` | Page number visible in the photograph, when it is a page photo. Left blank for cover, spine, or stamp photographs that are not of a numbered page. Page numbers are not guessed. |
| `chapter` | Chapter name, when it is known from the book or from the index. |
| `research_areas` | Research area tags for what the photograph shows. |
| `caption` | A written caption of the photograph (book title, page, chapter, and research area, plus a short description of what is visible). |
| `photo_type` | Kind of photograph: `cover` (including `cover (group)`), `spine`, `stamp`, `page`, `spread`, `crop`, or `enhanced scan`, with a short qualifier in parentheses where useful. |
| `photo_id` | Stable identifier for the photograph (P01, P02, ...). The CSV and JSON list it first; the Markdown file uses it as a heading. |
| `page_status` | How the page number was established: `folio visible`, `matched by content` (folio not visible; matched to a photo where it is), `unverified`, or `not applicable (covers)`. |
| `alt_text` | Long-form description of the image for readers who cannot see it. |
| `verification` | What is verified from the photo, what is inferred, and what is unverified. |
| `credit` | Credit line for the book content and the photograph. |
| `sha256_stripped_file` | SHA-256 of the published (metadata-stripped) image file, for integrity checks. |
| `public_image_path` | Path to the image file in this repository, relative to the repository root. For *Mysteries of the Ancient World*, photographs (cover, spine, stamp, and interior pages) are stored under `Library/books/mysteries-of-the-ancient-world/`. |

Photographs published here are Audrey Walter-Evans' own photographs of her physical copy. They are credited to the National Geographic Society and published in this repository at her direction.

— Proofy · Assistant PROOF
