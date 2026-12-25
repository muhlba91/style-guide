# Tone and Surface Style

## PRIN-08 · must · common · stated

- Rule: Keep the tone grounded; no exaggeration, hype or superlatives; name the literal mechanism or number instead of a metaphor or dramatic label; a plain factual statement or feature list is not hype.
- Why: stated.
- Good: `This should fix the timeout.`; `The pod exceeds its 512 Mi limit.`
- Bad: `This completely eliminates all timeout problems!`; `The cluster is bleeding memory.`
- Source: stated 2026-11-18, tone; 2026-12-13, literal wording. Evidence: human replies use `should fix`, `hopefully`, `might be`; AI-written README text ("integrates seamlessly") is the counter-example.
- Check: judgment

## PRIN-09 · must · common · stated

- Rule: Write in English by default, for code, comments, docs, commits and issues.
- Why: stated; recipients and public repos.
- Good: `// retry once if the socket is closed` and a commit `fix: handle empty response`.
- Bad: a German comment or commit subject in a public repo.
- Source: stated 2026-11-18, English by default. Evidence: Email is out of scope (see MAIL rules).
- Check: judgment

## PRIN-10 · must · common · observed

- Rule: Write impersonal, present-tense, declarative prose; address the reader as "you" only in direct instructions; no marketing wording (superlatives and hype adjectives such as "powerful", "seamless"); a factual feature list is fine.
- Good: `The stack is deployed via pulumi up.`
- Bad: `You will love how seamlessly the powerful stack deploys.`
- Source: all human READMEs 2021-2025 (17 of 17); counter-example is AI text in watermeter.
- Check: judgment

## PRIN-11 · must · common · observed

- Rule: Do not use em dashes; use a colon, comma, semicolon or parentheses; use `->` only in commands and on lecture slides; an en dash may separate the parts of a lecture slide subheader.
- Why: the most reliable sign of AI-written text in the evidence.
- Good: `v6-only features are unavailable; their calls fail.`
- Bad: the same sentence with an em dash between the clauses.
- Source: 0 em dashes in 8 human README sets and about 95 emails; 13 to 20 per file in AI-assisted docs (applications, teaching documents), 2026. Lecture slide exception: stated 2026-12-25.
- Check: judgment (a grep for the character works)

## PRIN-12 · must · common · stated

- Rule: Do not use emoji in code, comments, docs, headings, commit subjects, PR titles, PR and issue replies or script output, status symbols such as check marks, crosses, warning signs and colored circles included; Markdown task boxes `- [x]` are not symbols; only chat app messages, not email, PR or issue text, may rarely carry a smiley or shrug; generated content such as an all-contributors table is exempt.
- Why: no emoji in 17 of 17 hand-edited READMEs; fluff. About one reply in three to strangers ended with a thumbs up or smile; that is not the standard.
- Good: `done: 3 created, 1 skipped`.
- Bad: a check-mark symbol prefix on status lines.
- Source: stated 2026-11-18, emoji in replies; 2026-12-13, emoji in chat and status symbols. Evidence: only AI-era exceptions (vault info callout, KRR report bullets, shell validator output), 2026.
- Check: judgment

## PRIN-13 · must · common · observed

- Rule: Do not decorate: no banners, box-drawing lines, ASCII art frames or all-caps emphasis in output, comments or docs.
- Good: `### docker ###` as a plain section label in provisioning scripts.
- Bad: a framed multi-line header made of drawing characters.
- Source: box-drawing banners appear only in AI-era shell scripts (applications `validate-manifests.sh`, HA `util.sh`, 2026); the owner's own scripts use short labels.
- Check: judgment

## PRIN-52 · prefer · common · stated

- Rule: Use plain verbs and direct sentences: no trailing "-ing" clause that claims an effect ("..., ensuring X"), "serves as", "not just X but Y", nominalized verb behind an empty verb such as "perform a validation", or words such as comprehensive, crucial, delve, leverage, pivotal, robust, showcase, spearhead or utilize.
- Good: `The hook validates the config.`
- Bad: `The hook serves as a robust gate, performing a validation of the config, ensuring consistency.`
- Source: stated 2026-12-13, plain wording.
- Check: judgment

## PRIN-53 · prefer · common · stated

- Rule: Give a caveat its own sentence; use no nested parentheses and at most one parenthetical per sentence.
- Good: `Restart the service after the change. The cache is lost.`
- Bad: `Restart the service (after the change (the cache is lost)).`
- Source: stated 2026-12-13, caveats.
- Check: judgment

## PRIN-55 · prefer · common · stated

- Rule: Use backticks only for code literals such as commands, paths, flags, identifiers and values as written in code or config, not for numbers in prose, acronyms, issue IDs or status names; fix versions in replies keep them (PR-14).
- Good: run `make check`; #12 is closed after 30 s.
- Bad: issue `#12` is `closed` after `30 s`.
- Source: stated 2026-12-13, backticks.
- Check: judgment
