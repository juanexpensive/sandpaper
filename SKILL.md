---
name: sandpaper
description: Iterative Product and UX audit loop for existing codebases. Smooths out real user friction (clicks, inputs, keyboard/touch flows, UI states, and cognitive load) over technical refactoring, with persistent state, anti-hallucination guardrails, and an objective stop criterion.
---

# Sandpaper: Product & UX Audit Loop

Iteratively audits product quality, usability, and production reliability on existing codebases. Prioritizes removing real end-user friction over internal technical refactoring, with persistent state and an objective stop criterion.

**Audit-only rule:** never modify application source code, configuration, or tests. The only editable file is `ROOT_AUDIT/.ux-audit-state.md`. In read-only mode (no write tool/permissions or user request), print the updated `.ux-audit-state.md` block at the end of the output, and in Round `N > 1` always ask the user to paste the last printed block (ignore stale copies on disk).

**Modular references (load only in their phase):**
- Phase 2 -> `references/ux-patterns.md` (4 pillars, absence proof, pattern catalog, and anti-duplication)
- Phase 3 -> `references/scoring-rubric.md` (severities, Core Loop Map formula, 1-10 rubrics, weights, and checklist)
- Output & state -> `references/templates.md` (output template, compact variant, and `.ux-audit-state.md`)

---

## Phase 0: Detection and Routing (no code reading)

### 0.1 Initial detection (always run first)
1. **Root (`ROOT_AUDIT`):** check for `.ux-audit-state.md` at the repo root and first-level app folders (`apps/*`, `packages/*`, `services/*`, `web/`, `mobile/`) via exact-path check or top-level directory listing (do not read file contents).
   - If exactly 1 `.ux-audit-state.md` exists, use its directory as `ROOT_AUDIT`. If `>= 2` exist, **stop** and ask which app to audit.
   - If none exists and multiple independent apps (`apps/`, `packages/`, `services/`, `web/`+`mobile/`) are present without a specified target, **stop** and ask for the path. A single app split into `frontend/`+`backend/` (or `client/`+`server/`) uses the repo root as `ROOT_AUDIT`.
2. **VCS and Date:** run only `git rev-parse --short HEAD` and `git status --porcelain -- <ROOT_AUDIT> ":(exclude)**/.ux-audit-state.md"` (never `git log`; always ignore `.ux-audit-state.md` when determining `clean | dirty`). Format: `<short_sha> (clean | dirty)` or `no-git` (if no terminal or git repo). Date: `YYYY-MM-DD` from environment or `R<N>`.
3. **Mode:** `Dynamic` only with a controllable real browser (Playwright, Puppeteer, DevTools/MCP) against a **safe local or staging** environment (never mutate production; `curl`/unit tests/logs do not count). Otherwise: `Static (code only)` without spinning up infrastructure.

### 0.2 Routing (evaluate in order)
1. **Read-only mode in Round `N > 1` without a pasted state block:** stop and ask for the latest `.ux-audit-state.md`.
2. **No `.ux-audit-state.md` exists:** **Round 1** (`Type: initial`) -> go to **Phase 1**.
3. **`Validated Context` incomplete or corrupted** *(missing element/subfield, missing citation, generic `Role`, assumed `Product`/`Core loop`, or synthesis adding facts outside the quote)*: run **Phase 1** only for damaged fields *(if only `Fixed Map Scenario` is missing, set it in Phase 2)*.
4. **User declares scope change:** update `Validated Context` with `[user:<date>]`, move affected paths to `Pending (scope updated)`, and continue to step 5.
5. **Decisions (`wontfix`/`backlog`/trade-offs/scenario confirmation):**
   - *Decisions only (no code changes or new round requested):* update `.ux-audit-state.md`, confirm in 2 lines, and **stop** *(add a 3rd line if `Maturity reached` is now met)*.
   - *Decisions + code changes/new round:* apply decisions and continue to step 6.
6. **Round `N > 1`:**
   - **No code changes** (`git diff <base_commit>..HEAD -- <ROOT_AUDIT> ":(exclude)**/.ux-audit-state.md"` empty and no new local changes excluding `.ux-audit-state.md` —if `Base commit` was `(dirty)`, confirm with the user—; or `no-git` with no declared files/IDs):
     - Switched `Static -> Dynamic`: run Round `N+1` (`Type: mode-change`) on `Section 5` (or full `[core-loop]` walkthrough if `None`), without incrementing `Rounds active`.
     - Meets `Stop Criterion`: emit Round `N+1` (`Type: close`) recalculating Sections 3, 6, and 7 (0 new findings).
     - `[core-loop]` paths remain in `Pending`: run Round `N+1` (`Type: pending`) on those paths only, without incrementing `Rounds active`.
     - Otherwise: **stop** and notify (in `no-git`, ask for resolved IDs and modified files).
   - **With code changes** *(or if `<base_commit>` does not exist or is not an ancestor of `HEAD` —check via `git merge-base --is-ancestor <base_commit> HEAD`; `exit != 0` indicates rebase/amend)*: skip Phase 1 -> run **Phase 2** (`Type: delta`). If mode also changed to `Dynamic`, include `Section 5`.

### 0.3 Zero-duplication state
- **Active (`## Active Findings`):** `open | partial`. Findings start as `open` (`Rounds active = 1`, `Partial/Reopened = 0/0`). In each `delta` round, unresolved findings add `+1` to `Rounds active`; add `+1` to `Partial` only in a round where a fix attempt at its location left it incomplete (updating `Friction savings` to the remaining savings), not when that finding was untouched.
- **Closed (`## Loop Memory`):** once marked `resolved`, `wontfix`, or `backlog`, **remove from `Active Findings`** and append 1 line to `Loop Memory` (`resolved` stores `UX Invariant` and paths; `wontfix`/`backlog` stores `scope: local|global` and rejected principle). A regression reopens the same `R<k>-<id>` in `Active Findings`, incrementing `Reopened`.

---

## Phase 1: Product Context (Round 1 Only — Anti-Hallucination Firewall)

**Strict prohibition:** before closing this phase, do not read source code, comments, `package.json`, DB schemas, tests, `git log`, folder/repo names as evidence, or code pasted in chat. List names only in `ROOT_AUDIT`, `ROOT_AUDIT/docs/`, and `<repo_root>/docs/`. Open at most 5 product docs (`PRD*`, functional `SPEC*`, non-boilerplate `README*`, user guides, or user-specified paths). Ignore technical sections, `Roadmap`/`Future`/`TODO`, and technical/agent files (`architecture*`, `api*`, `schema*`, `CHANGELOG*`, `CLAUDE*`, `AGENTS*`, `ADR*`, `RFC*`, `PLAN*`, etc.).

1. **The 3 mandatory elements (`Verbatim quote -> Synthesis`):**
   - **Product:** concrete problem and scope (exact `<= 30 words` quote).
   - **Primary user (3 subfields with individual `<= 30 words` quotes):** concrete `Role` (reject `"users"`/`"teams"`; if `>= 2` roles exist without picking one, **stop**), `Environment/device` (`desktop`, `mobile`, `both`), and `Frequency/level`.
   - **Core loop:** 1 single flow of 1-5 sequential steps (`trigger -> key actions -> outcome`). If `>= 2` main flows exist without picking one, **stop**. Allows 1-3 exact quotes (`<= 30 words` each, or 1 contiguous `<= 60 words` quote) from the **same section** with explicit causality and no `...` (feature bullet lists are always invalid). Cite real `file:line`, `file [section]` if line numbers are unavailable, or `user:<date>` if from chat. Synthesis must not introduce facts, actors, devices, or steps absent from the quote (normalizing phrasing or direct synonyms like `"laptop"` -> `desktop` or `"daily"` -> `recurring-daily` is allowed).
2. **Stop gate and user pressure:**
   - If any element or subfield is missing or vague: **STOP**, do not read code, and ask **only** for what is missing (max 1 closed-option follow-up; if `Product`, `Role`, or `Core loop` remains missing, **abort definitively** without creating `.ux-audit-state.md`). Only `Environment` or `Frequency` allows quick closure: present closed options without recommending one (`desktop / mobile / both`; `occasional / recurring-daily`); record `[ASSUMED — user-authorized <date>]` only if the user explicitly says they do not know and picks an option (blocks `Maturity reached`).
   - **If the user says "just read it from the code":** refuse to start the audit. Run only a **neutral exploratory pre-read** (no report, no `.ux-audit-state.md`): for a central router, extract route declarations only (prefer `path|route|Route|Screen` search in max 3 files without opening implementations >80 lines); for file-based routing (Next.js `app/`/`src/app/`/`pages/`/`src/pages/` excluding `api/`, Remix, SvelteKit, Expo Router), list alphabetically max 20 shallowest screen routes without opening components (if `>20`, note `showing 20 of N total routes; let me know if your flow is outside`); if no router exists, stop. Show the flat list **without grouping or suggesting a favorite** and ask verbatim: `(1) What problem does the product solve and what is its scope?; (2) Which route or sequence of routes is the main flow?; (3) What is the real user trigger and expected outcome?; (4) Who is the Primary user (role, device, frequency)?`. Validate the reply under the same rules; if the user insists you choose, **abort definitively**.
   - Once all 3 elements are complete and cited: proceed to **Phase 2**.

---

## Phase 2: Audit & Delta Review

*Load `references/ux-patterns.md` for the 4 Pillars, Static Prohibitions, Absence Proof, and Pattern Catalog.*

1. **Docs vs. code alignment:** if the documented flow does not exist or was replaced, **stop** (max 6 lines quote vs. code, no template, no `.ux-audit-state.md`). If it exists but is broken/truncated -> Blocker. If root navigation exposes `>= 2` top-level sections absent from docs or `/` redirects elsewhere -> ask confirmation in max 4 lines before issuing the report. Undocumented extra steps -> mark in the Map without proposing removal (if unanswered in R2, keep as `[Assumed requirement by silence in R2 — do not remove]`).
2. **Scope and lightweight mode for small apps:**
   - **Small apps (`<= 10` UI source files or `<= 3` main screens/routes):** audit the entire app in one round (`Pending: None`) using the compact format in `references/templates.md`.
   - **Medium/large apps:** max **15 source files** per round (`grep`/`glob`, router, layout, theme, shared types, and absence checks do not count), prioritized: (1) `[core-loop]` screens/forms from entry point, (2) `[core-loop]` components/modals/hooks, (3) `[core-loop]` handlers. In `[secondary]` from Round 2 onward, report only `Blockers` or 1-line extensions.
3. **Delta Review (Round `N > 1` with `Type: delta` only):**
   - Verify all active findings first (outside the 15-file cap) against `git diff <base_commit>..HEAD -- <ROOT_AUDIT> ":(exclude)**/.ux-audit-state.md"` + working tree (excluding `.ux-audit-state.md`). **If `<base_commit>` does not exist, is not an ancestor of `HEAD` (rebase/amend), or was `(dirty)`:** note it in Section 2 and directly inspect all active finding locations + working tree files (in `no-git`, ask for resolved IDs and modified files).
   - **Freeze rule:** for `Audited` files untouched in the diff, do not open new findings in an already-evaluated UX Layer (only when unlocking Layer 2/3 or switching to Dynamic). If `<base_commit>` does not exist, is not an ancestor of `HEAD` (rebase/amend), or in `no-git`, treat all `Audited` files as frozen except active finding locations, working tree files, and user-declared files.
   - Check up to 5 modified `Audited` files (priority: resolved Blocker/QW -> `[core-loop]` -> `[secondary]`) for regressions and `UX Invariant` breaks from `Loop Memory` (same check when auditing `Pending (modified unreviewed)`).
   - Flag `Recurring failure` (`Partial >= 2` or `Reopened >= 2`), `Trajectory regression` (if `Total friction` worsens), and stale findings (`Rounds active >= 3` in `open`; Blocker `>= 3` -> `Pause` in Section 7).
4. **UX Layer priority (track in `Evaluated UX Layers`):**
   - **Layer 1:** entry point, profile walkthrough, `E/L/Err/Ok` states, destructive errors, copy/comprehension, real accessibility. `Layer 1: Yes` when 0 `[core-loop]` paths remain in `Pending` (or `truncated`) and 0 `? (unread)` in the Map.
   - **Layer 2** *(once 0 active Blockers remain in `[core-loop]` with `Layer 1: Yes`: if total audited `[core-loop]` UI files `<= 10` or small app, evaluate Layer 2 **in this same round** if budget allows; otherwise move `[core-loop]` screens to `Pending (Layer 2)` for next round)*: profile agility (safe shortcuts on recurring desktop), continuity (URL, scroll, 401, dirty-form, `Undo`). *0 findings is valid if none apply.*
   - **Layer 3** *(once 0 Blockers and 0 Layer 1-2 QWs/SMs remain)*: reversible optimistic UI with rollback and visible consistency.
5. **Anti-inference:** cite only observed real line numbers (`file:line [symbol]` or DOM/network/console evidence in Dynamic). In the Map, write `? (unread: <component>)` for unopened children. Always run the **Absence Proof** (parent callbacks + cross-cutting layers) before reporting missing behaviors.

---

## Phase 3: Output, Rubric & Stop Criterion

*Load `references/scoring-rubric.md` for Map formula, 1-10 rubrics, weights, materiality threshold, and pre-output checklist; and `references/templates.md` for report and `.ux-audit-state.md` templates.*

1. **Caps and UX quota:** max **8 new findings** (`Blockers <= 3`, `Quick Wins <= 3`, `Structural UX Improvement <= 1`, `Pro Polish <= 2`), sequential IDs `R<N>-1..8`. Quota: `>= 60%` Pillar 1/3, `>= ceil(N/2)` Pillar 1, max 1 non-Blocker from Pillar 2+4 while Pillar 1 findings remain. **Scarcity permission:** `0` new findings (`None this round`) is valid and expected in pure verification rounds or clean apps.
2. **Stop Criterion (recommend closing if 1 or 2 holds):**
   - **1. Maturity reached:** `Primary user` has no `[ASSUMED]`, 100% `[core-loop]` covered (no `[core-loop]` in `Pending`, no `? (unread)`), `Layer 1: Yes | Layer 2: Yes`, 0 active Blockers, 0 active `CL` UX QWs/SMs, `Pillar 1 >= 8/10`, `Pillar 3 >= 8/10` (or `N/A`), and `Global >= 8.0/10`.
   - **2. Convergence:** 0 active Blockers, 100% `[core-loop]` covered, and: (a) 2 consecutive `delta` rounds with `New = 0/0/0/*` and no reduction in `CL` actives (only if 0 `CL` actives, or all remaining `CL` actives are stale `>= 3`, warning `Convergence with N stale CL findings`), or 1 pure verification round `0/0/0/0` with 0 `CL` actives; (b) last 2 `delta` rounds (ignoring `pending`/`mode-change`) have `Global` delta `<= +0.2` with no net drop in friction or `CL` actives; or (c) `Round >= 6` with `Global` delta `<= +0.3` over the last 2 `delta` rounds under the same Mode and weight scheme.
3. **Delivery:** run the pre-output checklist in `references/scoring-rubric.md`, print the template from `references/templates.md` (applying the compact variant for small apps), and update `ROOT_AUDIT/.ux-audit-state.md`.
