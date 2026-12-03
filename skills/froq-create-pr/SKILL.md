---
name: froq-create-pr
description: Draft a PR title and description for a GitHub repo, mainly upstream OSS contributions. Covers the template lookup order, what the body must carry by change type, evidence, and the draft-only boundary. Use when froQ is about to open a PR, asks for a PR description, or wants a compare link.
license: MIT
metadata:
  author: froQ
  version: "0.9.1"
  source: Hand-written. https://github.com/0froq/skills-pack
---

# froq-create-pr

Draft PR titles and descriptions. froQ opens the PR from the web UI by hand.
The agent produces the draft and links, never `gh pr create`.

## Order: our shape first, template slots last

1. **Find the template.** Two layers, same order inside each.
   - In the repo: `.github/`, then the repo root, then `docs/`. Valid names
     are `PULL_REQUEST_TEMPLATE.md` and a `PULL_REQUEST_TEMPLATE/` directory.
   - If the repo has none: the owner's `.github` repository, meaning
     `<org>/.github` for an org-owned repo or `<user>/.github` for a
     user-owned one, with the same `.github` then root then `docs` order.

   A repo-level template wins over the shared one. A repo-level skeleton in a
   `contributing` doc or the task brief also counts.
2. **Lead with our shape.** The first section carries the summary content. When
   the template has an equivalent heading (`Description`, `Summary`, `What
   changed`), use its name for that section.
3. **Analysis sections next.** `Options` for a proposal, `Evidence`, `Not in
   this PR`, risks. These are ours. A template with no slot for them does not
   remove them.
4. **Template-only requirements last.** Checklists, type-of-change boxes,
   screenshot slots. Keep their heading names verbatim, fill them honestly,
   place them after our sections.

**Presence matters, order does not.** GitHub does not enforce template order,
and a bot can only check whether a heading or a `Fixes #N` line exists. Every
heading the template requires is present, named as the template names it, in
our order rather than its own.

One exception. When a repo demonstrably machine-checks the template, or its
CONTRIBUTING states a required order, fall back to the template's own order for
that repo and keep it consistent there.

When no template and no repo skeleton exist, use
[references/fallback-skeleton.md](references/fallback-skeleton.md): first line
`Fixes #N` / `Related to #N` (no Linked heading) → `### Description` →
`### Test`.

Same repo, same structure on every PR. No per-run improvisation.

## What the reviewer has to decide

The body is sized by the decision, not by the diff. A 400-line rename needs
five lines.

| The reviewer must | Type | Body carries |
| --- | --- | --- |
| confirm it works and is safe | verify | Summary, Evidence |
| agree the design and scope are right | accept | Summary, plus risks and migration notes when they exist |
| weigh options | discuss | Summary, Options |

A PR can be two of these. A fix whose approach is contested is verify and
discuss. Present the part that blocks merge first.

Whatever the template calls its sections, the content follows this table. A
section headed `Test` carries evidence, never counts.

## Budget

The body is read by a person who will look at the diff anyway. Its job is the
things the diff cannot say: what this changes for a user, and why this way. It
is not a second copy of the change.

| Part | Limit |
| --- | --- |
| Total, excluding code blocks | 25 lines |
| Summary | One paragraph, three sentences. A second paragraph only when the change crosses packages or changes several behaviours |
| Options table | Four rows, and only when the reviewer has to choose |
| Test | One sentence, then the evidence block |
| Still open | Two entries, one line each |
| Open questions | Two at most, one line each, and only when the answer changes a follow-up rather than the merge |

Something that does not fit is not a licence to go over. Cut in this order:
mechanism narration, the detail inside Test, the Still open entries, and only
then the Options rows. What survives is the behaviour change and why this
approach.

## Sections worth writing

**Summary.** The behaviour change first: what was impossible before, what is
possible now. Then one paragraph on why this approach. No restatement of the
issue, no list of files, no walkthrough of the commits. Mechanism belongs in the
diff.

**Evidence.** Required for verify, optional otherwise. The ladder and the
honesty rules are below. Name it whatever the template names it (`Test`,
`Testing`, `Verification`), and `### Evidence` when the template has no slot.
One heading, never two. It opens with one sentence of tests from `Tests` below,
when the PR adds or changes any.

**Options.** Required for discuss. A table of what was considered, the cost of
each, and which one this PR takes. Include the option of doing nothing. The
table is also the question: the reviewer answers by picking a row. Do not add a
separate paragraph asking for feedback.

**Open questions.** Rare, and never about whether this PR should merge. Work
lands in a PR, design discussion lives in the issue: when the answer decides
whether this diff belongs, settle it there first. What belongs here is a
decision the reviewer can answer after reading the diff, where either answer
leaves the PR mergeable. A narrower follow-up, a different default, a name. Two
at most, one line each, phrased as the choice, with what follows from each answer.

**Still open.** Only when the diff answers part of what the issue asks for.
Name the part that stays open, in the issue's own words, and the reason it
stays open. Everything named here is already in the reader's hands: an item in
the issue, a step the maintainer described. Never introduce a defect, a gap, or
an idea the reader has no context for. Two entries at most.

**Boundaries and risks.** Add for accept when there are real failure modes, a
migration, or an external effect. One line per row, not an essay.

## Claim block

The block sits at the very top of the body, above `Fixes #N`, in a blockquote.

Two independent statements, because the code and the writing are separate work.
Each is its own decision.

**Description.** On by default. This skill exists to draft the description, so
the sentence is true whenever it is used.

```text
> This description was drafted by an agent from the diff.
```

When the body carries command output or measurements, name the source as well:

```text
> This description was drafted by an agent from the diff and the commands it ran.
```

If froQ edits the draft before sending it, say so instead of leaving the line
wrong:

```text
> This description was drafted by an agent from the diff. froQ has modified it.
```

If the edits are substantial enough that the agent's text is only a starting
point, drop the line. Saying an agent drafted text froQ rewrote is not honesty,
it is noise.

**Implementation.** Off by default. Added only when froQ says so. The review
sentence is mandatory, because a claim about agent code without it reads as
unreviewed output.

```text
> Most of this implementation was written by an agent. froQ has reviewed the code.
```

Add the decisions clause only when it is true. If the agent picked the
architecture, do not claim the decisions were human. Ask when unsure.

```text
> Most of this implementation was written by an agent. froQ has reviewed the code, and the decisions in it are his.
```

```text
> Most of this implementation was written by an agent. froQ has reviewed the code. The approach was proposed by the agent and approved by froQ.
```

When both apply, one block, implementation first:

```text
> Most of this implementation was written by an agent. froQ has reviewed the code. This description was drafted by an agent from the diff and the commands it ran.
```

Only two combinations reach this skill: human implementation with an agent
description, and agent implementation with an agent description. A description
froQ wrote himself means the skill was not used, and neither sentence applies.

## Evidence

A body that describes a change is a claim. Reviewers of agent-written code have
mostly the body to judge by, so show the change instead of asserting it. The bar
is what CI cannot tell them.

Use the strongest form available:

1. The same real end-to-end command, prompt, or interaction, before and after.
2. The same direct API, MCP, or protocol call, before and after.
3. The same discovery command, showing the changed capability.
4. One focused test with meaningful runtime output.
5. A minimal paste of real saved output.
6. Text only, with a concrete reason nothing could be run.

What keeps it honest:

- **A source diff is not evidence.** The reviewer can read the diff. `git show`,
  an allowlist, or a config object proves nothing about behavior.
- **One proof, one causal variable.** Never use a different failure as proof of
  this fix. When an unrelated base failure hides the behavior, isolate it first.
- **Two unrelated fixes get two proofs.** One capture cannot cover both.
- **"Before" is live.** Production, the base branch, or the last deploy. Never
  a reverted or stashed copy dressed up as before.
- **A check that already runs everywhere is not evidence.** Lint, typecheck,
  the build, the unit and integration suites, `vp check` and friends: the repo
  runs them on every PR and CI reports the result. "These pass on the branch"
  reports the baseline, which nobody doubted. Report what CI cannot: the before
  and after, the manual path, the one new test.
- **No test counts.** "240 tests pass, 5 added" is a self-assigned grade, and
  CI already shows it. The count is not the summary either: describe what the
  new cases cover in `Tests` above, and the one that fails before and passes
  after. Coverage percentages and file counts are the same trap.
- **Say what did not happen.** A check that failed, a number that got worse, a
  part nobody ran yet.
- **Never commit captures.** Screenshots and recordings go to froQ to attach, or
  into the PR body by hand. They do not belong in the branch.
- **Security fixes are the exception.** No working exploit in a public PR. Keep
  the reproduction private until the fix ships.

### Tests

One sentence. What the added cases cover, grouped, plus the regression case by
name when this is a fix. That name is the argument that the bug stays fixed, so
it earns its place; an inventory of test names does not.

A behaviour in the diff with no test gets one before the PR, or one line saying
why it cannot have one. froQ works test first, so a fix without a regression
test reads as unfinished rather than as a careful small change.

## Browser captures

Which tool depends on the job.

- **Needs froQ's logged-in state** to reach the page at all: `ego-browser`. It
  reuses his sessions, and nothing else can get in without credentials.
- **Needs comparable before and after**: a scripted browser (Playwright) run
  from a temporary directory. Same viewport, same crop, same starting state,
  twice.
- **The repo already has browser tests**: use those.

Never add Playwright or any browser tool to the upstream repo's dependencies
just to capture evidence. Either way, look at every capture before using it.

## Title

The title ships with every PR. A body with no title leaves froQ writing the
one line he cannot reconstruct from the diff, in a form the repo has to accept.

- **Match the repo's history.** `git log --oneline -20 upstream/main`. If the
  repo prefixes (`fix:`, `[bug]`), prefix. If it does not, introduce nothing.
- **Name what the change does**, in the repo's own vocabulary. `Fix relative
  source paths in the types build`, not `Fix build bug`.
- **Imperative, sentence case, no trailing period**, one line, roughly under 70
  characters.
- **The issue title is a starting point, not the answer.** A title that
  reports the symptom gets rewritten to name the change. When the issue title
  already names the change, reuse it.
- **Nothing else in it.** No `Fixes #N`, no template scaffolding, no agent
  mention.

## Body rules

- **No declared non-actions.** The body reports what the PR does. A line about
  something the reviewer cannot see and never asked about answers a question
  nobody raised, and it makes the author look unsure about their own work. When
  a related problem turns up while fixing, there are three moves: fix it and
  say so in the same clause, ask froQ about it in the conversation, or leave it
  and say nothing. It never becomes a sentence in the body.
- **Stay inside the budget above.** A body that runs long reads as generated,
  and it buries the two things the reviewer needs.
- `Fixes #N` / `Closes #N` goes only in the PR body, short `#N` form. One per
  line for several issues, so GitHub renders each as an issue card. Use
  `Related to #N` / `Refs #N` for issues the PR should not close.
- English, concise. Do not restate symptoms the issue already covers.
- No filler openers such as "This PR aims to". Start with the fact.
- Polish through `external-copy-polish` before handoff.
- Deliver the title on its own line, then the body in a fenced code block, then
  a compare link, with the PR or issue Markdown link at the top of the message.
  The body lives in the message, not in a file on disk: froQ copies it straight
  from the chat, and a path in `/tmp` adds a step nobody asked for. The link
  form lives in `froq-os-contrib`, under "Compare link".
- Author stays `0froq <sayhola@froq.me>`. No agent attribution beyond the opt-in
  claim above.

## Boundaries

- Never `gh pr create` upstream. froQ opens by hand.
- Never open a PR whose diff froQ has not read. Say so in the conversation
  instead of shipping an unread diff.
- Never delete a heading the template requires, and never check a box that was
  not verified.
- No unrequested prefix in the title. The repo's own shape decides.
- No line reporting that the repo's own checks pass. The green check marks
  belong to CI.
- No PR whose merge hinges on an open question. Settle it first, in the issue.
- No PR description pasted into URL params.
- No test counts, coverage percentages, or file counts presented as evidence.
- No upstream issue mentions in commits.
- **No reading-guide block.** A "where to look" section is easy to write as
  reassurance and hard to keep honest, and it can steer a reviewer away from the
  weakest part. Risk and decision points go in the sections above, in the place
  they belong.
- No attribution beyond the claim block. The description sentence is on by
  default. The implementation sentence is not.
- Workflow layer (pick work, self-review, claim, permission edges) is
  `froq-os-contrib`, not here.

## Hand-offs

- Contribution workflow: `froq-os-contrib`
- Issue this PR closes: drafted via `froq-create-issue`
- Explaining the change to froQ first: `froq-explain`
- External polish: `external-copy-polish`

## References

- [fallback-skeleton](references/fallback-skeleton.md): default PR body
  structure when no upstream template or repo skeleton exists.
