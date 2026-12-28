# Output & State Reference: Literal Templates

Load when writing the final report and updating `ROOT_AUDIT/.ux-audit-state.md`.

---

## 1. Literal Output Template (8 Sections)

*(In read-only mode, append the updated `.ux-audit-state.md` block at the end.)*

### Compact Variant (Small apps: `<= 10` UI source files or `<= 3` main screens)
- In Round 1, omit `### 2. Delta Review` (keep numbering `1, 3, 4...`).
- In `### 4. Prioritized Findings`, omit empty categories (if all are empty, write `None this round`) and use this literal 3-line block per finding instead of the 6 subfields (keeping Map, Metrics, Loop Status, and `.ux-audit-state.md` intact):
  - **[R<N>-1] <Title>** *(Scope | Pillar | Pattern | Verification)*
    - **Location & defect:** `file:line [symbol]` — <reproducible defect and user impact>
    - **Minimal UX fix & check:** <minimal UX/code change> | **R<N+1> criterion:** <binary condition>

```markdown
## Product & UX Audit — Round <N>

**Verification mode:** Static (code only) | Dynamic (running app)
**Current base commit:** `<short_sha> (clean | dirty)` | `no-git`
**Reviewed scope:** <individual files tagged `[core-loop]` or `[secondary]`, max 15>
**Pending for future rounds:** <paths/folders tagged `[core-loop]` / `[secondary]`, or "None">
*(If applicable)* **Assumptions notice:** <subfields `[ASSUMED — user-authorized <date>]`>

### 1. Product Context
**Sources read in Phase 1:** <exact list of doc files read, or "User responses only">
- **Product:** `"[file:line | file [section] | user:<date>]"` `"<verbatim quote <= 30 words>"` -> **Synthesis:** <1 line grounded in quote>
- **Primary user:**
  - Role: `"[source]"` `"<quote>"` -> <synthesis>
  - Environment/device: `"[source | ASSUMED — user-authorized <date>]"` `"<quote>"` -> <synthesis>
  - Frequency/level: `"[source | ASSUMED — user-authorized <date>]"` `"<quote>"` -> <synthesis>
- **Core loop:** `"[source]"` `"<1-3 exact quotes <= 30 words each, or 1 quote <= 60 words>"` -> **Synthesis:** <trigger -> key actions -> outcome>

### 2. Delta Review
*(Round 1: `Not applicable (Round 1).` | `Type: pending`: `No new code changes; auditing Pending paths.` + report below if `UX Invariant` broke in `modified unreviewed` paths | `Type: mode-change`: `Switched Static -> Dynamic with no code changes; dynamic verification executed.` | `Type: close`: `Closing round; metrics recalculated after prior decisions.` | If `<base_commit>` was missing/rebased/amended or `(dirty)`: note in 1 line | `no-git` without file list: add `(partial regression coverage: no-git)`.)*
- `R<k>-<id>` — **resolved** — <criterion evidence with location>
- `R<k>-<id>` — **partial | regression** — (a) Missing: <...>; (b) Minimal fix: <...>
- *(If applicable)* **Trajectory regression / Broken UX Invariant:** <detail with `R<k>-<id>` and location>
- *(If applicable)* **Recurring failure:** `R<k>-<id>` -> review verification criterion or flow architecture.
- *(If applicable)* **Pattern extension `R<k>-<id>`:** `<file:line>`
- *(If applicable)* **Stale / Decision needed (`Rounds active >= 3`):** `R<k>-<id>` (<summary>) -> confirm priority or mark `wontfix`/`backlog`.
- **Unchanged active findings:** `<list of IDs with status, or "None">` *(do not re-explain; see `.ux-audit-state.md`)*.

### 3. Core Loop Map (Mandatory)
**Evaluated scenario (fixed):** <copy from `Fixed Map Scenario`, `[Proposed scenario — confirm in Section 8]`, or `[Scenario locked by silence in R2]`>

| Step | Screen / Component | Clicks | Inputs | Screens | Profile friction (Switches / Touch) | States (E/L/Err/Ok) | Friction detected |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- | :--- |
| 0. Entry | `path/file.tsx:line` | 0 | 0 | 0 | 0 | E:Yes / L:Yes / Err:N/A / Ok:N/A | ... |
| 1. ... | `path/file.tsx:line` | 0 | 0 | 1 | 1 switch / 0 touch | E:N/A / L:Yes / Err:No / Ok:N/A | ... |
| N. Cycle close | `path/file.tsx:line` | 0 | 0 | 0 | 0 | E:N/A / L:N/A / Err:N/A / Ok:Yes | <focus + natural continuation> |

**Current total:** `X clicks, Y inputs, Z screens, W profile friction (Total = T)` *(add `(code estimate)` or `(partial minimum; N unread steps)` if applicable)* -> **Target achievable:** `X' clicks, Y' inputs, Z' screens, W' profile friction (Total = T', -P%)` `(breakdown: R1-2: -1 click; R<N>-1: -2 clicks, -1 screen)`.
*(If repetitive batch usage)* **Batch cost (x5 repetitions):** <brief note>.

### 4. Prioritized Findings

#### Blockers (Priority 1 — max 3)
*(Write "None this round" if empty. If >3, add 1 line `Additional Blockers deferred to next round: ...`.)*

- **[R<N>-1] <Short title>** *(Scope: `CL|SEC` | Pillar: <1|2|3|4> | Pattern: `<kebab-case>` | Verification: Code / Execution)*
  - **Exact location:** `path/file:line [symbol/block]` *(or `URL + selector/component + runtime evidence [DOM/network/console]` if `Execution`; list all if systemic)*
  - **Defect or gap:** <reproducible, concrete fact>
  - **Product impact:** <direct effect on core loop, friction, retention, or integrity>
  - **Observable improvement (Before -> After):** <concrete user gain>
  - **Interaction spec & minimal fix:** *(1) UX behavior: trigger/shortcut + hint (+ input/native guards for shortcuts, or rollback UX for optimistic updates), focus target, exact microcopy, transition; (2) Minimal change in affected files (no library migrations or architectural refactors; for Structural UX Improvements, focus on target flow, states, placeholder copy `[e.g., "..."]`, and affected modules).*
  - **Verification criterion (for Round N+1):** <binary condition based on observable UX outcome, not coupled to a specific component name>

#### High Impact / Low Effort (Quick Wins — max 3)
*(Sequential IDs `R<N>-<next>`. Same template or "None this round".)*

#### Structural UX Improvement (max 1)
*(Sequential IDs `R<N>-<next>`. Same template or "None this round".)*

#### Pro Polish (max 2)
*(Sequential IDs `R<N>-<next>`. Same template or "None this round".)*

### 5. Unverifiable in Current Mode
*(In Round `N > 1` with no mode change: list only new items or write `No changes since R<N-1> (see .ux-audit-state.md)`.)*
- <items requiring a real browser, inaccessible parent/cross-cutting layers, external backends, or unread components, or "None">

### 6. Maturity Metrics
| Dimension | Weight | Round N | Delta |
| :--- | :---: | :---: | :---: |
| UX & Friction (Pillar 1) | <per weight table> | X/10 | +0 / N/A |
| Pro Polish (Pillar 3) | <per table or N/A> | X/10 | +0 / N/A |
| Backend & Data (Pillar 2) | <per table or N/A> | X/10 | +0 / N/A |
| Production Readiness (Pillar 4) | <per table> | X/10 | +0 / N/A |
| **Weighted Global** | **100%** | **X.X/10** | **+0.0 / N/A** |

### 7. Loop Status
- **Decision:** `Continue` | `Pause pending stale Blocker decision` | `Recommended to close (Maturity reached)` | `Recommended to close (Convergence)` — <1-line justification>.

### 8. Immediate Action & Next Round
*(If Section 7 recommends closing, replace the 4 bullets with a single closing line confirming the end of the loop and how to reopen it if scope changes.)*
1. Indicate which IDs you will implement in code.
2. Indicate which IDs you discard (`wontfix`, specifying `local` or `global`) or move to `backlog` (with a brief reason).
3. *(If applicable)* Confirm the `[Proposed scenario]` in the Map and/or whether undocumented steps are business requirements or removable friction.
4. If you only send decisions with no code changes, I will update `.ux-audit-state.md` without opening a new round; once you apply changes, invoke `sandpaper` for Round `N + 1`.
```

---

## 2. Template for `ROOT_AUDIT/.ux-audit-state.md`

```markdown
# Sandpaper — Product & UX Audit State

## Validated Context
- **Product:** `"[file:line | file [section] | user:<date>]"` `"<verbatim quote>"` -> **Synthesis:** <1 line>
- **Primary user:**
  - Role: `"[source]"` `"<quote>"` -> <synthesis>
  - Environment/device: `"[source | ASSUMED — user-authorized <date>]"` `"<quote>"` -> <synthesis>
  - Frequency/level: `"[source | ASSUMED — user-authorized <date>]"` `"<quote>"` -> <synthesis>
- **Core loop:** `"[source]"` `"<1-3 exact quotes>"` -> **Synthesis:** <trigger -> key actions -> outcome>
- **Fixed Map Scenario:** <scenario locked in Round 1, `[Proposed scenario — confirm in Section 8]`, or `[Scenario locked by silence in R2]`>

## Code Coverage
- **Evaluated UX Layers in [core-loop]:** Layer 1: <Yes/No> | Layer 2: <Yes/No> | Layer 3: <Yes/No>
- **Audited (individual files):** `path/a.tsx` `[core-loop]` (R1), `path/b.ts` `[core-loop]` (R1), `path/c.tsx` `[secondary]` (R1)
- **Pending:** `src/checkout/pay.tsx` `[core-loop]`, `src/settings/` `[secondary]` *(or "None")*

## Pending Dynamic Verification (Section 5)
- <item unverifiable in Static Mode awaiting real browser, or "None">

## Verified Defenses & Exclusions
- `auth-401` (`src/lib/http.ts:42`): Global interceptor refreshes session; do not re-report unless this file changes.
- `optimistic-missing` (`src/checkout/pay.tsx`): Irreversible payment, do not propose.

## Round History
*(Type: `initial | delta | pending | mode-change | close` | Round 1 uses `initial` | `Resolved CL` = `CL` findings moved to `resolved` in that round, excluding `wontfix`/`backlog` | `CL Friction` = `C/I/S/P (Total)`)*

| Round | Date | Type | Mode | Base commit | CL Friction | New (B/QW/SM/PP) | Resolved CL | UX | Polish | Tech | Readiness | Global |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | YYYY-MM-DD | initial | Static | `<sha> (clean \| dirty)` | X/Y/Z/W (T) | 1/2/0/0 | 0 | X/10 | X/10 | X/10 | X/10 | X.X/10 |

## Active Findings
*(Only `open | partial` states; once `resolved`, `wontfix`, or `backlog`, move immediately to `## Loop Memory`. `Friction savings` grammar: `-Nc/-Ni/-Np/-Nf` or `0`.)*

| ID | Scope | Pillar | Pattern | Category | Location | Friction savings | Summary | Verification criterion | Status | Rounds active | Partial/Reopened | Note |
| :--- | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| R1-1 | CL | 1 | `inline-validation` | Blocker | `file:line [symbol]` | `-1c/-1p` | ... | ... | open | 1 | 0/0 | — |

## Loop Memory (Resolved & Discarded)
- `R1-3` (`resolved R2` | Quick Win | `missing-loading`) [`src/views/List.tsx`]: Contextual skeleton on main list | UX Invariant: Keep loading feedback without hiding active filters.
- `R1-2` (`wontfix R2` | `click-bloat` | `scope: local`) [`src/views/Modal.tsx [DeleteModal]`]: Remove delete confirmation | Reason: security requirement.
```
