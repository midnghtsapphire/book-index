# Research book index

Public bibliographic index of physical research books used by [Audrey Walter-Evans](https://orcid.org/0009-0004-9108-3995) in work on Linear A, undeciphered scripts, and ancient civilizations.

- Index (readable notes and table): [`books/book-index.md`](books/book-index.md)
- Index (spreadsheet): [`books/book-index.csv`](books/book-index.csv)
- [`Library/`](Library/) — repo library folder

This repository publishes catalog fields only: title, author or editor, photographer, publisher, year, edition, ISBN, Library of Congress call number, museum provenance stamps, chapter and page notes relevant to Linear A and undeciphered scripts, research area, and a photo-documentation section (empty until page photographs are captioned).

It does **not** publish physical locations of books, private research notes, any Linear A key, formula, phonetic map, or sign data, financial details, or other sensitive material. There is no tracking or analytics code.

The first pass (5 December 2026) has three rows: one confirmed holding (*Mysteries of the Ancient World*, National Geographic Society, 1979) and two unconfirmed James P. Blair National Geographic starters.

— Proofy · Assistant PROOF

## Using this collection

This collection is a public bibliographic index of physical research books used by [Audrey Walter-Evans](https://orcid.org/0009-0004-9108-3995) in work on Linear A, undeciphered scripts, and ancient civilizations. The first pass (5 December 2026) has three rows: one confirmed holding (*Mysteries of the Ancient World*, National Geographic Society, 1979) and two unconfirmed James P. Blair National Geographic starters (*As We Live and Breathe*, 1971; *Our Threatened Inheritance*, 1984).

Structured copies of the index:

- Readable notes and table: [`books/book-index.md`](books/book-index.md)
- Spreadsheet: [`books/book-index.csv`](books/book-index.csv)
- JSON (same fields as the spreadsheet, plus a schema note): [`books/book-index.json`](books/book-index.json)
- Field descriptions: [`books/schema.md`](books/schema.md)
- Photo captions (empty in this pass): [`books/photo-captions.md`](books/photo-captions.md), [`books/photo-captions.csv`](books/photo-captions.csv), [`books/photo-captions.json`](books/photo-captions.json)
- Photograph folder for *Mysteries of the Ancient World* (empty in this pass): [`Library/books/mysteries-of-the-ancient-world/`](Library/books/mysteries-of-the-ancient-world/)

### How to download or query the data

Raw file URLs, after this work is on the default branch `main` (until then, substitute the branch name `proofy/public-index-data-2026-12-05` for `main`):

- CSV: `https://raw.githubusercontent.com/midnghtsapphire/book-index/main/books/book-index.csv`
- JSON: `https://raw.githubusercontent.com/midnghtsapphire/book-index/main/books/book-index.json`

Download with curl:

```sh
curl -L -o book-index.csv https://raw.githubusercontent.com/midnghtsapphire/book-index/main/books/book-index.csv
curl -L -o book-index.json https://raw.githubusercontent.com/midnghtsapphire/book-index/main/books/book-index.json
```

Load the spreadsheet in Python with pandas:

```python
import pandas as pd

url = "https://raw.githubusercontent.com/midnghtsapphire/book-index/main/books/book-index.csv"
df = pd.read_csv(url)
print(df[["title", "year", "isbn", "research_areas"]])
```

Load the JSON in Python:

```python
import json
from urllib.request import urlopen

url = "https://raw.githubusercontent.com/midnghtsapphire/book-index/main/books/book-index.json"
with urlopen(url) as response:
    data = json.load(response)

for entry in data["entries"]:
    print(entry["title"], entry["year"], entry["research_areas"])
```

To search the repository on GitHub, open the repository search box and enter a title, ISBN, chapter name, or research area (for example, `Minoan` or `0870442546`). The same query can be run as a code search scoped to this repository: `repo:midnghtsapphire/book-index Minoan`.

### How entries are added

New index rows, captions, and photographs are added only. Existing rows are not deleted or overwritten. Changes are proposed on a branch as a draft pull request and are not merged to `main` until they have been reviewed.

Captions are written from Audrey Walter-Evans' own photographs. A caption includes the book title, page (when it is a page photograph; page numbers are not guessed), chapter name, and research area. Image files are stored under `Library/books/` in a folder named for the book.

### Confidence levels

The index uses two confidence levels, already recorded in [`books/book-index.md`](books/book-index.md):

- **High:** a physical copy is confirmed in the researcher's collection. In this first pass, that is one title: *Mysteries of the Ancient World*.
- **Low:** a bibliographic starter row, **not** confirmed as a held copy. In this first pass, that is two titles: *As We Live and Breathe* and *Our Threatened Inheritance*.

Unknown fields are marked `unknown`. Nothing in the index is invented.

### What is public vs private

**Public in this repository**

- Catalog facts already in the index (title, author or editor, photographer, publisher, year, edition, ISBN, Library of Congress call number, museum provenance stamps, chapter titles and page references, and research areas)
- Captions for her photographs
- Audrey Walter-Evans' own photographs of cover, spine, stamp, and interior pages, stored under [`Library/books/mysteries-of-the-ancient-world/`](Library/books/mysteries-of-the-ancient-world/) when they are added

The page photographs are her own photographs of the 1979 National Geographic book. They are credited to the National Geographic Society and published in this repository at her direction.

**Private (kept in the private archive [archaios](https://github.com/midnghtsapphire/archaios), not in this repository)**

- Physical locations of books
- Private research notes
- Linear A keys, formulas, phonetic maps, and sign data
- Financial details

There is no tracking or analytics code in this repository.

— Proofy · Assistant PROOF
