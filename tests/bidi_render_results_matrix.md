# BIDI render test - results matrix

Produced by: build_bidi_repo_files.py (claude-hebrew-bidi repo).
Fill one cell per case x interface x variant, after running bidi_render_test_prompt.md.
Symbols: ✓ = reads in correct order; ✗ = words/punctuation out of order; ~ = minor glitch (describe below); - = not tested.
A = plain text (no control characters). B = RLE + LRI/PDI method.
Interfaces: Chrome = claude.ai in Chrome, extensions off; Desktop = Claude app for Windows; Android = Claude app for Android.

Tested on: (date) | Desktop app version: ( ) | Android app version: ( ) | Chrome version: ( )

| Case | Description | Chrome A | Chrome B | Desktop A | Desktop B | Android A | Android B |
|---|---|---|---|---|---|---|---|
| T01 | Latin word mid-sentence |   |   |   |   |   |   |
| T02 | Sentence ends with Latin + punctuation |   |   |   |   |   |   |
| T03 | Line starts with a Latin word |   |   |   |   |   |   |
| T04 | Numbered list item |   |   |   |   |   |   |
| T05 | Number with Latin unit, parentheses |   |   |   |   |   |   |
| T06 | Version in parentheses |   |   |   |   |   |   |
| T07 | Question ending with Latin |   |   |   |   |   |   |
| T08 | Bold Latin at line start |   |   |   |   |   |   |
| T09 | Two Latin terms with a number between |   |   |   |   |   |   |
| T10 | Bare URL (link must stay clickable) |   |   |   |   |   |   |
| T11 | Markdown link |   |   |   |   |   |   |
| T12 | Bullet with Latin and colon |   |   |   |   |   |   |

## Notes on ~ / ✗ cells

- 
