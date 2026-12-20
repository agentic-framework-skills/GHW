# GHW

**Git Workflow** — an agent-agnostic, `alwaysApply` skill that governs this repository's Git
flow: topic branches, pull requests, no rebase, and SemVer tagging.

The skill is a self-contained instruction set in [`GHW/SKILL.md`](GHW/SKILL.md). It can be loaded
by any agent via the [`skills`](https://github.com/vercel-labs/skills) CLI (`npx skills`) — or
applied directly as agent instructions.

---

## What it does

`GHW` is an `alwaysApply` rule set with **no trigger command**. It enforces the repository's Git
workflow so agents never commit directly to `main`/`development`, never rebase, and always tag
releases with annotated SemVer tags.

Key rules:

- **Topic branches**: branch from `development` (`feature/<topic>`, `fix/<topic>`, `bugfix/<topic>`);
  open a PR into `development`; merge after review.
- **Promotion to `main`** is via a release PR.
- **Never rebase**: prefer plain `git pull` (no `git pull --rebase`, no `git rebase`).
- **"Sync git"** = *save local work and push the current branch* — **not** "skip branching".
- **Releases**: tag `vMAJOR.MINOR.PATCH` (annotated) on `main` after the release PR merges;
  optionally tag `vMAJOR.MINOR.PATCH-dev.N` on `development`.

**Exception:** a user may explicitly ask to commit/push directly to `development` or `main`
(maintainer emergency); confirm and remind them it bypasses the topic-branch flow.

---

## Architecture diagram

```text
 development (trunk)
      ▲   │
      │   └── topic branch: feature/<topic> | fix/<topic> | bugfix/<topic>
      │         └─ PR into development ─▶ review ─▶ merge
      │
      └── release PR ─▶ main ─▶ annotated tag vMAJOR.MINOR.PATCH

 Rules: never commit directly to main/development · never rebase
        "sync git" = save + push current branch (not a bypass)
```

---

## Requirements

- Git + [`gh`](https://cli.github.com/) authenticated to GitHub over SSH.
- A `development` branch serving as the trunk for topic PRs.

---

## Installation / Usage

### One-shot (no install)

```bash
npx skills use agentic-framework-skills/GHW
```

### Add to a project or agent

```bash
npx skills add agentic-framework-skills/GHW
npx skills add agentic-framework-skills/GHW -g --all
```

### Or load directly

Apply [`GHW/SKILL.md`](GHW/SKILL.md) as agent instructions.

---

## Repository layout

```text
GHW/        # skill folder
  SKILL.md  # the git-workflow instruction set
README.md   # this file
LICENSE     # MIT
```

---

## Author

Developed by **Jean Machuca** — [GitHub @jeanmachuca](https://github.com/jeanmachuca) ·
[Sponsor on GitHub Sponsors](https://github.com/sponsors/jeanmachuca).

---

## License

Distributed under the **MIT License**.
