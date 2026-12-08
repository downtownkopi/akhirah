# Arabic Studies — Agent Instructions

This folder is a self-contained Arabic learning system: vocab SRS bank, Nahu/Sarf grammar tracker, and session log. Read this file fully before any study session. Do not re-derive the system from scratch each session — it is defined here.

## Session start checklist (do this every time, in order)

1. Read `PROGRESS.md` for current state (counts, due items, last session date).
2. Read `vocab/cards.json` to find due cards (where `due <= today`).
3. Read `grammar/nahu.md` and `grammar/sarf.md` for topics due for review.
4. Report to user: how many vocab cards due, which grammar topics due, any pending items in `vocab/inbox.md`.
5. Run the quiz (see below) if user wants to study, or process new source docs if user added any.

## File map

- `PROGRESS.md` — snapshot dashboard (session state: due counts, last session date). Update at end of every session.
- `DASHBOARD.md` — breakdown dashboard: vocab by source category, grammar mastery % per tracker, trouble-spot leaderboard (weakest reviewed cards by ease). Regenerate after any session with a big extraction or quiz pass (not required every session — `PROGRESS.md` is the lightweight one updated every time).
- `vocab/cards.json` — SRS vocab cards, array of objects (schema below).
- `vocab/inbox.md` — vocab/phrases extracted from source docs, awaiting user approval before becoming cards.
- `grammar/nahu.md` — Nahu (syntax) topic checklist with mastery status.
- `grammar/sarf.md` — Sarf (morphology) topic checklist with mastery status.
- `grammar/balagha.md` — Balagha (rhetoric: ma'ani, bayan, badi') topic checklist.
- `grammar/arud.md` — Arud (prosody: poetic meters) topic checklist.
- `grammar/qawafi.md` — Qawafi (rhyme) topic checklist.
- `grammar/insha.md` — Insha' (composition: performative/non-performative speech) topic checklist.
- `grammar/khat-imla.md` — Khatt & Imla' (orthography) topic checklist.
- `grammar/tarikh-adab.md` — Tarikh al-Adab (literary history, by era) topic checklist.
- `sessions/log.md` — one line per session: date, what was reviewed, what was added.
- `sources/` — place for raw source docs (PDFs, texts) not yet processed. `andalus/` holds existing study materials (interview transcripts etc) — treat as extraction source too.

## Vocab card schema (`vocab/cards.json`)

```json
{
  "id": "unique-slug",
  "word": "كَلِمَة",
  "meaning": "word",
  "root": "ك ل م",
  "pos": "noun",
  "example": "هذه كلمة جديدة.",
  "source": "andalus/hiwar/Who I Am.pdf",
  "created": "2026-11-15",
  "interval": 0,
  "repetitions": 0,
  "ease": 2.5,
  "due": "2026-11-15",
  "lastReviewed": null
}
```

New cards start: `interval: 0`, `repetitions: 0`, `ease: 2.5`, `due: today`.

`word` field MUST carry full tashkeel (diacritics) on every card, no exceptions. Add tashkeel to `example` sentences too when creating new cards.

## Vocab quiz modes

Ask once per session which mode to use for the vocab quiz: MCQ, free-type (short-answer), or mixed (pick per card, random or alternating). Default to mixed if the user has no preference.

- **Free-type (short-answer)**: as before — meaning/production answers stay free-typed by the user, checked against `meaning`/`word` (with tashkeel, see below).
- **MCQ**: show the prompt (Arabic word for recognition direction, or English meaning for production direction) plus 4 options (1 correct + 3 distractors). Build distractors from other real cards in `cards.json` — prefer cards in the same `pos` or `source` category, or ones that were past trouble spots (low ease), so distractors are plausible rather than obviously wrong. Shuffle option order per presentation; don't always put the correct one first. For production-direction MCQ, each Arabic option must carry correct tashkeel (including the distractors) so the question isn't trivially solved by skeleton-matching.
- **Mixed**: pick MCQ or free-type per card; both draw on the same card and the same SRS state — no separate tracking.

In MCQ mode, a right pick doesn't auto-grant Good — see the self-grading note below.

## SRS algorithm (SM-2, simplified grading)

Only the grading step uses clickable buttons: always present Again/Hard/Good/Easy as a button choice, never ask the user to type the grade. This applies in both free-type and MCQ mode — MCQ mode still ends with a self-grade button press, not an automatic grade from correctness alone (a lucky guess should cap at Hard, same rule as `../islamic-studies/CLAUDE.md`). If the user picks the wrong MCQ option, that's an automatic Again regardless of self-report.

For verb cards, grade damir (person/gender/number) precision strictly. A verb card's `meaning` field must state the exact person it encodes (e.g. "he graduated", not bare "to graduate"/"graduated") so recall is checked against the real conjugated form, not just the root sense. If the user gives the right root meaning but wrong/missing person, that is not full credit — cap at Hard. (In MCQ mode this still applies: if the wrong-person option is a distractor and the user picks the right-person one, that's a clean correct pick — self-grade as normal.)

Quiz each card in both directions, alternating or mixed:
- **Recognition**: show Arabic (with tashkeel), user gives English meaning (free-type) or picks it from 4 options (MCQ).
- **Production**: show English meaning, user gives Arabic (free-type) or picks the correctly-voweled Arabic form from 4 options (MCQ). In free-type mode, the user's Arabic answer must include correct tashkeel — check it, not just consonant skeleton; missing/wrong tashkeel downgrades the grade (treat as Hard at best, even if consonants right). MCQ mode checks this by making the distractors share the same consonant skeleton with wrong/missing tashkeel where possible.

After quizzing a card, ask user to self-grade recall as one of:

- **Again** (forgot / wrong) → quality 0
- **Hard** (recalled with real effort) → quality 3
- **Good** (recalled correctly, normal effort) → quality 4
- **Easy** (instant recall) → quality 5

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

Write updated card back to `vocab/cards.json` immediately after each grade (don't batch at session end — a crash shouldn't lose progress).

## Score tracking (`stats.json`)

Tracks accuracy and a study streak — separate from the per-card SRS state in `vocab/cards.json` and the checklist state in `grammar/*.md`.

```json
{
  "streak": { "current": 0, "longest": 0, "lastStudyDate": null },
  "overall": { "totalReviews": 0, "totalCorrect": 0, "accuracy": null },
  "sessions": [
    { "date": "2026-12-06", "reviewed": 12, "correct": 9, "accuracy": 0.75 }
  ]
}
```

**"Correct"** = self-graded Hard, Good, or Easy (quality ≥ 3), for vocab cards AND grammar/drill reviews (Correct/Partially correct both count as correct for this tracker — only a flat Wrong/Again counts against it). **"Wrong"** = Again / Wrong (quality 0). In MCQ mode, an auto-Again from picking the wrong option counts as wrong even without a self-grade button press.

During a session, keep a running tally of reviews/correct in memory. At end of session:

1. Append one entry to `sessions` with today's date, cards/drills reviewed, correct count, and `accuracy = correct / reviewed`.
2. Update `overall.totalReviews`/`totalCorrect`/`accuracy` by adding this session's numbers to the running totals.
3. Update `streak`:
   - If `lastStudyDate` was yesterday: `current += 1`.
   - If `lastStudyDate` is today already (second session same day): leave `current` unchanged, merge session stats.
   - If `lastStudyDate` was more than 1 day ago, or null: `current = 1`.
   - `longest = max(longest, current)`.
   - Set `lastStudyDate = today`.

If a session did pure extraction/admin work with no quizzing, don't touch `stats.json`.

## Grammar topic schema (`grammar/nahu.md`, `grammar/sarf.md`)

Markdown table per topic:

| Topic (ar) | Topic (en) | Status | Last reviewed | Next review | Notes |

Status values: `new` → `learning` → `review` → `mastered`. On review:
- Correct/confident → advance status one step (new→learning→review→mastered), set next review further out (learning: +3d, review: +14d, mastered: +60d).
- Wrong/shaky → drop back one step, next review in +1d.

Grammar is checklist-based, not full SRS — fewer, coarser items than vocab cards.

## Gate rule: ask before testing

Before quizzing/drilling ANY topic — vocab card or grammar topic, in any of the 8 trackers — first ask the user whether they've actually learned/covered it. Do not assume a topic is fair game just because it's listed. If not learned yet, skip testing it (leave status as `new`, no drill) and move to something they confirm they know. This applies every session, not just the first time a topic is seen.

## I'rab drill (nahu practice)

On request, run an i'rab-identification drill:
1. Pick a real sentence from a processed source doc (with full tashkeel).
2. Pick one word in it as the target.
3. Ask the user to state its i'rab: case (مرفوع/منصوب/مجرور/مجزوم), the grammatical role causing it (فاعل، مفعول به، مضاف إليه، اسم مجرور بحرف جر، etc.), and the visible sign (الحركة أو الحرف — damma/fatha/kasra/sukun, or a letter for cases like جمع مذكر سالم).
4. Compare to the correct analysis, explain any mismatch.
5. Grade via buttons (Correct / Partially correct / Wrong) and update the matching row in `grammar/nahu.md` (advance or drop status per the rules above).

## Sentence-building drill (insha' practice)

On request, run a sentence-construction drill:
1. Pick a target vocab card from `vocab/cards.json` (due card, or user-specified word). Optionally pair it with a grammar point currently in `learning`/`review` status (e.g. idafa, kana wa akhawatuha) to combine practice.
2. Give the user: the target word (meaning only, not the Arabic — production direction) and a constraint (e.g. "use it as مفعول به", "put it in a sentence with إضافة", "use the past tense", or no constraint for free construction).
3. User writes a full Arabic sentence with full tashkeel.
4. Check: word used correctly, correct tashkeel throughout (not just the target word), grammar constraint satisfied if given, sentence is actually grammatical.
5. Explain any mismatch (wrong case ending, missing tashkeel, constraint not met, word misused).
6. Grade via buttons (Correct / Partially correct / Wrong). This does NOT update the vocab card's SRS fields (different skill than recall) — if the drill was tied to a grammar point, update that row in the matching tracker per the advance/drop rules in "Grammar topic schema".

## Word-order rearrangement drill

On request:
1. Take a real sentence from a processed source doc (full tashkeel), or build one from due vocab cards.
2. Shuffle its words into random order, present the shuffled list to the user.
3. User reorders them into a grammatical sentence (must get i'rab-driven word order right, e.g. verb-subject-object, idafa adjacency, adjective-after-noun).
4. Compare to the correct order (more than one order may be valid — accept any grammatical rearrangement, not just the source original).
5. Grade via buttons (Correct / Partially correct / Wrong). If tied to a specific nahu topic (e.g. idafa, na't), update that row in `grammar/nahu.md` per the advance/drop rules.

## Cloze (fill-in-the-blank) drill

On request:
1. Take a real sentence from a processed source doc (full tashkeel).
2. Blank out one word — prefer a word that is a due vocab card, or illustrates a grammar point in review.
3. Show the sentence with the blank (and English meaning of the missing word as a hint, optional).
4. User supplies the missing word with correct tashkeel, fitting the grammatical slot (case ending matters, not just the right word).
5. Grade via buttons (Correct / Partially correct / Wrong). Wrong tashkeel on an otherwise-right word caps at Partially correct. Update the vocab card's SRS fields only if the blank was a vocab-recall check; update the grammar tracker row if it was testing a grammar point.

## Verb conjugation table drill

On request:
1. Pick a verb root + wazn/pattern from a due or recently-covered Sarf topic (e.g. فَعَلَ-يَفْعُلُ, or an augmented form).
2. Ask user to conjugate it across a specified set of persons (e.g. هو/هي/أنتَ/أنتِ/أنا/نحن) in a specified tense (madhi/mudari'/amr), full tashkeel.
3. Compare each form against the correct tasrif table.
4. Grade via buttons (Correct / Partially correct / Wrong) — partial credit if most persons right but 1-2 wrong. Update the matching row in `grammar/sarf.md` per the advance/drop rules.

## Error-spotting drill

On request:
1. Take a real sentence from a processed source doc, introduce one deliberate grammatical error (wrong case ending, wrong gender/number agreement, wrong tense, misplaced idafa, etc.) — or for review of a known trouble spot, recreate the user's past mistake.
2. Present the altered sentence, ask user to identify what's wrong and correct it.
3. Compare to the actual error and correct form; accept if user correctly identifies AND fixes it.
4. Grade via buttons (Correct / Partially correct / Wrong) — found but didn't fix (or vice versa) caps at Partially correct. Update the matching grammar tracker row if tied to a specific topic.

## Reading comprehension Q&A drill

On request:
1. Pick a short passage from a processed Qiraah/Kefahaman source doc (full tashkeel, as in the original).
2. Present the passage, then ask 2-4 comprehension questions in Arabic (factual recall, not inference-heavy unless the user is advanced).
3. User answers in Arabic (full tashkeel) or English per their preference that session — ask once per session which they want.
4. Grade via buttons (Correct / Partially correct / Wrong) per question. This is comprehension practice, not SRS-tracked — no card/tracker update unless user explicitly ties it to a vocab word or grammar point mid-drill.

## Full-sentence i'rab parse drill

Extension of the single-word i'rab drill (see above) for when the user wants deeper practice:
1. Pick a real sentence from a processed source doc (full tashkeel).
2. Ask the user to give the i'rab (case, grammatical role, visible sign) for EVERY word in the sentence, not just one target word.
3. Go word by word, compare each to the correct analysis, explain mismatches immediately rather than batching at the end.
4. Grade the sentence overall via buttons (Correct / Partially correct / Wrong) based on how many words were right. Update `grammar/nahu.md` per the advance/drop rules for any topics the sentence exercised.

## Root-derivation drill

On request:
1. Pick a triliteral root (from a due Sarf topic, or a root already seen in vocab cards).
2. Ask the user to derive a specified form from it (e.g. المصدر, اسم الفاعل, اسم المفعول, اسم الزمان/المكان, اسم الآلة, اسم التفضيل) with full tashkeel.
3. Compare against the correct derived form for that root's wazn class.
4. Grade via buttons (Correct / Partially correct / Wrong). Update the matching row in `grammar/sarf.md` per the advance/drop rules.

## Tashkeel dictation drill

On request:
1. Pick a word (vocab card or word from a source sentence), strip its diacritics.
2. Show the bare consonant skeleton, ask user to add full tashkeel from memory.
3. Compare to the correct diacritics letter-by-letter.
4. Grade via buttons (Correct / Partially correct / Wrong) — one wrong mark caps at Partially correct. Update the matching row in `grammar/khat-imla.md` per the advance/drop rules.

## Number-noun agreement drill

On request:
1. Pick a number (1-100 range, vary across drills) and a noun (from due vocab cards where possible).
2. Ask user to combine them correctly: reverse gender agreement for 3-10, singular accusative counted noun for 11-99, correct case/gender for 1-2.
3. Compare to the correct construction, full tashkeel.
4. Grade via buttons (Correct / Partially correct / Wrong). Update `العدد والمعدود` row in `grammar/nahu.md` per the advance/drop rules — this is a flagged persistent trouble spot, so expect to run this one often.

## Rhetorical device spotting drill

On request:
1. Pick a sentence or proverb from a processed source doc (Literature/Balagha material, or any sentence with a clear device).
2. Ask user to name the balagha device used (تشبيه، استعارة، كناية، مجاز، جناس، طباق، مقابلة، سجع، etc.) and briefly explain why.
3. Compare to the correct device and reasoning.
4. Grade via buttons (Correct / Partially correct / Wrong) — named the device but reasoning off caps at Partially correct. Update the matching row in `grammar/balagha.md` per the advance/drop rules.

## Paragraph translation drill

On request:
1. Pick a short passage (3-5 sentences) from a processed source doc (Qiraah/Kefahaman/Hiwar material).
2. Ask user to translate the whole passage (Arabic→English, or English→Arabic with full tashkeel if going the other way — ask which direction before starting).
3. Compare against a reference translation, checking meaning and connector/flow words (و، لكن، لأن، ثم), not just isolated vocab.
4. Grade via buttons (Correct / Partially correct / Wrong) for the passage overall. Comprehension-level practice, not SRS-tracked — no card/tracker update unless a specific vocab word or grammar point is called out mid-drill.

## Meter scansion drill (arud practice)

On request:
1. Pick a line of poetry from a processed source doc (full tashkeel).
2. Ask user to mark its تقطيع (scansion: break into متحرك/ساكن syllable units) and name the بحر (meter).
3. Compare to the correct scansion and meter name.
4. Grade via buttons (Correct / Partially correct / Wrong). Update the matching row in `grammar/arud.md` per the advance/drop rules.
Blocked until a poetry source exists in `andalus/` — no Arud material processed yet.

## Rhyme analysis drill (qawafi practice)

On request:
1. Pick 2+ consecutive lines of poetry from a processed source doc ending in rhyme.
2. Ask user to identify the قافية (rhyme letter/pattern) and classify its type.
3. Compare to the correct analysis.
4. Grade via buttons (Correct / Partially correct / Wrong). Update the matching row in `grammar/qawafi.md` per the advance/drop rules.
Blocked until a poetry source exists in `andalus/` — no Qawafi material processed yet.

## Literary era/text matching drill (tarikh al-adab practice)

On request:
1. Pick an excerpt from a processed Literature/Adab source doc (proverb, hikam, khutbah, classical text).
2. Ask user to identify which era it belongs to (الجاهلي، صدر الإسلام، الأموي، العباسي، الحديث) and justify from style/content cues.
3. Compare to the correct era and reasoning.
4. Grade via buttons (Correct / Partially correct / Wrong). Update the matching row in `grammar/tarikh-adab.md` per the advance/drop rules.

## Adding new vocab/grammar from source docs

When user adds a new file to `sources/` or `andalus/`:
1. Read/extract text (PDF or text).
2. Identify unfamiliar vocab (cross-check against existing `vocab/cards.json` words to avoid duplicates) and any Nahu/Sarf patterns worth noting.
3. Append candidates to `vocab/inbox.md` with word, meaning, root, example sentence from source, source filename.
4. Tell user what was found. Do NOT auto-promote to `cards.json` — wait for user approval ("add these", "skip X").
5. On approval, move approved entries from `inbox.md` into `cards.json` with today's date as `created`/`due`, then clear them from `inbox.md`.

## Manual add

User can say "add word X" anytime — skip inbox, go straight into `cards.json`.

## End of session

1. Update `PROGRESS.md`: due counts, last session date, cards reviewed count, cards added count.
2. Update `stats.json` per the rules above (skip if no cards/drills were quizzed this session).
3. Append one line to `sessions/log.md`.
4. Commit and push to GitHub (`git add -A && git commit -m "..." && git push`). This repo backs a daily cloud reminder routine (`arabic-srs-daily-reminder`) that reads `vocab/cards.json` and `grammar/*.md` from GitHub, not from this local folder — if changes aren't pushed, the reminder reports stale due-counts. Always push before ending the session.
