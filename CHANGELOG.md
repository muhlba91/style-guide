# Changelog

One line per change to the guide: date, what changed, with the rule ID where a rule changed. Written by `style-update`. Retired IDs are in `common/retired.txt`.

## 2026-12-28

All stated.

- README-12 (new): info box for fully AI-generated repos.
- PRIN-58, PRIN-59 (new): latest release for new dependencies, unmodified upstream base images.
- PRIN-60 (new): full checks on the last commit of a pull request.
- PRIN-38: raised from `lean` to `prefer`.
- DOC-17: a box another rule requires is allowed.
- Digests: PRIN-59 is in the repo setup and Dockerfile digests; the `core.md` budget is 2700 tokens.

## 2026-12-25

All stated.

- LECT-01 to LECT-15 (new family, `common/writing/lecture-slides.md`): content and form of lecture slides.
- TYPST-04 to TYPST-07 (new): slide deck code, tables and rendering.
- PRIN-11: `->` is allowed on lecture slides.
- PRIN-51: lecture slides may recap and repeat.
- PRIN-04, PRIN-05: exceptions for lecture slide prompts and repetition.
- PRIN-11: an en dash may separate the parts of a lecture slide subheader.
- Index check: rows with backticked labels are now checked; the Typst index is corrected.

## 2026-12-19

All stated.

- ADR-01 to ADR-07 (new family, `common/writing/adr.md`): architecture decision records, with a template; ADR-01 is also in the PR digest.
- DOC-02: the H1 of a decision record carries its number.
- CI-12 (new): omit `name:` on workflow steps unless telling repeated steps of the same action apart.

## 2026-12-14

- Documentation review: README-01, DOC and evidence wording, links and accuracy fixes; no rule changes its meaning or strength.
- PR-02: PR-03 and PR-05 are exceptions (stated).
- PY-13: test methods need no docstring (stated, PY-06).
- K8S-02: the fixed layout files of K8S-01 keep their names (stated).
- PR-10: Title Case applies to issue titles only, PR titles follow PR-01 (stated).
- SH-10, PRIN-33, K8S-10: confirmed (stated).
- MISE-01: reduced to the `lockfile = true` setting, pins stay in PRIN-39 (stated).
- GO-13, PY-19, PY-22, PY-25: retired, they were examples and not rules (stated).
- Rule format: a Rule may take more than one sentence, Bad is optional (stated).

## 2026-12-13

All stated.

- PRIN-08: name the literal mechanism or number, no metaphor or dramatic label.
- PRIN-12: status symbols are emoji too, task boxes are not; only chat app messages may rarely carry a smiley or shrug.
- PRIN-51 to PRIN-57 (new): no closing summary; plain wording; caveats and parentheses; no drafting history in shared documents; backticks for code literals only; planned is not done; who and when for actions.
- DOC-24, DOC-26, DOC-27 (new): each fact once, order by impact, expand unfamiliar acronyms.
- CHAT-01 to CHAT-03 (new family, `common/writing/chat.md`): lowercase, no bold or italics, numbered asks.
- RB-07: scoped to runbooks and docs.
- COMMIT-20: no commit without a type; `no_type` removed from the template and the guide repo; `default_install_hook_types` installs the commit-msg hook.
- Out of scope: JavaScript, Jinja2 templates, systemd units.
- Digests: PRIN-52, 53, 55 and 57 join `core.md` (budget 2600); DOC-26 and DOC-27 join the PR and issue digest; chat has its own lookup row.

## 2026-12-04

- PRIN-42, PRIN-50, DOC-02, DOC-04, DOC-08: rumdl replaces markdownlint (stated); the gate is `rumdl check`, the config `.rumdl.toml` with MD057 disabled. `ALLOWED_TOOLS` names rumdl; the new-repository checklist, the mise note and the guide repo (mise without Node, `.rumdl.toml`, `lint-markdown`) follow.

## 2026-11-23

- PRIN-42: lint with the linters that make sense for the repo; a file type alone does not justify one.
- PRIN-50: yamllint is the exception to pinning linters in `mise.toml`; it comes from a local install (its mise build breaks Python 3.15 repos).
- YAML-04: yamllint only where hand-written YAML is a main artifact, from a local install.
- CI-11 (new): actionlint in every repo with workflows, as a pre-commit hook and a required PR job. CI-04 gate list and CI-09 example follow.
- Guide repo: yamllint removed (mise, `.yamllint.yml`, `lint-yaml`), actionlint added (mise, pre-commit hook, `verify.yml` job). YAML-01 and YAML-03 checks are judgment.
- New Repository Checklist: linter configs only where the linter fits; actionlint for workflows.

## 2026-11-19

- CI-01: when every job of a workflow needs the same permissions, set exactly those scopes once at the top level (never `write-all`). The guide's `scorecard.yml` now uses top-level `contents: read` (was `read-all`).
- PULUMI-05: `cfg.GetObject` is allowed when the whole config key is optional.
- COMMIT-05: `ci`, `deps` and `release` are scopes, never types.
- K8S-02: a file may bundle the tightly coupled resources of one app and carry the app name (exception to `<kind>-<name>.yaml`).
- K8S-11: certificate through the `ListenerSet` annotation; Gatus annotation on Helm-values routes, on hand-written `HTTPRoute` manifests only when the app should be probed.
- COMMIT-02: `perf` joins the types; COMMIT-19: both release commit forms are named.
- DOC-18 (new): text meant to be copied goes in a fenced code block, not inline.
- K8S-12: only values shared by more than one manifest go into `cluster-configuration.yaml`, which the owner usually edits; a single-use value may stay a literal.
- README-03: the OpenSSF Scorecard badge comes from `api.scorecard.dev`, the other badges from shields.io.
- README-05: mise is linked once in Requirements and named without a second link in the Development opener (resolves a conflict with DOC-03).
- New Repository Checklist: the secret scan runs in CI too.
- K8S-11 and K8S-10 (ExternalSecret) no longer name a third party's annotation key or API version; Working Rules, `style-audit` and `style-update` now say to name such keys and fields only when the owner requires them and a review would miss them, and never API versions.
- Install script replaces only links into this repository; the README gained install caveats, usage, model choice, token load and how to change or extend the guide; the global instruction is a copyable block.
- Consistency fixes: sources rows for YAML, CONF and MAKE, Nix evidence wording, conform note in COMMIT-20, AI trailer wording, skills stop with a clear message when no guide root exists.
- New Repository Checklist (principles README, shown in the `repo-setup` digest): a soft list of default files, not a rule.

## 2026-11-18

- Initial rule set, reviewed by two independent audits and the owner's interview.
- All open questions answered and recorded as `stated` rules.
- GO-30 to GO-37 are now PULUMI-01 to PULUMI-08.
- K8S-17 and K8S-18 are now YAML-03 and YAML-04; K8S-19 to K8S-21 are CONF-01 to CONF-03; K8S-14 and K8S-16 are RENOV-05; the other K8S rules were renumbered K8S-01 to K8S-13 before the first publication, so older K8S numbers outside the guide do not map. Retired IDs: `common/retired.txt`.
- New families: PULUMI, YAML, CONF, MAKE.
