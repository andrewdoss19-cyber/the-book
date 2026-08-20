# The Book

Public repository for a long-form web novel planned for 2,000+ installments.

## Start writing

1. Copy `templates/chapter-template.docx` into the appropriate `manuscript/volume-NNN/` folder.
2. Rename it using `CCCC-short-title.docx`, where `CCCC` is the zero-padded chapter number (for example, `0001-the-awakening.docx`).
3. Fill in the chapter number and title inside Word, then write the chapter.
4. Update `catalog/chapters.csv` with the title, volume, status, and publication information.
5. Commit the chapter and catalog update together.

The four-digit chapter prefix keeps files in reading order through chapter 9,999. Volumes are organizational batches, not necessarily story arcs; create additional `volume-NNN` folders as needed.

## Repository map

- `manuscript/` — public chapter files, grouped by volume
- `templates/` — master Word chapter template
- `catalog/chapters.csv` — searchable master chapter index
- `series-bible/` — public-facing canon, character, location, and timeline material
- `assets/` — covers, maps, and other public media
- `admin/` — release checklist and project conventions

## Important publishing rules

- Everything committed here becomes publicly visible after the repository is pushed.
- Keep passwords, addresses, private research, contracts, and unpublished private notes outside this repository.
- Never edit `chapter-template.docx` as a chapter; always work from a copy.
- Microsoft Word lock files (`~$...docx`) and common temporary files are ignored.
- `.docx` files use Git LFS because Word files are binary and can make a long-running repository grow rapidly.

## Rights

Public visibility does not waive copyright. See `RIGHTS.md`.
