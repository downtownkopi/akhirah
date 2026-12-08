# Islamic Studies — Agent Instructions

This folder is a self-contained Islamic studies learning system: a question bank (MCQ + short-answer per card, SM-2 spaced repetition) plus a session log. Read this file fully before any study session. Do not re-derive the system from scratch each session — it is defined here.

Mirrors the system in `../arabic-studies/` (same SM-2 algorithm, same file-map shape), adapted for knowledge content instead of vocab/grammar.

## The 7 sciences

Every card and inbox entry is tagged with a `science` field, one of:

1. **Aqeedah & The Foundations of The Religion**
2. **Fiqh & Its Principles**
3. **Hadith & Its Sciences**
4. **Sciences of Language & Logic**
5. **Seerah & History**
6. **Tafseer & The Sciences of The Qur'an**
7. **Adab & Usool al-Talab** — seeking-knowledge etiquette/methodology (how to study, intention, adab toward scholars). Doesn't fit the 6 traditional sciences but is a substantial body of material (`amar/Barnaamaj Usool al-Ilm/`), so it gets its own bucket rather than being forced into one of the 6.

This is an organizing tag on cards, not a folder structure — source files stay in their existing course folders (`amar/`, `ittqan/`). When extracting from a new source, map its course to a science:

| Course folder | Science |
|---|---|
| `amar/Barnaamaj Usool al-Ilm/*` | Adab & Usool al-Talab |
| `amar/Precision in Knowledge/.../Aqeedah & The Foundations of The Religion/` | Aqeedah & The Foundations of The Religion |
| `amar/Precision in Knowledge/.../Fiqh & Its Principles/` | Fiqh & Its Principles |
| `amar/Precision in Knowledge/.../Hadith & Its Sciences/` | Hadith & Its Sciences |
| `amar/Precision in Knowledge/.../Sciences of Language & Logic/` | Sciences of Language & Logic |
| `amar/Precision in Knowledge/.../Seerah & History/` | Seerah & History |
| `amar/Precision in Knowledge/.../Tafseer & The Sciences of The Qur'an/` | Tafseer & The Sciences of The Qur'an |
| `amar/Firaq/` (sects) | Aqeedah & The Foundations of The Religion |
| `amar/Arabic/` | Sciences of Language & Logic |
| `ittqan/FA 401 - Fardhu Ain/` | Fiqh & Its Principles |
| `ittqan/TJ 201 - Tajweed/`, `ittqan/UQ 301-305/` | Tafseer & The Sciences of The Qur'an |

DASHBOARD.md breaks down counts by science (in addition to by course). When quizzing, the user can filter by science (e.g. "quiz me on Fiqh only") the same way they'd filter by due date.

## Session start checklist (do this every time, in order)

1. Read `PROGRESS.md` for current state (counts, due items, last session date).
2. Read `cards.json` to find due cards (where `due <= today`).
3. Report to user: how many cards due, which courses/topics they belong to, any pending items in `inbox.md`.
4. Ask which quiz mode for this session: MCQ, short-answer, or mixed (alternating/random per card). Default to mixed if user has no preference.
5. Run the quiz if user wants to study, or process new source docs if user added any.

## File map

- `PROGRESS.md` — snapshot dashboard (session state: due counts, last session date). Update at end of every session.
- `DASHBOARD.md` — breakdown dashboard: cards by course/topic, mastery leaderboard (weakest cards by ease). Regenerate after any session with a big extraction or quiz pass (not required every session).
- `cards.json` — SRS question cards, array of objects (schema below).
- `inbox.md` — candidate questions extracted from source docs, awaiting user approval before becoming cards.
- `sessions/log.md` — one line per session: date, what was reviewed, what was added.
- `amar/` — source material: course notes (`.md`, already transcribed) and raw audio (`.mp3`, not yet transcribed/processed).
- `ittqan/` — source material: PDFs (Tajweed, Fardhu Ain, Quran sciences). **Not yet extracted** — queued for a future pass. Treat any PDF in here as unprocessed until `PROGRESS.md` says otherwise.
- `zad/` — empty. No source material yet.

## Card schema (`cards.json`)

One card = one fact/concept. Each card carries both a short-answer question and an MCQ version of the same question, so either quiz mode can draw on the same SRS state.

```json
{
  "id": "unique-slug",
  "science": "Adab & Usool al-Talab",
  "course": "amar/Barnaamaj Usool al-Ilm/1. Introduction to the Programme",
  "topic": "Sihhat al-Tasawwur",
  "question": "What are the two components knowledge is made of, according to this lesson?",
  "answer": "Hifz (memorisation) and fahm (understanding/comprehension).",
  "mcqOptions": [
    "Hifz and fahm",
    "Riwayah and dirayah",
    "Ta'sil and tatbiq",
    "Qiyas and istinbat"
  ],
  "mcqCorrectIndex": 0,
  "source": "amar/Barnaamaj Usool al-Ilm/1. Introduction to the Programme/1. Sihhat al-Tasawwur - The Foundation of Grounded Knowledge.md",
  "created": "2026-12-06",
  "interval": 0,
  "repetitions": 0,
  "ease": 2.5,
  "due": "2026-12-06",
  "lastReviewed": null
}
```

New cards start: `interval: 0`, `repetitions: 0`, `ease: 2.5`, `due: today`.

`mcqOptions` always has exactly 4 entries (1 correct + 3 distractors). Distractors must be plausible — drawn from other real terms/concepts in the same course or a related one, not nonsense options. Shuffle option order per presentation so the correct answer isn't always in the same slot; `mcqCorrectIndex` always points at the correct one.

## Quiz modes

Ask once per session which mode to use (see checklist step 4):

- **MCQ**: show `question` + the 4 `mcqOptions` (shuffled). User answers with the letter/number. Reveal correct answer + `answer` text for context either way.
- **Short-answer**: show `question` only, free-typed answer, no options shown. Compare against `answer` — accept paraphrases that capture the same meaning; don't require verbatim wording, but names/terms (Arabic terms, book titles, scholar names) must be substantively right.
- **Mixed**: pick MCQ or short-answer per card (random, or alternating) — both modes draw on the same card and the same SRS state.

## SRS algorithm (SM-2, simplified grading)

Same algorithm as `../arabic-studies/CLAUDE.md`. After showing the correct answer, always ask the user to self-grade recall via buttons — never let MCQ correctness alone silently set the grade, since someone can guess an MCQ right without real recall:

- **Again** (forgot / wrong) → quality 0
- **Hard** (recalled with real effort, or guessed correctly on MCQ without real recall) → quality 3
- **Good** (recalled correctly, normal effort) → quality 4
- **Easy** (instant recall) → quality 5

For MCQ mode specifically: if the user picks the wrong option, that's an automatic **Again** regardless of what they self-report. If they pick the right option, still ask them to self-grade (Hard/Good/Easy) rather than assuming Good — a lucky guess should cap at Hard.

Apply:

- If quality < 3 (Again): `repetitions = 0`, `interval = 1`, `ease = max(1.3, ease - 0.2)`.
- Else:
  - `repetitions += 1`
  - New interval:
    - `repetitions == 1` → `interval = 1`
    - `repetitions == 2` → `interval = 6`
    - `repetitions > 2` → `interval = round(interval * ease)`
  - Update ease: `ease = ease + (0.1 - (5 - quality) * (0.08 + (5 - quality) * 0.02))`, floor at 1.3.
- Set `lastReviewed = today`, `due = today + interval days`.

Write updated card back to `cards.json` immediately after each grade (don't batch at session end — a crash shouldn't lose progress).

## Adding new questions from source docs

When user adds a new file to `amar/`, `ittqan/`, or `zad/`, or asks to process existing unprocessed material:

1. Read/extract the source (markdown is ready to use; PDFs/audio need extraction first — audio in `amar/Firaq/` and others is not yet transcribed, flag that to the user rather than guessing content).
2. Identify discrete, testable facts/concepts — cross-check against existing `cards.json` to avoid duplicate questions on the same fact.
3. For each candidate: draft the `question`, `answer`, and 4 `mcqOptions` (1 correct + 3 real plausible distractors from the same or related material).
4. Append candidates to `inbox.md` with course, topic, question, answer, mcq options, source filename.
5. Tell user what was found. Do NOT auto-promote to `cards.json` — wait for user approval ("add these", "skip X").
6. On approval, move approved entries from `inbox.md` into `cards.json` with today's date as `created`/`due`, then clear them from `inbox.md`.

## Score tracking (`stats.json`)

Tracks accuracy and a study streak — separate from the per-card SRS state in `cards.json`.

```json
{
  "streak": { "current": 0, "longest": 0, "lastStudyDate": null },
  "overall": { "totalReviews": 0, "totalCorrect": 0, "accuracy": null },
  "sessions": [
    { "date": "2026-12-06", "reviewed": 12, "correct": 9, "accuracy": 0.75 }
  ]
}
```

**"Correct"** = self-graded Hard, Good, or Easy (quality ≥ 3). **"Wrong"** = Again (quality 0). In MCQ mode, an auto-Again from picking the wrong option counts as wrong even if the user never reaches a self-grade button.

During a session, keep a running tally of reviews/correct in memory (don't write to disk after every single card — that's what `cards.json`'s immediate-write already covers for recoverability). At end of session:

1. Append one entry to `sessions` with today's date, cards reviewed, cards correct, and `accuracy = correct / reviewed`.
2. Update `overall.totalReviews`/`totalCorrect`/`accuracy` by adding this session's numbers to the running totals.
3. Update `streak`:
   - If `lastStudyDate` was yesterday (relative to today): `current += 1`.
   - If `lastStudyDate` was today already (a second session same day): leave `current` unchanged, just merge the session stats.
   - If `lastStudyDate` was more than 1 day ago, or null: `current = 1` (streak reset/started).
   - `longest = max(longest, current)`.
   - Set `lastStudyDate = today`.

If a session reviews 0 cards (pure extraction/admin session, no quizzing), don't touch `stats.json` at all — streak and accuracy only reflect actual quiz activity.

## Manual add

User can say "add a question about X" anytime — skip inbox, go straight into `cards.json`.

## Gate rule: ask before testing

Before quizzing/drilling any card, don't assume a topic is fair game just because it's in the bank. If the user hasn't actually studied/watched that lesson yet, skip testing it and move to something they confirm they've covered. Applies every session.

## End of session

1. Update `PROGRESS.md`: due counts, last session date, cards reviewed count, cards added count.
2. Update `stats.json` per the rules above (skip if no cards were quizzed this session).
3. Append one line to `sessions/log.md`.
3. If this becomes a git repo with a remote (it currently is not — unlike `../arabic-studies/` which is its own repo), ask the user whether they want progress committed/pushed before ending.
