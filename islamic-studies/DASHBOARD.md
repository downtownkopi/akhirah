# Islamic Studies Dashboard

Generated: 2026-12-06. Regenerate whenever `cards.json` changes significantly (end of a big extraction/quiz session). This is a derived view — `PROGRESS.md` stays the authoritative session-state file.

## Overall

| Metric | Value |
|---|---|
| Total cards (`cards.json`) | 0 |
| Pending in inbox (awaiting approval) | 205 |
| Due today | 0 |
| Cards ever reviewed | 0 |
| Accuracy (all-time) | — (no reviews yet) |
| Study streak | 0 days |

Nothing promoted to `cards.json` yet — all 205 drafted cards sit in `inbox.md` awaiting approval. Accuracy/streak live in `stats.json`, updated after each quiz session (see `CLAUDE.md`).

## Inbox breakdown by science

| Science | Candidate cards | Source files |
|---|---|---|
| Adab & Usool al-Talab | ≈115 | 29 (`amar/Barnaamaj Usool al-Ilm/`) |
| Fiqh & Its Principles | ≈21 | 6 |
| Hadith & Its Sciences | ≈19 | 4 |
| Aqeedah & The Foundations of The Religion | ≈15 | 3 |
| Sciences of Language & Logic | ≈12 | 3 |
| Seerah & History | ≈12 | 3 |
| Tafseer & The Sciences of The Qur'an | ≈11 | 3 |
| **Total** | **205** | **51** |

All 51 `amar/.md` files are now fully processed (first pass covered 40, a follow-up pass filled the remaining 11: Hadith #3-4, and all of Sciences of Language & Logic, Seerah & History, Tafseer & The Sciences of The Qur'an).

## Not yet touched

- `amar/Firaq/*.mp3` — untranscribed audio (would feed Aqeedah & The Foundations of The Religion once transcribed).
- `amar/Arabic/*.pdf` — unprocessed (would feed Sciences of Language & Logic).
- `ittqan/` — PDFs across 5 courses (Tajweed, Fardhu Ain, Adab/Lughatul/Tarikh/Rasm al-Qur'an, Qiraat). Queued for a future pass; would feed mostly Tafseer & The Sciences of The Qur'an and Fiqh & Its Principles (see mapping table in `CLAUDE.md`).
- `zad/` — empty.

## Next action

1. Review `inbox.md` — approve all, by section, or by science (e.g. "add all the Fiqh ones").
2. Once promoted, due counts and the overall table above go live.
3. Queue `ittqan/` extraction when ready for a second source pass.
