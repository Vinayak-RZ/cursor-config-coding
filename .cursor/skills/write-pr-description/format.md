# PR body format (for a human reviewer)

Write so a competent reviewer can stop at any point and still leave with a
correct picture. Coarse first, detail later. Every section exists only if it
earns its place; drop empty headings.

## What the reader is trying to learn

In this order:

1. **What is this, and is it mine?** Claim of the PR in one breath.
2. **Why now?** What was broken, costly, or impossible before.
3. **What is the shape of the fix?** Behavior and structure, not a file list.
4. **Where should I look, and what might bite?** Reading order, risks, doubts.
5. **What am I being asked to ratify?** Decisions and rejected alternatives.
6. **What changes for users or other systems?** Observable behavior, including
   side effects.
7. **How do we know?** What ran and what it showed; what did not run.
8. **What is out of bounds?** So they do not chase ghosts in this diff.

If a layer has nothing true to say, skip it. Do not invent filler to keep the
outline.

## Default shape (no repo template)

```markdown
<opening: 1–3 sentences, no heading>

## Review guide          ← only when needed (see below)

## Context               ← only if why/before is not already clear in the opening

## Approach              ← shape of the solution; decisions; rejected alternatives

## Behaviour             ← observable changes and side effects worth naming

## Verification          ← commands + results, or honest gaps

## Out of scope          ← only when the boundary is easy to misunderstand
```

Rename headings if the repo template requires different words. Keep this
**information order** even under other names.

### Opening (required)

No heading above it. One to three sentences that answer: what this PR does, and
why that was worth doing. After this paragraph alone, the reader should know
whether to review it and what success looks like.

Bad opening: restates the file list, or says "improve UX" with no mechanism.
Good opening: names the situation that forced the work, then the move.

### Review guide (optional, place high)

Include when any of these is true:

- Reading order is non-obvious (B only makes sense after A)
- You want attention on a specific doubt, decision, or one-way door
- Blast radius reaches beyond the touched files (auth, schema, shared contracts,
  kill switches, data disclosure, flag defaults)

Contents: a short reading order and/or focus areas that name files, symbols, or
decisions. Never lecture on how to review code. On a small PR, fold this into the
opening as one sentence instead of a section.

More detail: [references/review-guide.md](references/review-guide.md).

### Context (optional)

Use when the opening cannot carry the "before" picture without getting long.
Say what was wrong or missing, in the reader's world, not a tour of old code.
Skip if the motivation is already obvious from the opening.

### Approach (optional)

The shape of the solution and the calls you made:

- How the pieces fit (one level above the diff)
- Decisions with a real alternative, and why the other lost
- What you are unsure of

Do not manufacture alternatives. Do not narrate every function. Mechanism only
where the code alone will mislead.

### Behaviour (optional)

Explicit user- or system-visible changes, including side effects of the main
move. Permissions: state the direction (now allowed / now refused). Removals of
controls, copy, or safety paths: say what is gone and what still covers the job.

For a single focused change, the opening plus Approach may be enough; then skip
this heading.

When the PR contains several independent moves, prefer short numbered blocks
under Approach or Behaviour (one move per block: what changed, why it matters,
non-obvious catch). Do not number mechanical file churn.

### Verification (usually required if anything non-trivial ran — or failed to)

Report observation, not intent:

- Command (or job) and what it showed
- Gaps: nothing ran / CI-only expectation / tests added but unrun / blocked on
  device or credentials

Prefer one measured check on the riskiest claim over a long inventory of test
names. Never write "tested locally" as if it were a result.

### Out of scope (optional)

Pre-existing issues, deliberate follow-ups, and traps that look related in the
diff but are not part of this change. Only when a reviewer would otherwise waste
time. Confirmed against the base when you claim "already on main".

## Size → shape

| Kind of change | Use |
| --- | --- |
| One-line / mechanical | Opening only (maybe one Verification line) |
| Bug fix | Opening with symptom; short Approach or Before→After in Behaviour; Verification |
| Focused feature | Opening + Approach + Verification; Review guide if risky |
| Several independent moves | Opening that counts them; numbered blocks; Review guide if order matters; Verification; Out of scope if needed |
| Foundational / wide blast radius | Full stack; Review guide near the top is mandatory |

## Title

Same inverted-pyramid rule: the title is the coarsest claim. Outcome or risk
surface, sentence case, specific enough that two PRs in the same area would not
share it.

## Anti-formats

These look thorough and usually fail the human:

- `## Summary` + three vague bullets, then `## Test plan` + "run the tests"
- File-by-file walkthrough
- Checklist theatre with every box ticked by default
- A long body whose first useful sentence is halfway down
- Revision diary of how the branch evolved
