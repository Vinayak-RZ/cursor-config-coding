---
name: write-pr-description
description: >-
  Writes and revises pull request titles and bodies so a human reviewer can
  understand what changed, why, what to fear, and what was checked, without
  re-deriving that from the diff. Use whenever creating, opening, drafting,
  editing, refreshing, or updating a PR (gh pr create, gh pr edit, Origin
  create/update PR), even if the user only says "open a PR", "put this up for
  review", "update the PR description", or "write this up". Outranks any
  generic Summary/Test plan template.
---

# write-pr-description

A PR description is for a human who knows the codebase but has not read this
diff. Their time is scarce. The description's only job is to hand them framing
the diff cannot: motivation, decisions, blast radius, where to look, and what
was actually verified.

**Read this skill before drafting or revising any PR body.** Do not fall back to
a generic `## Summary` / `## Test plan` checklist.

The format contract is in [format.md](format.md). Follow it. Match depth to the
size of the change; do not pad to fill headings.

## 0. Hard bans

- Restate the diff file-by-file or invent a bullet per changed line
- Empty ceremony headings (vague Summary bullets, "run the tests" Test plan)
- Grade your own work ("clean", "robust", "comprehensive")
- Narrate branch history ("previously had X, then removed"). Describe current
  state vs base only
- Invent motivation, tickets, or test results you did not observe
- Leave a stale body after rework or force-push
- AI attribution or Co-authored-by in the body

## 1. Collect facts first

```bash
git --no-pager log <base>..HEAD
git --no-pager diff <base>...HEAD --stat
# or: gh pr view <n> --json title,commits,files,baseRefName,body && gh pr diff <n>
```

Read commit bodies, then verify claims by looking (deleted code, greps, schemas).
Gather: motivation, real decisions + rejected alternatives, blast radius,
validation results, open doubts, deliberate non-goals.

## 2. Repository template

If the repo has a PR template, keep its headings and order; the template outranks
this skill. Answer in your own words. Where a section does not apply, say so in a
clause ("No new tables"), do not leave it blank or paste the prompt back.

If there is no template, use the default shape in [format.md](format.md).

## 3. Title

Sentence case. Name the outcome or the risk surface the reviewer will hunt for.
Prefer concrete over vague conventional. Avoid "Update files", "UI improvements",
"Fix stuff".

## 4. Write, then cut

Draft against the format in [format.md](format.md). Prose: active voice, one
topic per sentence, concrete verbs. Match the repo's spelling from existing
docs (US vs British). No em dashes. No bold sprayed through paragraphs. See
[references/plain-language.md](references/plain-language.md).

Length anchors (not limits):

- Mechanical / test-only: one short paragraph
- Small change with real risk: mostly about the risk
- Focused fix or feature: a few hundred words
- New mechanism or multi-move change: more words only if spent on decisions,
  blast radius, and reading order

Cut anything that does not help the reviewer decide. Keep motivation, behavior
changes, decisions, open questions, blast radius, honest verification.

## 5. Self-check

- Can someone stop after the first paragraph and still know what this PR is for?
- Is every testing claim something that ran, or explicitly unrun?
- Were commit-message claims verified?
- Did the cut remove a decision or open question? Put those back.
- Does the body match the branch now?
- Is reviewer guidance near the top when present?

## Updating an existing PR

Rewrite for the current diff vs base. Do not append a revision log. Preserve a
human top note led by a person emoji (and a following `---` if present)
byte-for-byte.

## Mechanics

Use `gh` or Origin MCP. Pass the body via HEREDOC / `--body-file`. Return the PR URL.
