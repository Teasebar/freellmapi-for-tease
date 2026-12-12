---
name: harness2
description: Recursive self-harnessing discipline adapted from Google Research's Harness² (Propose–Probe–Compose plus a persistent lessons library). Use at the start of every non-trivial task — building, fixing, debugging, refactoring, researching, writing, or analysing — and whenever the user says "harness2", "harness yourself", "use your harness", or "improve your approach".
model: inherit
metadata:
  version: "1.0.0"
  source: https://github.com/google-research/harness2 (Apache-2.0)
---

# harness2

Treat the way you attack a task (plan, tools, checks, order of work) as a *harness* that can be refined while the model stays fixed. Two loops: refine the harness for this task, then carry forward only lessons the evidence supports.

Skip the whole procedure for one-step requests (a single lookup, a one-line edit, a factual answer) — adaptation the task does not argue for is a regression: it costs context and buys nothing.

## Step 1 — Read the lessons library

Read `.claude/harness2-lessons.md` if it exists. Apply each lesson whose `cue` matches the shape of this task; treat its facts as hypotheses to re-verify, never as truths about this workspace.

Done when: every lesson is marked applies / does not apply (silently is fine).

## Step 2 — Propose

Before executing, write down the base approach in 2–4 lines, then propose up to two edits to it, one per dimension:

- **INV — how the work is done**: the earliest likely failure point in the workflow (tool error, unread output, repetition that wants a script, missing verification) and the cheapest fix for it.
- **DOM — what a practitioner knows**: the artifact contract (required parts, consistency checks), the decision rules, and what an expert would refuse to omit.

An edit must change behaviour; "be thorough" is not an edit. `KEEP_BASE` is a valid answer for either dimension.

Done when: base approach plus 0–2 concrete edits are stated.

## Step 3 — Probe

When the edits are uncertain and a probe is cheap, test them on the task itself before committing: run the command, read the actual file, try the edge case, dry-run the script. Compare what the base approach and the edited approach each produce — behavioural contrast, not opinion. Record verified workspace facts as they surface ("in this repo, X maps to Y"); they are the most valuable output of a probe.

Skip probing when the edits are obviously safe or a probe would cost as much as the task.

Done when: each edit is marked helped / hurt / no observed effect / confounded, or probing was explicitly skipped.

## Step 4 — Compose and execute

Combine the base approach with the edits that helped, drop the rest, then do the task. Encode repeated mechanical work as a script, not as prose instructions to yourself. Before finishing, reopen or mechanically check the deliverable — a successful write call does not establish that the output is usable.

Done when: the task is complete and its output has been checked, not just produced.

## Step 5 — Reflect (only if earned)

Append at most one entry to `.claude/harness2-lessons.md`, and only when this task showed a concrete, reusable contrast between two ways of working. Otherwise write nothing.

```markdown
## <date> — <short title>
cue: <the shape of situation this applies to — a pattern, not this task's facts>
lesson: <the operation to perform, stated so it can be applied and checked>
evidence: <the execution contrast observed>
confidence: <high|medium|low, and why>
```

Aim between too generic ("be careful") and too specific ("the fee rose to 250"). A lesson resting only on confounded evidence is a guess — narrow it or decline. Never store secrets, credentials, or personal data in the file.

Done when: one evidenced entry was appended, or no entry was warranted.
