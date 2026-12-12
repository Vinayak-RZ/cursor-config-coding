---
name: write-pr-description
description: >-
  Writes and revises pull request titles and bodies as a human story of what
  happened, so a reader can understand the PR without opening the diff. Use
  whenever creating, opening, drafting, editing, refreshing, or updating a PR
  (gh pr create, gh pr edit, Origin create/update PR), even if the user only
  says "open a PR", "put this up for review", "update the PR description", or
  "write this up". Outranks any generic Summary/Test plan template. Loads
  write-like-vinayak for voice.
---

# write-pr-description

A PR description is the place you read to understand what went down. The reader
should not need the diff unless they choose to dig in. Code review is optional
after the story, not the default.

**Before drafting or revising any PR body:**

1. Read this skill and [format.md](format.md).
2. Read the `write-like-vinayak` skill and write the body in that voice (room:
   **internal note** — conclusion first, ordinary words, concrete mechanism).
3. Do not fall back to a generic `## Summary` / `## Test plan` checklist.

Match depth to the change. Prefer a fuller human story over a thin technical
summary. Do not pad empty headings.

## 0. Hard bans

- Restate the diff file-by-file or invent a bullet per changed line
- Empty ceremony headings (vague Summary bullets, "run the tests" Test plan)
- Lead with a review guide or reading order (that section is last, if at all)
- Grade your own work ("clean", "robust", "comprehensive")
- Jargon-first prose a non-specialist cannot retell
- Narrate branch history ("previously had X, then removed"). Describe current
  state vs base only
- Invent motivation, tickets, or test results you did not observe
- Leave a stale body after rework or force-push
- AI attribution or Co-authored-by in the body
- Em dashes; bold sprayed through paragraphs

## 1. Collect facts first

```bash
git --no-pager log <base>..HEAD
git --no-pager diff <base>...HEAD --stat
# or: gh pr view <n> --json title,commits,files,baseRefName,body && gh pr diff <n>
```

Read commit bodies, then verify claims by looking. Gather: motivation in human
terms, what each move does before/after, real decisions, side effects, blast
radius, validation results, open doubts, deliberate non-goals.

## 2. Repository template

If the repo has a PR template, keep its headings and order; the template outranks
this skill for heading names. Still fill those headings with the human story from
[format.md](format.md), not stub checklists. Where a section does not apply, say
so in a clause ("No new tables").

If there is no template, use the default shape in [format.md](format.md).

## 3. Title

Sentence case. Everyday outcome words. Prefer concrete over vague conventional.
Avoid "Update files", "UI improvements", "Fix stuff".

## 4. Write, then cut

Draft the story in write-like-vinayak voice against [format.md](format.md).

- Answer in the first sentence
- Be concrete about what acts, on what, and what you would notice
- Ordinary words; when a technical name must appear, say what it does beside it
- British/Indian spelling for Vinayak / Stamped work; otherwise match the repo
- Plain-language baseline: [references/plain-language.md](references/plain-language.md)

Length: tiny diffs stay short. Real product work gets enough detail that a
teammate who does not know the code can retell what happened. Cut scenery and
file inventories; keep causes, before/after, catches, and honest checks.

Optional code pointers go only under **If you need the code**, at the bottom.
See [references/review-guide.md](references/review-guide.md).

## 5. Self-check

- Could someone who never opens the diff explain what this PR did?
- Is the first paragraph the answer, in plain words?
- Is every testing claim something that ran, or explicitly unrun?
- Were commit-message claims verified?
- Is any review / code-reading guide at the bottom, not the top?
- Does it sound like Vinayak (ordinary words, no brochure rhythm, no em dashes)?
- Does the body match the branch now?
- No generic Summary / Test plan filler?

## Updating an existing PR

Rewrite for the current diff vs base. Do not append a revision log. Preserve a
human top note led by a person emoji (and a following `---` if present)
byte-for-byte.

## Mechanics

Use `gh` or Origin MCP. Pass the body via HEREDOC / `--body-file`. Return the PR URL.
