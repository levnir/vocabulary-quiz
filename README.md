# English–Hebrew Vocabulary Quiz

A fun, browser-based quiz app for practising English–Hebrew vocabulary from a teacher's word list.

## Features

- Bidirectional translation: English → Hebrew and Hebrew → English; a word with several English answers gets an English → Hebrew question for each of them; the questions of a word come at least 5 questions apart
- Irregular verb support: asks for both the infinitive and the past tense
- Words with several meanings: one field per meaning, all required, in any order
- Only the teacher's translations count as correct
- 3 attempts per question (with hearts); a wrong answer stays in its field, selected, so the child can fix it or retype it; an empty or unchanged answer costs no attempt; the correct answer is revealed after 3 wrong attempts or with the "I don't know" button, shown until the child starts typing, and must then be typed from memory
- Score tracking: correct/wrong counters, current streak, and best streak
- Letter grade at the end (A+ through F)
- Sound effects and confetti animations
- No installation required — just open `index.html` in any browser

## How to update the word list

Edit `vocabulary.js` before each exam, and keep a copy of the list in `word-lists/`. Each entry follows one of these formats:

```js
{ en: "hello", he: "שלום" }                    // regular word
{ en: "to run", past: "ran", he: "לרוץ" }      // irregular verb
{ en: "condition", he: "מצב, תנאים" }          // several answers ("," or "/"): all required
{ en: "lie (n)", he: "שקר" }                    // text in brackets is a hint, not part of the answer
```

Verbs are written with "to" (`"to apologize"`). Hebrew may carry niqqud: the quiz shows it, but it need not be typed.

## Live demo

[https://levnir.github.io/vocabulary-quiz/](https://levnir.github.io/vocabulary-quiz/)

## Files

| File | Description |
|------|-------------|
| `index.html` | The quiz app |
| `vocabulary.js` | The active word list — edit this before each exam |
| `word-lists/` | All word lists, one file per quiz, in the same format (`01-be-fall.txt`, …, `05-apologize-upset.txt`) |
| `DOCUMENTATION.md` | Record of design decisions and checks |
| `how-to-push.txt` | How to push an update to GitHub |
