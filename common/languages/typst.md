# Typst

Evidence: curriculum-vitae (one human edit `1ba2f15`, 2026-10; CI `58eeb98`, 2026-08) and, for slide decks, a course material repo (2026-12). Deltas against `../principles/` and `../writing/prose.md`.

## TYPST-01 · prefer · typst · observed

- Rule: Format with `typstyle --wrap-text=sentence --line-width 160` locally and in CI; build through a script that downloads fonts into a git-ignored `fonts/`.
- Source: CV README and workflow; the only line-width rule in the owner's repos.
- Check: tool:typstyle

## TYPST-02 · lean · typst · observed

- Rule: Write CV bullets one achievement per bullet, verb first, with concrete scope (customers, team size, technology), semicolon-chained clauses, no first person and no self-praise.
- Good: `Led a five-person team through a platform migration; introduced code review and automated deploys.`
- Bad: `Was responsible for various tasks around servers.`
- Source: `1ba2f15` rewrote vague bullets into specific ones (human).
- Check: judgment

## TYPST-03 · lean · typst · observed

- Rule: Write dates as `MM/YYYY - MM/YYYY`, the title line as `Role · Role · Role`, and contact items separated by `|`; extract repeated markup into named helpers (`contact-item`, `contact-sep`).
- Source: `1ba2f15`.
- Check: judgment

## TYPST-04 · prefer · typst · stated

- Rule: In slide decks, keep topic files free of course facts and pass those in from the course's own files.
- Source: stated 2026-12-25, lecture deck code.
- Check: judgment

## TYPST-05 · must · typst · stated

- Rule: In slide decks, wrap exercises in the repository's exercise slide function (such as `exercise-slide`) so a build can leave them out; discussion prompts may stay plain slides.
- Good: `#let slide-bug-reports-task() = advanced-exercise-slide[...]`
- Source: stated 2026-12-25, lecture deck code.
- Check: judgment

## TYPST-06 · prefer · typst · stated

- Rule: In slide decks, leave table styling to the shared theme; set no borders or fills on a single table.
- Source: stated 2026-12-25, slide tables.
- Check: judgment

## TYPST-07 · prefer · typst · stated

- Rule: Render every changed slide and look at it for overflow and lost characters.
- Source: stated 2026-12-25, slide rendering.
- Check: judgment
