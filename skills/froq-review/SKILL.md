---
name: froq-review
description: "Review a pull request, someone else's or the one you just wrote. Covers reading intent before code, judging implementation against the repo's own standards, verifying each finding before reporting it, and either drafting a review froQ can post or gating your own change before its PR. Use when froQ asks to review a PR, or before drafting a PR for a change you finished yourself."
license: MIT
metadata:
  author: froQ
  version: "0.2.0"
  source: Hand-written from mattpocock/code-review, warpdotdev/review-pr, and addyosmani/code-review-and-quality methodology. https://github.com/0froq/skills-pack
---

# froq-review

Reviewing a pull request. Two products: a draft review froQ posts himself when
the PR is someone else's, and a gate on your own change before its PR exists.
The value in both is fewer, verified findings, not more comments.

## Scope

A PR on a repo froQ maintains or contributes to, or the diff you just wrote
before it becomes one. Not the contribution process around it
(`froq-os-contrib`). Slimming a change down to its smallest correct form is
`simplify`, which runs after this gate, not instead of it.

## Read order

1. **The description and the linked issue.** What did this claim to do? Without
   the intent nothing below can be judged. If there is no issue, take the
   description as the claim and say so in the review.
2. **The tests.** They state what the author believes the behavior is. Compare
   that belief with the claim above before reading the implementation.
3. **The implementation**, file by file, with the two axes below.
4. **CI and the verification story.** Green checks, or an explanation of what
   was run by hand and what was not.

## Two axes

Judge separately and report separately. A change can pass one and fail the
other, and merging the two lets one mask the other.

**Intent.** Does it do what was asked?
- Asked for and missing, or partial.
- Present but not asked for. That is scope creep, and it is a finding.
- Implemented, but the implementation looks wrong.

**Standards.** Does it follow this repo's own rules?
- Read `CONTRIBUTING.md`, `AGENTS.md`, `.editorconfig`, and any standards doc
  the repo documents before judging.
- Repo standards override your defaults. Where the repo endorses something you
  would flag, drop it.
- Skip anything the tooling enforces. If the linter or formatter would catch it,
  it is not a review finding.
- The smell baseline in [references/smells.md](references/smells.md) applies
  where the repo documents nothing. Each one is a labelled judgement call, never
  a hard violation.

## Before reporting a finding

This is the part that decides whether the review is worth reading.

- **Check the reachability.** Find the callers, guards, and tests that reach the
  changed line. If one of them rules the problem out, drop the finding.
- **Separate what the PR did from what was already there.** A pre-existing defect
  is a note, not this PR's fault.
- **Point at a line.** If you cannot name `path:line`, it does not go in the
  review. A vague concern becomes top-level context at most.
- **Zero findings is a valid answer.** Do not manufacture one so the review
  looks thorough.
- **No style the tooling owns**, no preference dressed as a defect, no
  "consider perhaps maybe".

If a test looks like it does not cover the change, prove it rather than assert
it: invert one condition the diff adds, run the suite in a throwaway worktree,
and restore the file. A mutation that stays green names the missing test case.

## Severity

Three levels. Anything that does not fit one of them probably is not a finding.

- **Blocking.** Bug, security issue, data loss, or behavior the PR claims that
  does not happen. Must be fixed before merge.
- **Follow-up.** Real problem that does not block this merge. Say it should be
  filed, and say where.
- **Nit.** Optional, and only with a concrete replacement. Without one, drop it.

Order by what matters: blocking first, then follow-up, then nits. One structural
problem and ten nits is a review about the structural problem.

## Dependency changes

A dependency added or bumped is a change like any other.

- Read the lockfile diff, not just `package.json`.
- One dependency per change. A bulk bump hides which package broke the build.
- Read the changelog for a major bump, and do not trust the patch level.
- If coverage around the dependency's behavior is thin, that gap is the finding.

## Your own diff

Every PR gets this pass before any claim or PR text is written, however small.
The rules above still apply. Four things change.

**The acceptance list is the issue, not your implementation.** Read the issue as
if a stranger wrote it, write down what it says must become true, then check each
item against the diff. Testing your change against your own intent is how a
self-review passes everything.

**Read the diff cold.** `git diff upstream/main...HEAD`, whole, in one pass,
before opening any file you remember editing. Memory fills in what you meant to
write. The diff does not.

**Every claim you plan to make gets checked against code.** If the PR body or the
claim comment will say a behaviour changed, find the line and the test that make
it true. A claim written before it is verified is the one thing that reaches the
PR unexamined.

**Scope creep is the finding you are most likely to miss,** because it came from
your own judgement. Anything in the diff the issue does not ask for is either
part of the same root cause, or it comes out.

The product is not a review to post. It is a finding list with severities, each
entry ending as fixed or rejected with a reason. Zero findings is a normal answer
for a small careful change, and inventing one to look thorough is the same
failure as a padded PR body.

A blocking finding is fixed, then the gate runs again. There is no path where a
known defect ships with a sentence describing it.

## Output

When the PR is someone else's, deliver a draft in this shape:

1. A short summary: what the PR does, then the findings ordered by severity, then
   one line naming the single most important thing.
2. Per-line comments as `path:line` plus the text froQ would post there.
3. A proposed recommendation, marked as a proposal. The verdict is froQ's.

Write it as fenced blocks or a file froQ can copy from. Polish through
`external-copy-polish` only if froQ will post it verbatim.

No compliments, no "LGTM", no padding about what was done well unless froQ asked
for that separately. Quantify when you can: "this adds one query per item" beats
"this could be slow".

## Boundaries

- Never post, approve, request changes, or react. Drafts only.
- Never push to the author's branch. A fix goes to froQ as a diff or a patch.
- No review of code the diff does not touch, beyond a note in the summary.
- No findings you could not point at a line for.
- No invented severity: if nothing blocks merge, say nothing blocks merge.
- No known defect handed off unfixed. A blocking finding is fixed and the gate
  re-runs, or the work is not done.

## Hand-offs

- Slimming the diff after the gate: `simplify`
- Upstream contribution flow, claim comments, push gates: `froq-os-contrib`
- PR body drafting for froQ's own PRs: `froq-create-pr`
- Posting tone and mechanics: `external-copy-polish`

## References

- [smells](references/smells.md): the code-smell baseline used when a repo
  documents no standards of its own
