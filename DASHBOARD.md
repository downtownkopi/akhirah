# Akhirah — Top-Level Dashboard

Rolls up both learning systems. Each has its own detailed dashboard — this is the one-glance view. Regenerate whenever either sub-dashboard changes significantly.

| System | Cards (SRS) | Due today | Inbox (pending approval) | Grammar/topic trackers | Accuracy | Streak |
|---|---|---|---|---|---|---|
| [arabic-studies](arabic-studies/DASHBOARD.md) | 1000 | 1000 (2026-11-23 snapshot) | 0 | 121 topics across 8 trackers, 0 mastered | — (`stats.json` just added) | 0 days |
| [islamic-studies](islamic-studies/DASHBOARD.md) | 0 | 0 | 205 (amar extraction, awaiting approval) | 7 sciences tagged on cards (Adab & Usool al-Talab, Aqeedah, Fiqh, Hadith, Sciences of Language & Logic, Seerah & History, Tafseer & Qur'an Sciences) | — (no reviews yet) | 0 days |

Per-folder `stats.json` tracks accuracy (correct/total self-grades, quality ≥ 3 = correct) and a day-streak, updated at end of each quiz session. See either `CLAUDE.md` for the exact update rules.

## Quick status

- **arabic-studies**: 1000 vocab cards live, all due (huge backlog, untouched since extraction). Grammar: 121 topics tracked, all still `new` (gate rule — nothing drilled yet). MCQ mode added to vocab quiz (2026-12-06), alongside existing free-type.
- **islamic-studies**: system built 2026-12-06. 205 candidate cards sit in `inbox.md` from a full `amar/` extraction pass (all 51 `.md` files), not yet promoted to `cards.json` — say "add these" there to activate SRS tracking. Cards now tagged by science (not just course) — see `islamic-studies/DASHBOARD.md` for the breakdown. `ittqan/` (PDFs) and `zad/` (empty) not yet processed.

## Next actions (either system)

1. **islamic-studies**: review/approve `inbox.md` candidates → they become due cards.
2. **arabic-studies**: start chipping into the 1000-card backlog (suggested order in its own `DASHBOARD.md`).
3. **islamic-studies**: queue `ittqan/` PDF extraction when ready for a second pass.

## Maintenance note

This file is a manual rollup, not auto-generated. Update the table + quick status whenever you update either sub-`PROGRESS.md`/`DASHBOARD.md`, or regenerate by re-reading both.
