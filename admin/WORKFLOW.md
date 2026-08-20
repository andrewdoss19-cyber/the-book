# Writing and release workflow

## Chapter lifecycle

Use one of these status values in `catalog/chapters.csv`:

1. `planned`
2. `drafting`
3. `revising`
4. `proofreading`
5. `scheduled`
6. `published`

## Safe commit rhythm

Commit after a focused writing session or meaningful revision. Use messages such as:

- `draft: add chapter 0042`
- `revise: tighten chapter 0042 dialogue`
- `publish: release chapter 0042`
- `canon: update character timeline`

Because `.docx` files are binary, GitHub cannot provide useful line-by-line text diffs. Use Word's Track Changes for editorial review and Git history for whole-file versions.

## Before publishing

1. Confirm the chapter filename and internal chapter number match.
2. Accept or intentionally retain tracked changes.
3. Remove private Word comments and personal metadata if required.
4. Run spelling and grammar review.
5. Update the catalog row.
6. Commit and push.

## Scaling beyond 2,000 chapters

- Keep chapter identifiers permanent, even if a chapter title changes.
- Use one document per chapter; do not build one enormous Word file.
- Start a new volume folder every 100 chapters unless the story has a better natural grouping.
- Store large cover art and other binary media through Git LFS.
- Tag published milestones, for example `volume-001-complete`.
