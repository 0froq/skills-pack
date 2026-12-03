# Fallback PR description skeleton

## When

1. Look for a PR template in two layers.
   - In the repo: `.github/`, then the repo root, then `docs/`. Valid names are
     `PULL_REQUEST_TEMPLATE.md` and a `PULL_REQUEST_TEMPLATE/` directory.
   - If the repo has none: the owner's `.github` repository, meaning
     `<org>/.github` for an org-owned repo or `<user>/.github` for a user-owned
     one, with the same `.github` then root then `docs` order.
2. If a template exists, its required headings are kept verbatim and filled
   honestly. They go last. The analysis sections below lead.
3. If a template machine-checks order, or the CONTRIBUTING states one, follow
   the template's order for that repo and stay consistent there.
4. If none exists, use the skeleton below every time for that repo. Do not
   invent a new structure per PR.

## Repo-level overrides

A repo may keep its own fixed skeleton. Put it in the repo, next to the code that
needs it (`docs/`, `contributing.md`, or an `AGENTS.md` section), and point at it
from the task. A repo skeleton keeps the same content types as the default and
may differ in wording.

Never invent a one-off structure inside a task prompt. Point the agent at this
file or at the repo's own skeleton.

## Order inside the body

1. The summary section, named as the template names it when it has a name for
   it (`Description`, `Summary`, `What changed`).
2. The analysis sections that apply: `### Options`, `### Evidence`, a
   `Still open` line, risks.
3. The template's own requirements, verbatim: checklists, type-of-change boxes,
   screenshot slots.

## Required content

1. **Related issue** when one exists. One per line so GitHub renders each as an
   issue card. Auto-close with `Fixes #N`, `Closes #N`, or `Resolves #N`. Use
   `Related to #N` or `Refs #N` for issues the PR should not close. Omit the
   lines when there is truly no issue.
2. **What became possible, then why this approach**, under `### Description`.
3. **What shows it works**, under `### Test`.

`### Test` opens with one sentence naming the tests this PR adds, and for a fix
the one that fails on the base branch. Then paste the real output. It carries
evidence, not counts, and not a list of the repo's own checks passing. "Loaded
tests pass" and "`vp check` passes" are not content. The full rules are in the
skill body, under `Tests`.

## Default skeleton

The first line is the issue keyword, with no Linked-issue heading. Then open
headings for Description and Test. Twenty-five lines total, code blocks
excluded.

```markdown
Fixes #N

### Description

<!-- was impossible: X. Now: Y. Then why this approach, three sentences max -->

### Test

<!-- one sentence on the tests, then the real output -->
```

Use `Related to #N` or `Refs #N` instead of `Fixes #N` when the PR should not
auto-close. Omit the first line when there is no issue.

Prefer not to add a standalone `### Context`. Fold background into
`### Description`. Add it only when the material is necessary and independent
enough to carry its own heading, between `### Description` and `### Test`.

## Additions by decision type

The skill body decides which of these a given PR needs. The default skeleton is
only the floor.

- **`### Options`** for a proposal. A table of what was considered, the cost of
  each, and which one this PR takes. Include doing nothing. The table is the
  question, so no separate "please give feedback" paragraph.
- **A `Still open` line** when the diff answers part of what the issue asks
  for. Name the part of the issue that stays open, in the issue's own words,
  and why. Never a thing the reader has no context for.
- **A risks or migration note** when there are real failure modes, a migration,
  or an external effect.

## Not additions

- No reading guide. Do not add a "where to look" or "reviewer focus" block.
- No attribution and no review status, unless froQ asks for the claim. That
  claim lives at the top of the body and is described in the skill body.
- No filler, no empty scaffolding, no `Fixes` in a commit message.

## Stability

Same repo, same structure on every PR. Our analysis sections keep their order.
The template's own sections always come last. In a repo that machine-checks the
template, the template's order wins there instead. Only the body text under each
heading changes with the work.
