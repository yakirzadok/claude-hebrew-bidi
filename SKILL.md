---
name: hebrew-bidi-chat
description: Use whenever a chat reply is in Hebrew (or another RTL language) and mixes in Latin words, numbers, URLs or paths, so mixed lines render in the right order on one line.
---

# RTL chat replies with mixed Latin text

Chat interfaces often render mixed RTL/LTR lines out of order. Mark direction with three invisible Unicode controls; keep both directions on the same line.

## Rules

1. Start every RTL-dominant paragraph with U+202B (RLE) as its very first character, before any Markdown marker (list number, bullet, heading, bold).
2. Wrap every Latin or numeric-with-Latin segment inside RTL text: U+2066 (LRI) ... U+2069 (PDI). Wrap only the segment, never the whole line.
3. Bare URL inside RTL text: U+2066, space, URL, space, U+2069 (a control char touching the URL becomes part of the link). For a Markdown link [label](url), put the controls outside the brackets.
4. Use only these three controls. Never U+202E (RLO) or U+202C (PDF).
