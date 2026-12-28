# Phase 2 Reference: UX Pillars, Absence Proof & Pattern Catalog

Load only during **Phase 2** of `SKILL.md`.

---

## 1. The 4 Pillars

### Pillar 1 — Frontend UX & Friction (Top Priority)
*Platform-agnostic clause: adapt controls to the real stack (`<button>`/`Pressable`/`Button`, URL/deep-link/native navigation, web/native styling); never demand web-only patterns in native apps.*

- **(Layer 1) Entry, profile walkthrough, and trajectories:**
  - Discoverable entry point without deep menus (`entry-buried`), clicks/inputs/screens, merging or removing steps/modals (inline editing, bulk actions, or `Save & next` in repetitive workflows), search/typeahead on growing lists, smart defaults, last-selection memory, and non-CRUD friction (`pogo-sticking`, `decision-data-hidden`, `slow-filter-find`, `scroll-selection-loss`).
  - *Recurring desktop (including `both` only if `Frequency` is recurring/daily):* completable **keyboard-only** (`autoFocus` on open, focus return after closing modals/deleting rows, arrow/Tab navigation, `Enter`, `Escape`) with no avoidable mouse-keyboard switches.
  - *Mobile or occasional (and extra check for `both`):* `inputMode`/`type`, `autoComplete`, touch targets `>= 44px`, virtual keyboard not occluding active inputs/CTAs, primary CTA visible without hidden scroll, no monolithic forms, no `hover`-only or right-click interactions.
- **(Layer 1) Cognitive load, comprehension, errors, and states (`E/L/Err/Ok`):**
  - Primary CTA visible on entry without competing with secondary actions (`competing-primary-cta`), safe separation from destructive actions (`misclick-proximity`), clear verb-based labels/CTAs without jargon (`ambiguous-cta`, `jargon-or-opaque-state`), recognition over recall, format constraints shown before error, and critical icon-only actions with visible label or discoverable tooltip (`aria-label` alone is not enough for sighted users).
  - Inline validation next to the field with auto-focus to the first invalid field, explanation on disabled actions, double-submit prevention, actionable *Empty*, contextual *Loading*, human-readable *Error* without raw codes and **recoverable without wiping user input** (wiping manual input in `[core-loop]` -> mark `Err: No (destructive)` = **UX Blocker**), *Success (`Ok`)* with natural flow continuation, and real mechanical accessibility.
- **(Layer 2) Agility and continuity:**
  - **Discoverable** shortcuts (**only if** `desktop`/`both` + `recurring/daily` + repeated action in `[core-loop]`; always specify **(a)** disabled when focus is in `input`/`textarea`/`select`/`contentEditable` and **(b)** never override native browser/OS shortcuts `Ctrl/Cmd+F/T/W/R/L/C/V`).
  - Filter/sort/view persistence in URL or storage, protection against error/401/403 and **accidental dirty-form dismissal** (backdrop click/`Escape`/back navigation), and `Undo` instead of intrusive confirmation modals except for irreversible deletes.
- **(Layer 3) Perceived speed:**
  - Optimistic updates (**only if** frequent mutation in `[core-loop]`, reversible/low-risk —never payments, irreversible sends, or destructive deletes— and currently blocking; always specify **rollback UX**: revert UI state, human-readable error, and retry) and removal of full-screen blocking spinners.

### Pillar 2 — Backend & Data Reliability
- If `ROOT_AUDIT` is frontend-only with no backend or local persistence layer, mark `N/A`.
- Report only issues directly affecting `[core-loop]`. A Pillar 2 finding is a **Blocker only if** (a) it breaks or corrupts data in normal `[core-loop]` usage, or (b) it is an unprivileged exploitable vulnerability (real IDOR/auth bypass); never theoretical hardening or speculative optimizations.

### Pillar 3 — Polish & "Pro" Feel
- **Dynamic Mode:** effective contrast (`>= 4.5:1` text / `>= 3:1` controls), `:focus-visible`, no viewport overlaps/truncations, clear primary/secondary CTA hierarchy, consistent control variants, and non-blocking micro-interactions.
- **Static Mode:** only visible inconsistencies in `[core-loop]` controls (e.g., same CTA with conflicting variants or swapped Confirm/Cancel order) and blocking animations. Do not report hardcoded CSS/hex values without demonstrable visual inconsistency. If nothing applies -> `N/A (static mode)`.

### Pillar 4 — Production Readiness
- Only runtime failures directly impacting real users (silent errors on `[core-loop]` mutations, client-exposed secrets). **Do not audit CI/CD, build scripts, or DB migrations.** No over-engineering. *(Verified responsive breakage belongs in Pillar 1 / Dynamic Pillar 3.)*

---

## 2. Static Mode Prohibitions & Absence Proof

### Static Mode Prohibitions (send to Section 5 `Unverifiable in current mode`)
- Effective contrast; visual focus without reading global styles/theme; real viewport responsive layout; CSS-reordered visual layout (`order`/`grid`/`position`); latencies in ms.
- **Mobile UX in Static:** report `touch-target-small` only when explicit code/classes set `< 44px` without compensating padding; send `keyboard-occludes-cta` and viewport overlaps to Section 5 unless scroll/avoidance is verifiably absent in fixed containers.
- Accessibility/keyboard/focus inside third-party UI libraries (Radix, MUI, Chakra, Headless UI) unless custom code overrides/breaks them.
- Unbroken native HTML/browser behavior (`<button>` without `type` inside `<form>` defaults to `submit`; `Enter` submits native forms).
- Validation/auth/limits in external APIs or backends outside the workspace.
- Backend volume performance (pagination/N+1 in Pillar 2) unless the collection verifiably grows unbounded with user activity *(does not block UX search/filter findings like `slow-filter-find` or `long-select-no-search`)*.

### Minimum Evidence in Dynamic Mode
Every `Verification: Execution` tag must cite at least one literal runtime observation: HTTP status + endpoint (`POST /api/orders -> 500`), literal console/UI message, or selector + measured DOM state/size (`button.save: 28x28px`).

### Absence Proof (mandatory before reporting missing behaviors)
Before reporting missing auth, validation, 401/500 handling, `Escape`, `silent-error`, `missing-error-recovery`, `missing-success-feedback`, `double-submit`, or `missing-loading`:
1. Inspect the **parent** component/hook implementing callbacks passed via props (`onSubmit`, `onSave`, `onDelete`, `onAction`).
2. Inspect cross-cutting layers: middleware, router, HTTP interceptor, layout, framework conventions (`error.tsx`, `loading.tsx`, `ErrorBoundary`, `errorElement`), global providers (`QueryClient`, SWR, Redux/Zustand, `FormProvider`), and shared validators.
- These files **do not count** toward the 15-file cap when ruling out false positives; if inaccessible, move to Section 5.
- Record verified defenses and per-file `not-applicable` rejections (e.g., irreversible payment -> no optimistic UI) in `## Verified Defenses & Exclusions` of `.ux-audit-state.md`.

### Fixed Map Scenario
For conditional branches not defined in docs, pick the code's default path (`default` branch / initial state without special flags / error-free path) or, if branches are symmetric with no explicit default, **stop** and ask the user to choose before building the Map; tag as `[Proposed scenario — confirm in Section 8]` in Round 1. If the user applies changes in Round 2 without replying, lock it as `[Scenario locked by silence in R2]` with a 1-line warning in Section 3.

---

## 3. Pattern Catalog, Deduplication & Grouping (All Rounds)

### Seed vocabulary
Always reuse existing tags (max **1 new pattern in Round 1 and Round 2**; from Round 3 onward, **0 new patterns** unless a new flow was added in the diff; never invent generic tooltip/visual-help patterns without measurable functional failure):
- **Entry & trajectory:** `entry-buried`, `click-bloat`, `pogo-sticking`, `bulk-action-missing`, `long-select-no-search`, `slow-filter-find`, `mouse-keyboard-switch`, `missing-default`, `missing-shortcut`
- **Comprehension & cognitive load:** `ambiguous-cta`, `competing-primary-cta`, `jargon-or-opaque-state`, `contradictory-copy`, `raw-error-exposed`, `hidden-format-rule`, `unlabeled-icon-action`, `recall-over-recognition`, `decision-data-hidden`, `misclick-proximity`, `non-semantic-interactive`, `missing-field-label`
- **States, errors & continuity:** `inline-validation`, `double-submit`, `form-data-loss`, `dirty-form-close`, `missing-empty-state`, `missing-loading`, `missing-error-recovery`, `missing-success-feedback`, `modal-trap`, `focus-return-missing`, `error-focus-missing`, `scroll-selection-loss`, `state-loss-nav`, `view-prefs-not-persisted`, `optimistic-missing`
- **Mobile:** `touch-target-small`, `keyboard-occludes-cta`
- **Technical / Polish:** `server-validation`, `n-plus-one`, `auth-bypass`, `silent-error`, `ui-inconsistency`

### Anti-repetition and anti-drip rules
- **Anti-alias semantic deduplication:** in Round `N > 1`, check that the proposed fix does not repeat any `rejected principle` in `Loop Memory` even under a different `Pattern` tag (e.g., `dirty-form-close` vs. `form-data-loss`, `click-bloat` vs. `pogo-sticking`) or any entry in `Verified Defenses & Exclusions`. If `scope: global`, omit across the entire codebase; if `scope: local`, omit only in that file/flow.
- **Anti-oscillation:** never contradict a `UX Invariant` from a `resolved` item unless a demonstrable regression occurred.
- **Cross-file grouping:** merge multiple locations of the same pattern into one systemic finding. If a pattern found in `Pending` already exists as an **active** finding in another `[core-loop]` file, **do not create a new ID**: append the location to the existing row and report it in Section 2 as `Pattern extension R<k>-<id>`. If a previously `resolved` pattern `R<k>-<id>` reappears in `[core-loop]`, group it into a single **adopt existing solution** finding referencing `R<k>-<id>`.
- **Compacting `Loop Memory`:** if it exceeds 25 lines, group only `resolved` items with `>= 3` rounds of age (`Current_round - R<N> >= 3`) sharing the same `Pattern`, preserving compact `ID:file` pairs (e.g., `R1-3:List.tsx, R2-1:Detail.tsx`) and all distinct `UX Invariants`; never compact `wontfix`/`backlog` entries with `scope: global`.
