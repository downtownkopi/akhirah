# Arabic Studies Dashboard

Generated: 2026-11-23. Regenerate counts whenever `vocab/cards.json` or `grammar/*.md` change significantly (end of a big extraction/quiz session). This is a derived view — `PROGRESS.md` stays the authoritative session-state file; this page is the breakdown.

## Overall

| Metric | Value |
|---|---|
| Total vocab cards | 1000 |
| Due today (2026-11-23) | 1000 |
| Cards ever reviewed | 66 |
| Cards never reviewed (fresh) | 934 |
| Grammar topics tracked (all 8 trackers) | 121 |
| Grammar topics mastered | 0 |
| Accuracy (all-time) | — (`stats.json` just added, no sessions logged under it yet) |
| Study streak | 0 days |

## Vocab by source category

| Category | Cards | Due |
|---|---|---|
| Hiwar wal Pertuturan (Conversation) | 135 | 135 |
| Oral Interviews (incl. legacy `andalus/hiwar`) | 189 | 189 |
| Kosa Kata (Vocabulary) | 118 | 118 |
| Nahu (Grammar) | 117 | 117 |
| Insya (Writing) | 111 | 111 |
| Qiraah wal Kitabah (Reading) | 69 | 69 |
| Sarf (Morphology) | 68 | 68 |
| Quran Arabic | 46 | 46 |
| Kefahaman (Comprehension) | 42 | 42 |
| Exams and Mock Papers | 33 | 33 |
| Literature (Adab wal Balaghah) | 31 | 31 |
| Misc and Notes | 24 | 24 |
| Dialect and Culture | 17 | 17 |

(Oral Interviews row merges the old `andalus/hiwar/` source path with the new `andalus/Oral Interviews/` folder — same underlying content.)

## Grammar mastery by tracker

| Tracker | Total topics | New | Learning | Review | Mastered |
|---|---|---|---|---|---|
| Nahu (syntax) | 44 | 44 (100%) | 0 | 0 | 0 |
| Sarf (morphology) | 26 | 26 (100%) | 0 | 0 | 0 |
| Balagha (rhetoric) | 14 | 14 (100%) | 0 | 0 | 0 |
| Arud (prosody) | 10 | 10 (100%) | 0 | 0 | 0 |
| Qawafi (rhyme) | 3 | 3 (100%) | 0 | 0 | 0 |
| Insha' (composition) | 11 | 11 (100%) | 0 | 0 | 0 |
| Khatt & Imla' (orthography) | 8 | 8 (100%) | 0 | 0 | 0 |
| Tarikh al-Adab (lit. history) | 5 | 5 (100%) | 0 | 0 | 0 |

Arud and Qawafi have trackers but **no source material** anywhere in `andalus/` — nothing to extract until you add some.

Every topic is still `new` — the Nov 23 extraction pass added 35 rows across 6 trackers in bulk, and the gate rule means none get drilled until you confirm you've actually covered them. The one topic drilled so far (`الظرف` — adverbial of time/place) was graded Wrong and stayed at `new`.

## Trouble-spot leaderboard (weakest reviewed cards)

Ranked by ease factor (lower = graded Again more / struggled more). Only the 66 cards that have been reviewed at least once appear here — the other 934 are untested, not "weak."

| Word | Meaning | Ease | Repetitions |
|---|---|---|---|
| مُؤَهِّلَات | qualifications (not experience — خِبْرَة) | 1.9 | 0 |
| مُدَّة | period, duration | 1.9 | 0 |
| تَحَدٍّ | challenge | 1.9 | 0 |
| عَمَل جَمَاعِي | teamwork | 2.1 | 1 |
| قِيَادَة | leadership | 2.1 | 1 |
| مُبْدِع | creative | 2.1 | 0 |
| مَسْؤُول | responsible | 2.1 | 0 |
| مُنَظَّم | organised | 2.1 | 0 |
| مِهْنَة | profession (vs وَظِيفَة) | 2.1 | 1 |
| تَطَوُّر | growth, development | 2.1 | 0 |
| طُمُوح | ambition | 2.1 | 0 |
| مَوْقِع | website | 2.1 | 0 |
| بِيئَة الْعَمَل | work environment | 2.1 | 0 |
| جَوْدَة | quality | 2.1 | 0 |

These 14 are the top recurring trouble spots from the round-1/round-2 quiz passes (pre-extraction). Worth prioritizing in the next quiz session before tackling the 934 fresh cards.

## Category → drill-type coverage

15 drill types exist in `CLAUDE.md`: vocab quiz, i'rab drill, sentence-building, word-order rearrangement, cloze, verb conjugation table, error-spotting, reading comprehension Q&A, full-sentence i'rab parse, root-derivation, tashkeel dictation, number-noun agreement, rhetorical device spotting, paragraph translation, meter scansion, rhyme analysis, literary era matching. (16 counting the original i'rab drill separately from its full-sentence extension.)

| Category/tracker | Applicable drills |
|---|---|
| Hiwar wal Pertuturan (Conversation) | vocab quiz, sentence-building, cloze, paragraph translation |
| Oral Interviews | vocab quiz, sentence-building, paragraph translation |
| Kosa Kata (Vocabulary) | vocab quiz, sentence-building, cloze |
| Qiraah wal Kitabah (Reading) | reading comprehension Q&A, cloze, vocab quiz, paragraph translation |
| Kefahaman (Comprehension) | reading comprehension Q&A, cloze, vocab quiz |
| Insya (Writing) | sentence-building, paragraph translation, error-spotting, cloze, vocab quiz |
| Quran Arabic | vocab quiz, tashkeel dictation, reading comprehension, rhetorical device spotting |
| Literature (Adab wal Balaghah) | rhetorical device spotting, literary era matching, vocab quiz, paragraph translation |
| Dialect and Culture | vocab quiz, reading comprehension, paragraph translation |
| Misc and Notes | vocab quiz, tashkeel dictation |
| Exams and Mock Papers | cross-cutting — source for any drill above, not a separate drill type |
| **Nahu (Grammar)** | i'rab drill, full-sentence i'rab parse, word-order rearrangement, error-spotting, number-noun agreement, sentence-building, vocab quiz |
| **Sarf (Morphology)** | verb conjugation table, root-derivation, tashkeel dictation, error-spotting, vocab quiz |
| **Balagha** | rhetorical device spotting |
| **Insha'** | sentence-building, error-spotting |
| **Khatt & Imla'** | tashkeel dictation, cloze |
| **Arud** | meter scansion — **blocked, no source material** |
| **Qawafi** | rhyme analysis — **blocked, no source material** |
| **Tarikh al-Adab** | literary era matching |

## Next action

1000 due cards is too much for one sitting. Suggested order: (1) clear the 14-card trouble-spot leaderboard above, (2) quiz by category in digestible batches (e.g. start with Nahu's 117 or Sarf's 68 since those anchor grammar), (3) work through the rest. Confirm learned-status per the gate rule before drilling any grammar topic.
