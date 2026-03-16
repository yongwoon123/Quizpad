# Writing Question Banks

Question banks are plain markdown files. The app parses them when you paste the content into the text area and click **Parse & Load**.

---

## Structure

A question bank is a series of blocks separated by `---`. Each block is either a lesson header or a question.

**Lesson header** — groups the questions that follow under a label:
```
## Lesson 1: Networking Basics
```

**MCQ question:**
```
**Q1 [MCQ]** What is the purpose of the Network layer?

A) Physical transmission of bits
B) Logical addressing and routing
C) End-to-end flow control
D) Session management

→ **B**
*The Network layer handles IP addressing and routing between networks.*
```

**True/False question:**
```
**Q2 [T/F]** TCP guarantees delivery of packets.

→ **True**
*TCP uses acknowledgements and retransmission to ensure reliable delivery.*
```

---

## Rules

- Question numbers (`Q1`, `Q2`, …) just need to be unique — they don't have to be sequential across lessons
- MCQ questions need exactly four options: `A)` through `D)`
- The answer line is `→ **X**` where X is the correct letter (`A`–`D`) for MCQ, or `True`/`False` for T/F
- The explanation is a single italicised line immediately after the answer — keep it short
- All blocks (lesson headers and questions) must be separated by `---`

---

## Tips

- Keep explanations under ~200 characters so they display cleanly
- You can have as many lessons as you like — the summary screen breaks down your score by lesson
- Questions without a valid `[MCQ]` or `[T/F]` tag are silently skipped, so double-check the header format if a question isn't loading
- The app shuffles MCQ options on every load, so don't rely on option order in your explanations

---

## Full Example

```markdown
## Lesson 1: Networking Basics

---

**Q1 [MCQ]** Which protocol operates at the Transport layer?

A) IP
B) Ethernet
C) TCP
D) HTTP

→ **C**
*TCP operates at Layer 4 (Transport) — IP is Layer 3, Ethernet is Layer 2, HTTP is Layer 7.*

---

**Q2 [T/F]** A router operates at the Data Link layer.

→ **False**
*Routers operate at Layer 3 (Network). Switches and bridges operate at Layer 2 (Data Link).*

---
```
