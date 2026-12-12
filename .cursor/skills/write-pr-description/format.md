# PR body format (read this and know the PR)

The description is the story of what happened. A person who never opens the
diff should still leave knowing what changed, why it mattered, what it feels
like now, and what was checked. Code review is optional after that, not the
default path.

Write for a sharp non-specialist: someone who knows the product and the team,
not the file tree. Prefer everyday words. When a technical name is unavoidable,
say what it does in plain language next to it.

## What the reader should walk away with

In this order:

1. **What landed, in one breath.** The outcome, not the file list.
2. **Why this existed.** What was wrong, awkward, or missing before, in human
   terms.
3. **What actually went down.** The story of each move: before → what we did →
   after, including catches and side effects.
4. **What you would notice.** Behaviour a user, operator, or teammate would see.
5. **How we know.** What was run and what it showed, or what did not run.
6. **What this PR is not.** Boundaries, so nobody chases ghosts.
7. **Only if needed: where to look in the code.** Optional. Always last.

If a layer has nothing true to say, skip it. Do not invent filler.

## Default shape (no repo template)

```markdown
<opening: 1–3 sentences, no heading>

## What was going on

## What we changed
### … one human heading per distinct move …

## What you would notice

## How we checked

## What this is not

## If you need the code          ← optional, always last
```

Rename headings if the repo template requires different words. Keep this
**information order**. Never put a review guide above the story.

### Opening (required)

No heading. One to three sentences: what this PR does, and why that was worth
doing. Answer first. After this alone, the reader should know what landed.

Bad: "Improve UX and refactor components."
Good: "The ask box was a single line with a separate button. This PR turns it
into one composer you type in, and fixes the mascot that looked dead on machines
with animations switched off."

### What was going on (optional)

Use when the opening cannot carry the before-picture. Describe the situation in
the reader's world: what broke, what felt wrong, what you could not do. Not a
tour of old modules.

### What we changed (required for anything non-trivial)

This is the heart. Tell what went down in human words.

For each distinct move (use a short heading or a numbered block):

1. What it was like before
2. What we did about it
3. What it is like now
4. Any catch worth knowing (side effect, safety change, surprising cause)

Several independent moves → several blocks. Do not number mechanical churn.
Do not narrate every function. Do narrate the cause when it is the interesting
part ("it was not deleted; Windows had animations off, so the character froze").

Prefer scenes over jargon:

- Before: "Refactored the reduced-motion codepath in MascotCanvas."
- After: "On a PC with Windows animations turned off, the mascot froze on one
  pose and looked deleted. It still blinks and follows the pointer; it just
  drops the flashy spins."

### What you would notice (optional)

Observable behaviour for a user or teammate, including side effects. Permissions:
say what is now allowed or refused. Removals of controls or copy: say what is
gone and what still covers the job.

Skip when the "What we changed" blocks already make this obvious.

### How we checked (usually required when something non-trivial ran or failed to)

Observation, not intent. Command or job, and what it showed. Gaps stated
plainly: nothing ran, CI-only expectation, tests added but unrun, blocked on
device or credentials. Prefer one measured check on the riskiest claim over a
list of test names. Never write "tested locally" as if it were a result.

### What this is not (optional)

Pre-existing issues, deliberate follow-ups, related traps that are out of this
diff. Only when a reader would otherwise waste time. Confirm "already on main"
against the base.

### If you need the code (optional, always last)

Only when reading order is non-obvious, you have a real doubt, or the blast
radius is wide (auth, schema, shared contracts, kill switches, data disclosure,
flag defaults). Short: where to look, what you are unsure of. Never lecture on
how to review. On a small PR, skip this section entirely.

Details for when this section is warranted:
[references/review-guide.md](references/review-guide.md). Put that content here
at the bottom, never above the story.

## Size → shape

| Kind of change | Use |
| --- | --- |
| One-line / mechanical | Opening only (maybe one How we checked line) |
| Bug fix | Opening with the symptom; one "What we changed" block; How we checked |
| Focused feature | Opening + What was going on if needed + What we changed + How we checked |
| Several independent moves | Opening that counts them; one block per move; How we checked; What this is not if needed |
| Foundational / wide blast radius | Full story first; "If you need the code" last |

Err on the side of a fuller human story. Short is fine for tiny diffs. For real
product work, detail that helps a non-specialist understand beats a thin
technical summary.

## Title

Outcome in everyday words, sentence case. Specific enough that two PRs in the
same area would not share it. Avoid "Update files", "UI improvements", "Fix stuff".

## Voice

Treat this as an **internal note** in the write-like-vinayak sense: conclusion
first, concrete mechanism, ordinary words, no brochure rhythm. Full guidance:
load the `write-like-vinayak` skill before drafting. British/Indian spelling for
Vinayak / Stamped work. No em dashes. No bold sprayed through paragraphs.

Simplify means everyday words:

- Before: "Extracted the audio track, ran a spectral noise filter, normalised
  loudness and verified A/V sync."
- After: "Cleaned up the background noise, made the voice clearer, evened out
  the volume, and fixed a small lip-sync drift."

## Anti-formats

- `## Summary` + vague bullets, then `## Test plan` + "run the tests"
- File-by-file walkthrough as the main body
- Review guide or reading order near the top
- Jargon-first prose a non-specialist cannot retell
- Checklist theatre with every box ticked by default
- Revision diary of how the branch evolved
