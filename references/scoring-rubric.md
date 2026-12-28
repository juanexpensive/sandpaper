# Phase 3 Reference: Severities, Map Formula, Rubrics & Stop Gate

Load only during **Phase 3** of `SKILL.md`.

---

## 1. Severities, Quota & Materiality Threshold

### Severity definitions and caps
- **Blocker (max 3):** prevents completing `[core-loop]`, loses/corrupts data (including `Err: No (destructive)`), exposes an unprivileged exploitable vulnerability, or traps the user without recovery. *If `> 3` real Blockers exist, report the top 3 by `[core-loop]` impact and list the rest in 1 line at the end of Blockers (`Additional Blockers deferred to next round: ...`) and in `Pending`.*
- **Quick Win (max 3):** cuts friction or adds feedback/state without changing information architecture or conceptual step count (`<= 1 day`, even across multiple files if mechanical). Prioritize Pillar 1 over Pillar 2/4 except Blockers.
  - *Pillar 1 tie-breaker:* (1) removing steps/context switches/re-entry/batch cost, (2) error recovery and missing states, (3) defaults, comprehension, and recognition over recall, (4) keyboard/HTML micro-attributes.
- **Structural UX Improvement (max 1):** redesigns the `[core-loop]` flow (merging steps/screens, modal to inline, batch continuity, eliminating cross-view context switches). Pillar 1/3 only; **never** use for store/state-management refactors or internal architecture.
- **Pro Polish (max 2):** non-blocking consistency or micro-interactions. **From Round `N >= 2`:** prohibited unless citing two concrete contradicting locations inside `[core-loop]` or perceptible blocking latency; when in doubt, write `None this round`.

### UX quota and anti-refactor rules
- **Global cap & overflow:** max **8 new findings** (`Blockers > Quick Wins > Structural UX > Pro Polish`), sequential IDs `R<N>-1`..`R<N>-8`. If a `[core-loop]` file has real findings exceeding a category cap or the global cap of 8, **do not** mark it fully `Audited`: record it as `Pending (truncated by cap in R<N>)` so it is resumed next round without losing findings.
- **UX quota:** `>= 60%` in Pillar 1/3 and `>= ceil(N/2)` in **Pillar 1** while **unreported** `[core-loop]` friction exists (reduce `N` rather than inventing filler). While Pillar 1 (Layer 1 or 2) issues remain in `[core-loop]`, max **1 non-Blocker** from Pillar 2+4. Exceptions (justify in 1 line): (a) confirmed exploitable security/data-loss Blockers; (b) 1-2 finding rounds with no real Pillar 1/3 friction (allows 1 Pillar 2/4 finding).
- **Anti-overcompression & anti-refactor:** never compress clicks by overloading cognitive load or removing irreversible-delete confirmations; never inflate a minor tweak into a Quick Win to avoid 0 findings; never report internal refactors, library migrations, or generic advice.

### Materiality threshold (Round `N > 1`)
- **Pillar 1/3 (Blocker, Quick Win, or Structural UX):** must justify at least one of:
  - (a) reduces `>= 1` unit of `Total friction` in the Map,
  - (b) prevents data loss or frequent recoverable error (including dirty-form dismissal),
  - (c) covers a missing state (`E`/`L`/`Err`) *(no `missing-loading` on instant actions; no `missing-empty-state` on non-emptiable collections)*,
  - (d) adds `Ok` confirmation / natural continuation *(omit if state change is immediately visible in the same viewport or navigates to the created resource)*, or fixes copy that contradicts code, exposes raw technical errors, uses opaque jargon/CTAs, or creates ambiguous hierarchy between primary and secondary/destructive CTAs *(no stylistic wordsmithing)*,
  - (e) removes perceptible blocking wait on frequent reversible mutations (Layer 3), preserves URL/scroll/filter context (Layer 2), or fixes keyboard focus loss.
- **Pillar 2 & 4 (Round `N > 1`):** only **(f)** a verifiable failure that breaks/corrupts `[core-loop]`, exposes secrets/auth bypass, or causes a silent error on a `[core-loop]` mutation *(no preventive hardening or generic best practices)*.

---

## 2. Unified Core Loop Map Formula

- **Start, empty check, and end:**
  - **Row 0 (Entry):** starts at the user's habitual entry screen (post-login/home view) up to the trigger (`0` clicks if already visible). If `Fixed Scenario` assumes existing data, still check `Empty` on the entry screen when the collection can be empty (no second Map needed).
  - **Last row (Cycle close):** documents `Ok` (visible feedback + focus/navigation target + natural continuation: clean return to start in repetitive tasks, or transition to the value state in transactional flows).
- **Units:**
  - **1 click:** mouse click/tap (dropdown open + select = 2; `autoFocus`/Tab = 0).
  - **1 input:** manual field entry/selection (excluding valid defaults).
  - **1 screen:** route change or blocking modal.
  - **1 `profile_friction` unit:** `1 switch` keyboard<->mouse (recurring desktop) and/or `1 critical touch friction` (`<44px`, keyboard occluding CTA, `hover`-only, on mobile/`both`).
- **States (`E/L/Err/Ok`):** `Yes`, `No`, `No (destructive)`, `N/A` (never penalizes), or `? (unread)`. Each applicable `No` = 1 missing critical state (`No (destructive)` wiping manual input = UX Blocker).
- **`Total friction` and `% reducible`:**
  - `Total friction` = `clicks + inputs + screens + profile_friction` *(where `profile_friction` = `switches` on recurring desktop; `touch` on mobile; `switches + touch` on `both`+recurring; `touch` on `both`+occasional; `0` on occasional desktop)*.
  - Numerator of `%` = sum of savings in **those exact same terms** on the `Fixed Scenario` main path from **all active findings** (prior from `Friction savings` with strict grammar `-Nc/-Ni/-Np/-Nf` or `0` + new), **excluding** `wontfix` and `backlog`, broken down by ID *(error-path savings go in `Observable improvement` without changing `%`)*. **Anti-double-counting:** if two findings act on the same step (e.g., a QW removes 1 click in a modal and an SM removes the modal), count only the non-overlapping net saving and note which ID is subsumed.
  - If any `? (unread)` exists, sum confirmed steps with `(partial minimum; N unread steps)` and cap Pillar 1 at **7/10**. For repetitive batch use, add `Batch cost (x5 repetitions)` and treat missing batch continuity as a Pillar 1 finding.

---

## 3. Anchored Rubrics & Weights (1-10; `wontfix`/`backlog` do not penalize)

### Pillar 1 (UX & Friction)
- **1-2:** `[core-loop]` cannot be completed or causes data loss.
- **3:** `>= 1` active UX Blocker (including `Err: No (destructive)`).
- **4:** 0 UX Blockers, `>= 2` missing states (`No`) **AND** `> 30%` reducible friction.
- **5:** 0 UX Blockers, `>= 2` missing states **OR** `> 30%` reducible friction **OR** `>= 3` reducible `profile_friction` units **OR** `>= 2` active comprehension/decision findings in `[core-loop]` (`ambiguous-cta`, `competing-primary-cta`, `jargon-or-opaque-state`, `decision-data-hidden`, `recall-over-recognition`, `contradictory-copy`), without meeting band 4.
- **6:** 0 UX Blockers, `1` missing state and/or `11%-30%` reducible friction and/or `1-2` reducible `profile_friction` units and/or `1` active comprehension/decision finding in `[core-loop]`, without exceeding band 5.
- **7:** 0 UX Blockers, 0 missing states, 0 reducible `profile_friction`, and `<= 10%` reducible friction, but `>= 1` active UX Quick Wins/Structural Improvements (`Scope: CL`), `? (unread)`, `[core-loop]` paths in `Pending`, or `Layer 2: No`.
- **8:** 0 of the above (`0%` pending reduction from active findings), 100% `[core-loop]` covered, and `Layer 1: Yes | Layer 2: Yes`.
- **9:** meets 8 and 0 Blockers or pending pattern extensions in audited `[secondary]` files.
- **10:** meets 9 + Dynamic Mode verification with no friction found.

### Pillars 2, 3 & 4
- **1-3:** active critical Blockers. **4-6:** visible gaps or medium risks in `[core-loop]`. **7:** 0 Blockers, but `>= 1` active Quick Win or Structural Improvement in `[core-loop]`. **8:** 0 Blockers, 0 Quick Wins, and 0 Structural Improvements active in `[core-loop]` (`Pro Polish` does not block 8/10). **9-10:** production-solid (10 requires Dynamic Mode).

### Weighted Global Score (exact weights by mode and `N/A`)
| Mode / N/A | Pillar 1 (UX) | Pillar 3 (Polish) | Pillar 2 (Tech) | Pillar 4 (Readiness) |
| :--- | :---: | :---: | :---: | :---: |
| Dynamic (full) | 55% | 25% | 10% | 10% |
| Dynamic (P2 = `N/A`) | 65% | 25% | N/A | 10% |
| Static (full; 10% cap on P3) | 70% | 10% | 10% | 10% |
| Static (P2 = `N/A`) | 80% | 10% | N/A | 10% |
| Static (P3 = `N/A`) | 80% | N/A | 10% | 10% |
| Static (P2 & P3 = `N/A`) | 90% | N/A | N/A | 10% |

---

## 4. Pre-Output Checklist (internal, do not print)
1. Are new findings `<= 8`, IDs sequential, Pillar 1 quota met, and Pillar 2+4 `<= 1` non-Blocker if Pillar 1 issues remain?
2. Does every finding cite a real `file:line [symbol]` (or DOM/network/console evidence) and every Map cell reflect `Fixed Scenario`?
3. Does `Target achievable` sum **all active findings** (prior from `Friction savings` + new, no double-counting) and exclude `wontfix`/`backlog`?
4. Does Pillar 1 match the rubric, `Global` match the weight table, and `Loop Status` match the Stop Criterion?
5. Is `ROOT_AUDIT/.ux-audit-state.md` synced (`Type`, `Resolved CL`, `Evaluated UX Layers`, `Scope`, `Friction savings`, `Partial/Reopened`, `Loop Memory`, `Verified Defenses`, and `Section 5`)?
