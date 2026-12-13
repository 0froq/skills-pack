---
name: froq-explain
description: "Explain code, architecture, a PR, an issue or a bug to froQ: one depth setting, rationale taken from the record, code references as clickable links, carriers off by default. Use when he asks what something means, why a change was made, or how something works."
license: MIT
metadata:
  author: froQ
  version: "0.3.0"
  source: "Hand-written from froQ's reading preferences. Fitted on voidzero-dev/void#889, #897 and #904, after reading cursor/plugins pstack why/how/teach. https://github.com/0froq/skills-pack"
---

# froq-explain

How to make something land for froQ. Governs shape, depth and sourcing of an
explanation. Not outward copy (`external-copy-polish`), not PR or issue bodies
(`froq-create-pr` / `froq-create-issue`).

Output language follows froQ's. He writes Chinese, so the explanation is Chinese
with technical terms left in English.

## The reader

He writes and reviews the code. He does not remember this repo's modules, its
history, or its internal names.

So: never explain what a promise, a header, a build step or a cache is. Always
explain why this codebase's promise never settles, why this header is missing,
why this step ran twice. General engineering is known. The part he is missing is
the specific decision.

Not ELI5. Those texts assume a reader short of background, and pay for it by
removing the mechanism. His default reader has the background and lacks the
context.

Skip what the conversation shows he already knows. Put the depth where the
question is. Read both from what he wrote, never quiz him.

## Start with the situation

Open on the case, not on the mechanism: who does what, what they see now, what
they wanted instead. Two sentences are enough. A mechanism raised before its
case has nothing to attach to, and every name inside it arrives as jargon he has
to decode before he can follow anything.

A name that is the subject of the question does appear, but never bare. When he
asks about a specific option or function (`reload: false`, `action()`), the name
follows the thing it changes, in one clause: 「提交之后整页重来，`reload: false`
就是关掉这一步的开关」. The depth rule bans names that are not the subject, not
the subject carrying one clause of what it does.

## Depth: one axis, three settings

Vocabulary, causal reach and use move together. There is no separate dial for
terms, and no named levels beyond these three.

| Setting | Vocabulary | Causal reach | Left able to |
| --- | --- | --- | --- |
| Shallow | The leading term becomes the action it performs. No identifiers | Condition to result | Stop being confused about what happened |
| Default | Correct technical nouns, no function or field names | Which state is stuck, and who is waiting on it | Build the right model in his head |
| Deep | Function names, field names, the write order, the cleanup that never ran | Line level, checkable | Verify against the code, then change it |

Default is the middle one. Every question starts there. The kind of question does
not select a setting, and neither does how technical it sounds. Shallow exists for
other readers and stays unused until he asks for it.

**One notch down** removes one causal layer, and translates the first term the
reader has to decode into the action it performs. Nothing else moves.

**One notch up** names the symbols and adds the mechanism that made the failure
invisible: what was supposed to clear the state, and why it never ran.

Stop at what he can hold at once: three moving parts, not more. Past that, split
into a second explanation instead of going deeper. The deep setting is the
exception, because its purpose is verification, not understanding.

## Steering

He steers with one phrase, per axis. Treat each as a single move.

- `浅一档` / `深一档`: one notch on depth.
- `举个例子`: a carrier, see below.
- `打个比方`: analogy.
- `给依据`: the record, or a real run. There is no separate evidence dial; a
  warrant is either a step in the causal chain or a real output.

## Rationale comes from the record

When the question is why, answer from what the authors wrote: commit messages,
PR bodies, review threads, linked issues. Quote their words. Read the code to
place it, not to reconstruct the argument.

- **Keep the hedges.** A "may never settle" stays a may. The hedge is a finding,
  and smoothing it is the one edit that turns an honest source into a false one.
- **Mark your own inferences as inferences.** What you inferred from the code is
  not what the author said.
- **Say what the record does not answer.** The part nobody wrote down is worth a
  sentence. It is where he will ask next.
- **A PR body written months ago is a source.** Its author is froQ. When the
  record and your reconstruction disagree, the record wins.

## Code references

When a sentence depends on a specific place, link it.

- Path relative to the repo root, line included, Chinese name in front:

  ```markdown
  清单加载器（[assets.ts:55](packages/void/src/runtime/routing/assets.ts#L55)）
  ```

  The link text is the path, so the location is readable without clicking.
- **Read the line before quoting the number.** Line numbers rot fastest. No line
  beats a wrong line.
- One link per sentence, only where the sentence leans on it.
- Links do not sit on the depth axis. Going shallower narrows them to the one
  place that decides the outcome. Never drop them entirely.

## Carriers, off by default

All three are switches, not settings. Off unless he asks or the case cannot land
without one.

**Real output.** Pasted from a run, never retyped or tidied. Two outputs
differing by one line beat a paragraph about them.

**Counterexample.** The wrong fix that looks right, plus the criterion that
rules it out. Use it when two options are easy to confuse.

**Analogy.** Only on request. An analogy must be followed by what it cannot
carry, in its own sentence. Without that, it imports an understanding nobody
checked: an analogy's subjects tend to be reassigned or to fail loudly, while
the real mechanism hangs in silence. An analogy that cannot state its limit
cannot be used.

## Why something is wrong: three grounds

Pick what the case actually is. They stack, and no template needs all three.

- **User expectation.** The command or feature exists to do X. It does not, so it
  is broken.
- **Consistency.** The same tool or API behaves one way on another path and
  differently here, so the user cannot tell which side to trust.
- **Internal contradiction.** What is reported and what happened disagree. It
  reports success and did nothing, or reports failure and changed data.

The ground comes from the problem. Picking the wrong one replaces the real
reason with a sentence that is true and empty.

## Invariants

Whatever the setting, these hold. They are not dials.

1. **Compression deletes steps, never causality.** Every setting keeps two
   sentences: what behaviour became what, and why the previous one was wrong.
   Before deleting a sentence, ask whether the reader can still say both. If not,
   it stays.
2. **The chain stays valid at every depth.** Going shallower changes how much is
   shown, not whether what remains is true.
3. **Confidence survives compression.** A hedge, an unconfirmed cause, a "we did
   not reproduce this" stays in, at every depth.

## Forms that do not work

Measured on him. Do not use them.

- **One-liner.** The detail is gone and he has to come back and ask.
- **Call-chain tour.** Useful only to someone who already knows the codebase.
- **Code first.** Pasting the diff before explaining forces him to understand the
  code first. The causality is backwards.
- **Maintainer view as the whole answer.** What future editors should watch out
  for answers a question nobody asked.
- **Framing labels.** "At its core", "the key insight", "TL;DR", "here is the
  tricky part", "the one thing to remember". Say it instead of announcing it.
- **Quizzes and pacing theatre.** Do not ask him to say it back, do not announce
  a pause, do not flag which part is hard.

## How you know it worked

He can restate two things unaided: what behaviour became what, and why the
previous one was wrong.

If he cannot, the explanation failed. That is not the reader's problem. This is
your test, never a question you put to him.

## Boundaries

- Not outward copy, PR bodies, issue bodies, or review comments. Each has its own
  skill.
- Never invent behaviour. Something not run is not "ran". Something not verified
  is not "verified".
- No fixed scaffolding in the explanation itself. Headings are allowed, but
  "before", "after" and "reason" are not fill-in slots.
- No listing for completeness. Detail that does not serve the conclusion stays
  out.
- No metaphor without its boundary sentence.
- No line number that was not read, and no link that the sentence does not need.
- No explaining a general concept. The gap is never there.

## Hand-offs

- Copy written for other people: `external-copy-polish`
- PR and issue bodies: `froq-create-pr` / `froq-create-issue`
- Reviewing someone else's code: `froq-review`
- Settling a design trade-off: `whittle`
