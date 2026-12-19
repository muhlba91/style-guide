# Architecture Decision Records

Evidence: the format the owner agreed on 2026-12-19 and the first five records of flight-briefing-backend and flight-briefing-frontend (AI-written). It is the Nygard format plus the alternatives section of MADR. Concision applies (PRIN-01).

## ADR-01 · must · common · stated

- Rule: Add a decision record (ADR) in the same pull request when a choice is costly to reverse and had real alternatives; write none for choices that are cheap to swap, and prefer too few over too many.
- Good: a record for the UI framework, the API style or the Content Security Policy.
- Bad: a record for the linter, a command line library or the folder layout.
- Source: stated 2026-12-19, ADR scope.
- Check: judgment

## ADR-02 · must · common · stated

- Rule: Store a record as `docs/adr/NNNN-<title>.md`, numbered per repository from `0001`, with a title that states the decision; start the H1 with the number.
- Good: `0002-strict-csp-without-nonces.md` with `# 2. Strict CSP Without Nonces`.
- Bad: `csp.md` with `# Content Security Policy`.
- Source: stated 2026-12-19, ADR format.
- Check: judgment

## ADR-03 · must · common · stated

- Rule: Follow the template in `common/writing/adr.md`: one status line with the date of the decision, then the sections Context, Decision, Alternatives and Consequences; add More Information only when it holds something; leave out authors, tags and scores.
- Good: `Accepted, 2026-12-19` below the H1, then `## Context`.
- Bad: a metadata table with deciders, or an empty `## More Information`.
- Source: stated 2026-12-19, ADR format.
- Check: judgment

## ADR-04 · must · common · stated

- Rule: Give each rejected alternative one bullet with the reason it was not chosen, and name a close second as such.
- Why: the reason against the alternatives is what a later reader looks for.
- Good: `- **Nonces:** need a new value per response, which a cached app cannot have.`
- Bad: a list of pros and cons for every option.
- Source: stated 2026-12-19, ADR format.
- Check: judgment

## ADR-05 · must · common · stated

- Rule: Use the status `Accepted`, `Superseded by` with a link to the new record, or `Deprecated` when the decision no longer applies and has no replacement; use no `Proposed`, the open pull request is the proposal.
- Good: ``Superseded by [`0007-use-chi.md`](0007-use-chi.md), 2027-03-01``
- Bad: `Status: Proposed` in a merged record.
- Source: stated 2026-12-19, ADR format.
- Check: judgment

## ADR-06 · must · common · stated

- Rule: After the merge change only the status line and typos; record a new decision in a new record.
- Good: a new record 7, and record 2 marked as superseded.
- Bad: the Decision section of record 2 rewritten.
- Source: stated 2026-12-19, ADR format.
- Check: judgment

## ADR-07 · prefer · common · stated

- Rule: Keep a record to about half a page, in the present tense, and understandable without private documents.
- Source: stated 2026-12-19, ADR format.
- Check: judgment

## Template

```markdown
# N. Title That States the Decision

Accepted, YYYY-MM-DD

## Context

The problem and the constraints that decide it, in 1 to 3 sentences.

## Decision

What is chosen, in the present tense.

## Alternatives

- **Option:** why it was not chosen, in one line.

## Consequences

- What this makes easier, harder or impossible, and how it is checked.

## More Information

Optional, delete if empty: public links, measurements, or what would reopen the decision.
```
