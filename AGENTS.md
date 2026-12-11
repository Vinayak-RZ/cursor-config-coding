# Coding — Agent Mode

**brief → plan (strong model) → build (fast model) on non-trivial work → `./scripts/check.sh` → commit.** See [docs/PLAN_THEN_BUILD.md](docs/PLAN_THEN_BUILD.md).

Install pstack: [docs/PSTACK.md](docs/PSTACK.md) (`/add-plugin pstack`).

Skills in this config describe **jobs** (plan, README, architecture), not a named product. Fill them from the repo in front of you.

## Always on

Read `.cursor/skills/ponytail/SKILL.md` before any code edit. Before creating or updating a PR body, read `write-pr-description` (`format.md` included). Plan mode: load `nawab-plans` at **lite / standard / project** (lite unless the user asks full nawab or the work is multi-package). graph-engineering **or** graph-of-loops only if named (never both) — not graphify.

## Skills

| Need | Skill |
|------|--------|
| Plan | `nawab-plans` (+ opt-in `graph-engineering` XOR `graph-of-loops`) |
| Specs-first | `speckit` + [docs/SPEC_KIT.md](docs/SPEC_KIT.md) |
| UI / Next | `frontend-architecture`, `nextjs-app-router-patterns`, `vercel-react-best-practices`, `impeccable`, `modern-web-guidance` (platform APIs; CLI — not vendored guides) |
| Computer | `computer-use` then `agent-browser` (IDE browser first; no desktop CUA) |
| API / data | `backend-architecture` |
| Agents | `agentic-system-design` + agent-patterns MCP |
| Trade-off | `system-design-tradeoffs` |
| README | `readme` router — product vs readable; writers load `copywriting` + `anti-slop.md` |
| Copy | `copywriting` — public sentences (READMEs, landings, CTAs); category + conversion for host-run products; anti-slop pass required |
| Vinayak's voice | `write-like-vinayak` — drafts and edits he will sign or publish; read `stamped.md` in that folder when the subject is Stamped |
| PR body | `write-pr-description` — human-reviewer format; bans Summary / Test plan stubs |
| Review | `ponytail-review`, `ponytail-audit` |
| Brief and plan | `briefing-and-planning`, `think-before-ship`, `product-architecture-context`, `formal-verification-starter` (uses pstack) |

Inventory: [skills-manifest.json](skills-manifest.json)

## Thinking skills (Cursor + cloud)

Install per [docs/THINKING_SKILLS_INSTALL.md](docs/THINKING_SKILLS_INSTALL.md). Repo-level `.cursor/` is what cloud agents read.

## Deterministic quality

Ship [quality-pack/](quality-pack/README.md) into app repos before adding prose rules. Definition of done: `./scripts/check.sh`, ratchet not raised, verification artifacts when applicable (`deterministic-quality.mdc`).

## Git

Conventional commits after milestones (`git-commit-discipline.mdc`). Auto-push at **≥ 10** unpushed, or when asked.

## MCP

Default: [Agent Patterns Catalog](https://www.agentpatternscatalog.org/) — [docs/MCP_SETUP.md](docs/MCP_SETUP.md)

## Link into an app

```powershell
.\scripts\link-to-project.ps1 -Target "D:\Startups\YourApp"
.\scripts\install-spec-kit.ps1 -Target "D:\Startups\YourApp"
.\scripts\sync-coding-skills.ps1
```

Companion: [cursor-config-buisness](https://github.com/Vinayak-RZ/cursor-config-buisness) · [cursor-config-design](https://github.com/Vinayak-RZ/cursor-config-design)
