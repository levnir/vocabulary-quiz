# DOCUMENTATION

The full record of the project: how it works, each decision with its reason and the
options set aside, the results of checks, and ideas for later. Newest entry first. A later
change adds a new entry; the old entry gets a short note that points to it.

---

## 2026-12-19 — One en→he question for each English answer

- **Change:** a card with several English answers gives one en→he question for each of
  them, with that answer alone as the prompt. The he→en question does not change: it
  asks for all English answers, one field each. In list 05 the merged card
  `to invent, to make up` now gives 3 questions:

  | Direction | Prompt | Fields |
  |---|---|---|
  | en→he | `to invent` | one: להמציא |
  | en→he | `to make up` | one: להמציא |
  | he→en | להמציא | two: `to invent`, `to make up`, any order |

  List 05 has 51 questions (26 en→he + 25 he→en); before, 50.
- **Reason (user):** the child saw "to make up" only next to "to invent", so one known
  word gave away the other. The real test can ask either word alone.
- **he→en is not split:** its prompt is the same Hebrew for each English answer, so two
  he→en questions would be one question twice.
- Set aside:
  - one he→en question for each Hebrew meaning (e.g. מצב alone and תנאים alone for
    `condition`). Reason (user): the quiz practises the English words;
  - option B: keep two cards in the data, and merge the he→en question in the code. The
    data would match the teacher's list exactly, but the code and the format rule change more.
- **Defaults (confirmed by the user):**
  1. The prompt shows the answer as stored, with its bracket hint (`promptParts()`). It
     splits only outside hints, with the same regex as `answerParts()`, so both give the
     same number of parts.
  2. Any two questions of a card are at least 5 apart. `spacedShuffle()` now checks each
     question against the previous question of its card; before, only against the first.
  3. The counter and the score count each question ("Question N of 51").
  4. No change to `vocabulary.js` or the word lists.
- **Scope:** in lists 01–05, only this card has `,` or `/` in `en` (grep), so lists 01–04
  do not change.
- **Shuffle estimate** (calculation, not a measurement): 51 questions; 27 pairs must be at
  least 5 apart (24 cards × 1 pair, 1 card × 3 pairs). One pair is closer than 5 with
  p = 2·(50+49+48+47)/(51·50) = 388/2550 ≈ 0.152, so λ ≈ 27 × 0.152 ≈ 4.1, and
  e^−4.1 ≈ 1.6% of random orders meet the rule. All 2000 tries fail with odds ≈ e^−33.
- **Limit:** in a list of n < 5 cards the distance is n. That distance can always be met
  while no card has more than 2 English answers; else the best order found is used.
- Check: `node --check` on the inline script: OK. Browser test by the user: OK (2026-12-19).

---

## 2026-12-18 — how-to-push.txt restored, with an optional step

- **Change:** `how-to-push.txt` is back to its original text (push `vocabulary.js` only),
  plus an optional note at the end: `git add word-lists` uploads the archive copy too.
- **Reason (user):** the file's goal is to upload new vocabulary to the online app, and
  the app reads only `vocabulary.js`. The earlier edit (commit `9e7b5b6`) had made
  `git add vocabulary.js word-lists` the main step and mixed in the archive. That edit
  was not in the plan shown to the user.
- The archive copy in `word-lists/` is written by Claude when a list is prepared
  together (rule in `CLAUDE.md`).

---

## 2026-12-18 — Result: browser test and the real test

- Browser test by the user of all of today's changes (commits `9e7b5b6` … `4bd3372`): OK.
- The child practised with list 05 (apologize – upset) and passed the real test.
- This closes the open browser checks noted in the entries below.

---

## 2026-12-18 — Paste blocked in the answer fields

- **Decision:** the answer fields ignore paste (Ctrl+V, the context menu, a long press on
  a tablet: all fire the `paste` event) and drag-and-drop (`drop`).
- **Reason:** while the answer is revealed, the child could select it with the mouse,
  copy it and paste it, which skips typing it from memory.
- Typing, autocorrect and the keyboard's own suggestions are not affected.
- Check: `node --check` on the inline script: OK. Browser test: by the user.

---

## 2026-12-18 — "I don't know", and the reveal hides on the first keystroke

- **Observation (user):** when the child does not know a word, he types nonsense three
  times to get the answer. Nonsense had no cost: the reveal ended the question, and the
  answer could be copied letter by letter.
- **Decision 1:** a "🤷 I don't know" button, under "Check!", quieter in style. It shows
  until the reveal or a correct answer, also after 1 or 2 misses. It counts the same as 3
  misses: all hearts black, a miss, the streak reset. No keyboard shortcut.
- **Decision 2:** the revealed answer stays visible with no time limit, until the
  child's first keystroke in a field (the `input` event, so a programmatic focus does not
  count; that key is typed as usual). The message then becomes "✏️ Now type it from
  memory". A wrong or unchanged try after the reveal shows the answer again, free.
  Wrong text stays selected, so the first keystroke replaces it.
- Set aside:
  - a missed word comes back later in the round: the user found it frustrating, and it
    makes the round long;
  - the answer hides after 3 seconds: the child would race the clock;
  - a "Hide and type" button: one more step on every reveal;
  - a list of missed words, with "Practise these", on the result screen: not wanted;
  - gradual hints (`t_ c_______`): nonsense still gets the letters.
- **Open:** the child can select the revealed answer with the mouse, copy it and paste
  it. Blocking paste in the fields is not decided (see `CLAUDE.md`). (Decided: see
  "Paste blocked" above.)
- Check: `node --check` on the inline script: OK. Browser test: by the user.

---

## 2026-12-18 — A wrong answer stays for correction

- **Change:** after a miss, a wrong field keeps its text, selected, and stays red until
  the child edits it. Before, every version since 2026-03-07 cleared a wrong field after
  700 ms, so a small fix (`convince` → `to convince`, a typo) meant retyping everything.
- **Why selected, not the cursor at the end:** with selection, typing replaces the word,
  so the worst case equals the old behaviour (retype); Home, an arrow key or a click
  fixes it instead. With the cursor at the end, a wrong word must first be deleted.
  Only an append fix (`encourag` → `encourage`) costs one more key (End).
- **An unchanged answer is not an attempt:** "Change your answer first", no heart lost
  (`lastChecked` holds the normalized answer of the last wrong check). This replaces the
  700 ms lock of the entry below (bug 10). A held-down Enter counts once (`e.repeat`).
- **Enter**, added while coding, to keep the old flow with two wrong fields: Enter moves
  to the next field that still needs work (empty, or red and not edited), with its text
  selected; when no other field needs work, Enter checks. Without this, Enter after
  fixing field 1 would check at once, with field 2 still wrong, and cost a heart.
- **Source fix:** the niqqud regex had been written into `index.html` as raw combining
  marks (the editing tool turned `\u` escapes into characters). The code points were
  right (checked), but the line now uses ASCII `\u` escapes, so it is readable and safe
  from editors that normalize Unicode.
- Check: `node --check` on the inline script: OK. Browser test: by the user.

---

## 2026-12-18 — Git email line removed from CLAUDE.md

- **Change:** the line "Git user: `levnir` / <email>" was removed from `CLAUDE.md`.
- **Reason:** git reads name and email from `.git/config` of this repo, so the line had no
  function, and a copy can go stale. `CLAUDE.md` became public with commit `9e7b5b6`.
- The privacy gain is small: every commit carries the author email. Real privacy for later
  commits would need GitHub's "Keep my email addresses private" and its `noreply` address
  in `.git/config` (not done).

---

## 2026-12-18 — Niqqud: shown, not typed

- **Change:** card "hunger" in list 05 now stores רעב with niqqud (U+05E8 U+05B8 U+05E2
  U+05B8 U+05D1), at the user's request.
- **Reason:** without niqqud, the he→en prompt reads as "hungry" (ra'ev) as easily as
  "hunger" (ra'av).
- **Rule:** the prompt and the reveal show the niqqud; `normalize()` removes it from both
  sides (`HEBREW_NIQQUD`: U+0591–U+05C7 without maqaf U+05BE, paseq U+05C0, sof pasuq
  U+05C3, U+05C6). The child need not type niqqud, and an answer with niqqud is right too.
- **Why the code change was needed:** with the data change alone, the en→he question could
  never be answered (a normal keyboard types no niqqud), and the quiz would get stuck, as
  with bug 1 of the entry below.
- This keeps the "only the teacher's list counts" principle: niqqud is pronunciation, not
  another word.
- Check: `node --check` on the inline script and on `vocabulary.js`: OK. Browser test: by the user.

---

## 2026-12-18 — Word list 05, new answer rules, folder layout

### Folder layout
- **Decision:** source material moves out of the root into `word-lists/`. Each list is
  named `NN-first-last.txt` (`01-be-fall.txt` … `05-apologize-upset.txt`); source
  documents go to `word-lists/sources/`.
- **Reason:** the lists would pile up in the root. The name gives the order and the word range.
- `vocabulary.js` stays in the root: `index.html` loads it by that path
  (`<script src="vocabulary.js">`), and `how-to-push.txt` names it.
- Set aside: `word-lists/` with the old names (`vocabulary1.txt` …).

### Sources not in git
- **Decision:** `word-lists/sources/` is in `.gitignore`. `Irregular Verbs V1, V2.pdf` and
  `VocabularyExtractPrompt.txt` were taken out of git with `git rm --cached`; they stay on disk.
- **Reason:** GitHub Pages would publish a saved web page as a live page (with its scripts),
  and the documents belong to others (school, Quizlet).
- The old commits still hold the PDF and the prompt. No history rewrite was made (it would
  need a force push).
- Cost: other machines and cloud sessions get the word lists, not the sources.
- Set aside: keep the two tracked files and ignore only new ones.

### Word list 05 (`05-apologize-upset.txt`)
- Source: a saved Quizlet page, "8th Grade Stream A : Fact or Fiction in History p.42
  WORKBOOK" (26 cards, "apologize" … "upset").
- Extraction: Python `html.parser`, page read as text only. Cards are the `TermText` spans
  inside `SetPageTermsList-term` elements (`lang-en`, then `lang-iw`); this gives each card
  once, in page order. The Hebrew was copied from the page by script, never retyped.
- Edits (decisions 3 and 4 below): 9 cards got "to"; "invent" and "make up" merged.
  Result: 25 cards, 50 questions. (Now 51: see "One en→he question for each English
  answer", 2026-12-19.)

### Principle: only the teacher's list counts
The quiz tests the teacher's list, not general vocabulary. A correct translation that is
not in the list is wrong (e.g. "very" for מאוד, where the list says "extremely").
Formatting does not count: case, extra spaces, `.,!?'"`, bracket hints (and niqqud:
see the niqqud entry above).

### Decision 1 — several answers in one value (`"מצב, תנאים"`, `"was/were"`)
- **Decision (A2):** `,` or `/` separates answers. The child must give **all** of them, one
  input field per answer, in any order. A right field stays green; a wrong one clears.
- **Reason:** the child must practise every meaning. A field per answer shows how many
  answers are expected. The verb screen already worked this way.
- Set aside:
  - "one answer is enough": the child could always type the easier word;
  - one field with a separator (A1): the child must remember the separator;
  - keep one meaning in the data: loses a meaning of the teacher's list;
  - slash with exact typing (list 02 used it, see below): no sign of how many answers.
- Older lists follow the rule too: "to be" asks for `was` and `were` in two fields.

### Decision 2 — "(n)" / "(v)" markers
- **Decision:** text in brackets is a hint shown in the prompt, not part of the answer.
  Hints are removed before the split on `,` `/`.
- **Reason:** in en→he the marker tells which meaning to translate (`lie (n)` → שקר, not
  לשקר); in he→en the Hebrew already says it.
- Set aside: remove the markers from the data (the en→he prompt becomes ambiguous).

### Decision 3 — two cards with the same Hebrew (`invent`, `make up` → להמציא)
- **Decision:** merge into one card, `{ en: "to invent, to make up", he: "להמציא" }`.
- **Reason:** with decision 1, the child must recall both English words; no text outside
  the teacher's list is needed.
- Set aside: a Hebrew hint per card (text not in the list); accept either word (the child
  could always type the same one).
- (Extended: the en→he side now asks each English word alone. See "One en→he question
  for each English answer", 2026-12-19.)

### Decision 4 — verbs with "to"
- **Decision:** every verb is stored with "to" in front, and the child must type it.
  `"apologize"` alone is wrong.
- **Reason:** the user's rule: a verb must be preceded by "to". The earlier lists did the same.
- Set aside: an optional "to"; the teacher's text unchanged.

### Bugs fixed in `index.html`
1. A Hebrew answer with a comma could never be correct, and the quiz got stuck: after the
   reveal the same check failed again, and "Next" appears only after a correct answer. The
   typed answer went through `normalize()` (comma removed), the stored `q.he` only through
   `trim()`.
2. Several `past` forms (`"learnt, learned"`) accepted only both forms together.
3. Hebrew answers with `"` or `'` never matched (same cause as 1).
4. An empty answer cost a heart. Now it shows "Fill in all the fields"; Enter in an empty
   field moves to the next empty field. (Extended: see "A wrong answer stays for
   correction" above.)
5. The two directions of a card could come back to back, so the second showed the answer.
   Expected adjacent pairs with 25 cards: 25 × 49/1225 = 1 per quiz (calculation, not a
   measurement). Now random orders are tried until each pair is at least 5 apart
   (`MIN_PAIR_DISTANCE`); about 2% of random orders meet this for 25 cards (Poisson
   estimate), and 2000 tries are made (`SHUFFLE_TRIES`), else the best order found is used.
   (Extended to 3 questions of a card: see the 2026-12-19 entry.)
6. The README listed a virtual Hebrew keyboard; only its CSS existed. Claim and CSS removed.
7. `TOTAL_Q = 20` and the start text "Question 1 of 20" were unused. Removed.
8. The reveal message went through `innerHTML`. Now it is built from text nodes.
9. Found while reading the code for this change: Enter on the result screen ran
   `nextQuestion()` again, which replayed the result sounds and confetti. Now Enter is
   ignored there.
10. Found the same way: a second Enter within the 700 ms that a wrong answer stays on show
    checked the same answer again and cost a second heart. Now checks wait for the clear.
    (Replaced: see "A wrong answer stays for correction" above.)

### History found in git (for reference)
- 2026-03-07: "to be" and "to become" both had להיות; "to become" became להפוך להיות
  (commit `1d0059b`).
- 2026-04-14: list 02 was pushed with `"לעוף, לטוס"` and `"לגדול, לצמוח"` (commit
  `cec3d6d`) and changed to slashes the same day (commit `af2227a`), probably because of
  bug 1. `word-lists/02-feed-let.txt` keeps the commas; with the new rules both forms work.

### Checks
- `node --check` on `vocabulary.js` and on the inline script of `index.html`: OK.
- Functional test in the browser: by the user (open).

### Ideas for later
- Keep the Quizlet extractor as a project tool (e.g. `tools/extract-quizlet.py`), built to
  the CLI rules (help, exit codes, progress). The session's version was a scratch script.
