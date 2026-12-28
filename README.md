<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/logo.svg" />
    <img src="assets/logo.svg" alt="sandpaper logo" width="96" height="96" />
  </picture>
</p>

<h1 align="center">sandpaper</h1>

<p align="center">
  <strong>Iterative Product & UX audit loop for AI coding agents.</strong><br />
  Smooth out real user friction round by round — without technical refactor noise or hallucinated product goals.
</p>

---

## What is Sandpaper?

**Sandpaper** is an operational agent skill that audits existing codebases from the end user's perspective. Instead of generating generic code-review advice or inventing what your product does from source code, it:

1. **Verifies product context first** — reads only product docs (`PRD`, `SPEC`, `README`) with verbatim citations, or stops and asks you before touching code.
2. **Measures real user friction** — maps the end-to-end Core Loop (entry point -> actions -> cycle close) counting clicks, inputs, screens, keyboard/mouse switches, touch friction, and `Empty / Loading / Error / Success` states.
3. **Prioritizes UX over refactors** — enforces UX quotas, weights UX at 55%–90% of the score, and bans internal architecture refactoring, CI/CD noise, or speculative hardening.
4. **Loops cleanly with persistent state** — tracks active findings, resolved `UX Invariants`, and `wontfix`/`backlog` decisions in `.ux-audit-state.md`, handles `git rebase`/dirty trees safely, and stops automatically once maturity or convergence is reached.

---

## Repository Structure

```text
sandpaper/
├── SKILL.md                        # Core workflow orchestrator (Phases 0–3 + stop gate)
├── references/
│   ├── ux-patterns.md              # 4 pillars, static prohibitions, absence proof & pattern catalog
│   ├── scoring-rubric.md           # Severities, unified Map formula, 1–10 rubrics & weights
│   └── templates.md                # Output template (full & compact) + .ux-audit-state.md
├── assets/
│   ├── logo.svg                    # Sanded Disc SVG mark (light background)
│   └── logo-dark.svg               # Sanded Disc SVG mark (dark background)
└── README.md
```

---

## How It Works

```text
Phase 0: Detect root, git state & mode (Static / Dynamic)
   │
   ▼
Phase 1: Validate Product, Primary User & Core Loop (Round 1 only; strict anti-hallucination firewall)
   │
   ▼
Phase 2: Audit Core Loop & Delta Review (Layer 1 -> Layer 2 -> Layer 3, Absence Proof, freeze untouched files)
   │
   ▼
Phase 3: Score with anchored 1–10 rubrics, output actionable findings & update .ux-audit-state.md
```

- **Small apps (`<= 10` UI files or `<= 3` screens):** automatically switches to compact mode — audits the full app in one round without partial-coverage overhead.
- **Rebase & read-only safe:** detects rebases via `git merge-base --is-ancestor`, excludes `.ux-audit-state.md` from git dirty checks, and falls back cleanly in read-only or `no-git` environments.
- **No endless loops:** recommends closing when either **Maturity** (`Pillar 1 >= 8`, `Global >= 8.0`, 0 Blockers/QWs in Core Loop) or **Convergence** is met.

---

## Installation

Copy the `sandpaper/` directory into your agent's skills folder (for example, `~/.claude/skills/sandpaper/`, `~/.codex/skills/sandpaper/`, or `~/.gemini/config/skills/sandpaper/`) and invoke it whenever you want to audit a codebase or run the next iteration after applying fixes.
