# Quizpad

A zero-dependency, browser-based quiz app for exam prep. No install, no server, no framework.

**[Try it live](https://yongwoon123.github.io/quizpad)** — or clone and open `index.html` directly.

---

## How to Use

1. Open the app (live link above, or open `index.html` in any browser)
2. The sample question bank is pre-loaded — click **Parse & Load** to try it out
3. To use your own questions, replace the content in the text area and click **Parse & Load**
4. Choose **Start Full Session** or **Focus Weak Areas**, then start answering

Your progress is saved in `localStorage` automatically — no account needed.

---

## Question Banks

A sample question bank is included: `Sample-Questions.md` (7 questions across 2 topics).

To write your own, follow the format in `Writing-Questions.md`. The short version:

```
## Lesson 1: Topic Title

---

**Q1 [MCQ]** What does X mean?
A) First option
B) Second option
C) Third option
D) Fourth option
→ **B**
*Brief explanation of why B is correct.*

---

**Q2 [T/F]** X is always true.
→ **False**
*Brief explanation.*

---
```

Paste the entire markdown into the text area and click **Parse & Load**.

---

## Features

- MCQ and True/False question types
- Wrong answers automatically re-queued for a retry round within the same session
- **Focus Weak Areas** mode — filters to questions where you've historically got more wrong than right
- Per-question stats tracked across sessions (correct, wrong, streak)
- **Copy prompt for Claude** button after each answer — instantly builds a prompt to paste into Claude for a deeper explanation
- Reset all progress any time from the home screen

---

## No Build Step

Everything lives in `index.html`. Open it directly in any browser — no npm, no server, no dependencies.
