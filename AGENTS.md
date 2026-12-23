# Local Rules

Distill lectures, transcripts, and articles into terse Markdown reference notes. Follow the global baseline plus these rules:

- **Source-faithful:** Capture core concepts, mechanics, trade-offs, formulas, and concrete examples from the source. Cut filler, intros, anecdotes, and repetition; do not pad with outside facts. Flag garbled transcript terms or apparent errors instead of guessing or silently altering.
- **Structure:** Group topics under concise `##` headings. Use terse, single-idea fragment bullets with 2-space nested indentation and no trailing periods; split multi-sentence points with `;` or sub-bullets.
- **Lead-ins:** Start concepts with `**Term:**` (colon inside bold) and a lowercase inline definition (keep proper nouns/acronyms capitalized). Follow with sub-bullets for types, details, or plain summary sub-bullets. Omit inline text only when no single definition fits and multiple distinct points exist. Write inline examples as `; *e.g.* ...`.
- **ASCII first:** Prefer ASCII over Unicode (e.g., `->`, `<=`, `>=`, `!=`, `-`, `...`, `^`, straight quotes). Use Unicode only when no ASCII equivalent exists (e.g., `₹`).
- **Hyphenation:** Hyphenate compound terms like `edge-case`, `brute-force`, `dry-run`, and compound modifiers consistently; keep standard multi-word technical terms open (e.g., `main memory`, `cache invalidation`).

Reference example:
```md
## Cache
- **Cache:** small high-speed memory buffer that stores copies of data from frequently used main memory locations
- **Locality of Reference:** tendency of a program to access same set of memory locations repetitively over a short period of time
  - **Temporal:** re-use of specific data within a relatively small time duration; *e.g.* variable in a loop
  - **Spatial:** use of data elements within relatively close storage locations; *e.g.* array traversal
  - temporal is locality in time, while spatial is locality in space
```