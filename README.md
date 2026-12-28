# Carl Sagan Library

A plain-text reading edition of Carl Sagan's books and shorter writings: one Markdown file per chapter, plus compact PDFs with original covers for offline reading.

This repository is a **non-commercial study and research archive**. The texts are not ours, are not in the public domain, and are not released under an open-source license. See [License and rights](#license-and-rights) below before using anything here.

## Source and attribution

All source PDFs come from the public GitHub repository:

- **https://github.com/manjunath5496/Carl-Sagan-Books** by Manjunath Kulkarni (manjunath5496)

One exception: the *Cosmos* text was extracted from a different publicly posted PDF (`cosmos-carl-sagan-1.pdf` hosted at `uybangiaoduchdgm.net`), because its chapter structure was cleaner than `sag(6).pdf` in the source repository.

What we did here is editorial only:

- split each source PDF into one Markdown file per chapter;
- removed cover pages, tables of contents, indexes, bibliographies and other book furniture;
- cleaned running headers, page numbers and most OCR noise;
- re-OCR'd three image-only papers with Tesseract;
- generated compact PDFs with new covers and per-book themes;
- generated English and Indonesian writing voice presets from the corpus (stored outside this repository).

No new authorship is claimed over Sagan's words, and no commercial use is permitted. All rights in the underlying books, essays and papers remain with Carl Sagan's estate, co-authors, publishers and other rights holders.

## Contents

### `markdowns/` — one file per chapter

| Folder | Book | Chapters |
|---|---|---|
| `markdowns/demon-haunted-world/` | *The Demon-Haunted World: Science as a Candle in the Dark* (1995) | 25 |
| `markdowns/varieties-of-scientific-experience/` | *The Varieties of Scientific Experience* (2006; lectures 1985) | 9 |
| `markdowns/cosmic-connection/` | *The Cosmic Connection: An Extraterrestrial Perspective* (1973) | 39 |
| `markdowns/pale-blue-dot/` | *Pale Blue Dot: A Vision of the Human Future in Space* (1994) | 23 |
| `markdowns/billions-and-billions/` | *Billions and Billions* (1997) | 19 |
| `markdowns/cosmos/` | *Cosmos* (1980) | 14 |
| `markdowns/dragons-of-eden/` | *The Dragons of Eden* (1977) | 9 |
| `markdowns/shadows-of-forgotten-ancestors/` | *Shadows of Forgotten Ancestors* (1992, with Ann Druyan) | 23 |
| `markdowns/contact/` | *Contact* (1985, a novel) | 24 |
| `markdowns/brocas-brain/` | *Broca's Brain* (1979) | 25 |
| `markdowns/intelligent-life-in-the-universe/` | *Intelligent Life in the Universe* (1966, with I. S. Shklovskii) | 35 |

Every chapter file has YAML frontmatter with `title`, `book`, `author`, `chapter` and `source`. Files are ordered by chapter number (`01-...md`, `02-...md`, ...).

### `essays/` — shorter writings and papers

| File | Work |
|---|---|
| `essays/nuclear-winter-the-world-after-nuclear-war.md` | "The Nuclear Winter: The World After Nuclear War" (1983) |
| `essays/nuclear-winter-global-consequences-of-multiple-nuclear-explosions.md` | Turco, Toon, Ackerman, Pollack & Sagan, "Nuclear Winter: Global Consequences of Multiple Nuclear Explosions", *Science* (1983) |
| `essays/a-search-for-life-on-earth-from-the-galileo-spacecraft.md` | Sagan et al., "A Search for Life on Earth from the Galileo Spacecraft", *Nature* (1993) |
| `essays/a-message-from-earth.md` | Sagan, Sagan & Drake, "A Message from Earth", *Science* (1972) |
| `essays/can-we-know-the-universe.md` | "Can We Know the Universe?" |
| `essays/why-we-need-to-understand-science.md` | "Why We Need to Understand Science", *Parade* (1989) |

### `pdfs/` — reading PDFs

| PDF | Chapters | Pages |
|---|---|---|
| `pdfs/demon-haunted-world.pdf` | 25 | 368 |
| `pdfs/varieties-of-scientific-experience.pdf` | 9 | 129 |
| `pdfs/cosmic-connection.pdf` | 39 | 203 |
| `pdfs/pale-blue-dot.pdf` | 23 | 266 |
| `pdfs/billions-and-billions.pdf` | 19 | 191 |
| `pdfs/cosmos.pdf` | 14 | 312 |
| `pdfs/dragons-of-eden.pdf` | 9 | 148 |
| `pdfs/shadows-of-forgotten-ancestors.pdf` | 23 | 362 |
| `pdfs/contact.pdf` | 24 | 320 |
| `pdfs/brocas-brain.pdf` | 25 | 303 |
| `pdfs/intelligent-life-in-the-universe.pdf` | 35 | 474 |
| `pdfs/essays.pdf` | 6 | 74 |

Each PDF has a table of contents with page numbers, chapter bookmarks, and an original cover with a book-specific color theme and cosmic line-art motif (AVA-inspired: gradients, stars, horizon glow). The covers are new artwork, not the original publisher covers; their palettes are inspired by the original editions (copper flame on black for *The Demon-Haunted World*, orange star cluster on black for *Cosmos*, rust planet and a pale dot for *Pale Blue Dot*, parchment and sage for *Shadows of Forgotten Ancestors*, and so on).

### `covers/` — cover artwork

The twelve cover plates used in the PDFs are also included as JPG images (`covers/<book-slug>.jpg`), one per book plus `covers/essays.jpg`. Each was generated procedurally for this repository; no original publisher artwork is copied.

## Quality notes

- Most books come from PDFs with a text layer. *The Dragons of Eden*, *Broca's Brain*, *Intelligent Life in the Universe* and the *Science* / *Nature* papers come from OCR, so occasional broken words or stray characters remain.
- These are reading editions, not scholarly editions. Verify quotations and page numbers against a printed copy or the original PDF before citing them in academic work.
- Some chapter epigraphs were merged into the first paragraph during extraction.

## License and rights

This repository is provided **solely for personal, non-commercial study and research**. It is not an open-source or Creative Commons release. Read the full [LICENSE](LICENSE) before copying, mirroring or reusing anything here.

In short:

- The underlying texts remain the property of their copyright holders. Sagan's works are not in the public domain.
- Do not use this repository or its contents for commercial purposes.
- Do not mirror, republish or redistribute it as if the texts were free-licensed.
- For any other use, obtain permission from the rights holders.
- Rights holders may request removal of any file; valid requests will be honoured.

Source repository: https://github.com/manjunath5496/Carl-Sagan-Books
