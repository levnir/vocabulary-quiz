# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview
A single-page browser app for English–Hebrew vocabulary exam preparation, for the user's child. No build step — open `index.html` directly in a browser or serve via GitHub Pages. Decisions with their reasons, and the results of checks, are in `DOCUMENTATION.md`.

## File structure
| File | Purpose |
|------|---------|
| `index.html` | The quiz app: vanilla JS, no dependencies except Google Fonts |
| `vocabulary.js` | The active word list — **edit this before each exam**. Stays in the root: `index.html` loads it by this path |
| `word-lists/NN-first-last.txt` | One file per quiz, numbered in order, named by its first and last word (e.g. `05-apologize-upset.txt`) |
| `word-lists/sources/` | Source documents: PDF, saved Quizlet pages. **Not in git** (`.gitignore`) |
| `README.md` | Project description shown on GitHub |
| `DOCUMENTATION.md` | Dated record: decisions with reasons, checks, ideas for later |
| `how-to-push.txt` | Plain-language guide for pushing to GitHub |

## GitHub
- Repository: `https://github.com/levnir/vocabulary-quiz`
- Live URL: `https://levnir.github.io/vocabulary-quiz/`
- Branch: `main`
- Git is initialized in this folder — push directly from here

## Word list format (`vocabulary.js` and `word-lists/*.txt`)
```js
{ en: "to run", past: "ran", he: "לרוץ" },       // irregular verb
{ en: "condition", he: "מצב, תנאים" },            // several answers: all required
{ en: "lie (n)", he: "שקר" },                       // hint in brackets
{ en: "to invent, to make up", he: "להמציא" },     // two cards with the same Hebrew, merged
```
- **Only the teacher's translations count.** Never add synonyms or other translations that are not in the list.
- **A verb is stored with "to" in front** (`"to apologize"`), even if the teacher's list has none. The child must type the "to".
- `,` or `/` separates several answers. The child must give **all** of them, one per field, in any order.
- Text in brackets is a hint in the prompt, not part of the answer.
- Two cards with the same Hebrew merge into one card.
- `past` is only for irregular verbs.

## How the quiz works
- Each card gives one en→he question for each English answer, with that answer alone as the prompt, and one he→en question that asks for all English answers. Several Hebrew answers do not split the he→en question. All questions of a card are at least 5 questions apart. List 05: 51 questions.
- One input field per answer; for he→en irregular verbs, also the past tense.
- 3 attempts per question. After a miss, the wrong text stays in its field, selected, and red until edited. An empty or unchanged answer costs no attempt. After 3 misses, or the "🤷 I don't know" button (counts the same), the answer is revealed. It shows until the child's first keystroke, and the child must then type it from memory to proceed. Paste and drag-and-drop are blocked in the answer fields.
- Case, extra spaces, bracket hints, Hebrew niqqud and `.,!?'"` are ignored, on both the typed and the stored side. The prompt shows the stored text, niqqud included.

## Important rules
- **Stay within this folder.** Do not create, modify, or delete files outside `C:\Users\USER\Documents\apps\english-vocabulary-quiz` without asking first.
- A new quiz: write `word-lists/NN-first-last.txt`, put the same entries into `vocabulary.js`, then `git add vocabulary.js word-lists`, commit, and push.
- A saved Quizlet page: read it as text only, never open it. The cards are the `TermText` spans inside `SetPageTermsList-term` elements (`lang-en`, then `lang-iw`).

## Open work
- None.