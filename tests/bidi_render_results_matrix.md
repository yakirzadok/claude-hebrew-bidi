# BIDI render test - results matrix

Produced by: manual fill after running tests/bidi_render_test_prompt.md (template from build_bidi_repo_files.py; re-running the script overwrites this file).
Symbols: ✓ = reads in correct order; ✗ = wrong order or wrong side; * = see notes; blank = not tested yet.
A = plain text (no control characters). B = RLE + LRI/PDI method.
Run 1 = each line starts with a Latin label ("T01"): stands for Hebrew lines whose first word is English, a number+unit, a product name or a path.
Run 2 = each line starts with a Hebrew label ("מקרה N:"): the normal case for a Hebrew reply.
Run 4 = punctuation and numbers next to Latin (cases 25-36), Hebrew labels.
Run 3 = dollar amounts and numbers (cases 13-24), Hebrew labels; cases 23-24 carry the label at the end so the line really starts with a number / $.
Web = claude.ai in the Claude desktop app's built-in browser (Chromium). Chrome = claude.ai in the user's Chrome. Both 2026-12-07.
Echo check (built-in browser, JavaScript): replies kept every RLE and LRI/PDI pair in runs 1-4.

## Cases 1-12

| Case | Description | Web A run1 | Web B run1 | Web A run2 | Web B run2 | Chrome A run2 | Chrome B run2 | Phone A run1 | Phone B run1 |
|---|---|---|---|---|---|---|---|---|---|
| T01 (מקרה 1) | Latin word mid-sentence | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓* |
| T02 (מקרה 2) | Sentence ends with Latin + punctuation | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓* |
| T03 (מקרה 3) | Latin word after the label | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓* |
| T04 (מקרה 4) | Numbered list item | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓* |
| T05 (מקרה 5) | Number with Latin unit, parentheses | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓* |
| T06 (מקרה 6) | Version in parentheses | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓* |
| T07 (מקרה 7) | Question ending with Latin | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓* |
| T08 (מקרה 8) | Bold Latin | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓* |
| T09 (מקרה 9) | Two Latin terms with a number between | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓* |
| T10 (מקרה 10) | Bare URL (link must stay clickable) | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓* |
| T11 (מקרה 11) | Markdown link | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓* |
| T12 (מקרה 12) | Bullet with Latin and colon | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓* |

## Cases 13-24 ($ and numbers), run 3

Visual order measured with JavaScript (character positions) in the built-in browser; Chrome screenshots match.

| Case | Description | Web/Chrome A | Web/Chrome B |
|---|---|---|---|
| T13 (מקרה 13) | Single dollar amount | ✓ | ✓ |
| T14 (מקרה 14) | Two dollar amounts in one line | ✓ | ✓ |
| T15 (מקרה 15) | Two escaped dollar amounts (\$) | ✓ | ✓ |
| T16 (מקרה 16) | Plain numbers mid-sentence | ✓ | ✓ |
| T17 (מקרה 17) | Number at sentence end + period | ✓ | ✓ |
| T18 (מקרה 18) | Negative decimal -3.5 | ✗ shows 3.5- | ✓ |
| T19 (מקרה 19) | Percent range 10%-15% | ✗ shows 15%-10% | ✓ |
| T20 (מקרה 20) | Date and time | ✓ | ✓ |
| T21 (מקרה 21) | Phone number | ✓ | ✓ |
| T22 (מקרה 22) | Thousands separator and decimals | ✓ | ✓ |
| T23 (מקרה 23) | Line starts with a number | ✓ | ✓ |
| T24 (מקרה 24) | Line starts with a dollar amount | ✓ | ✓ |

## Cases 25-36 (punctuation and numbers next to Latin), run 4

Web (built-in browser), visual order measured with JavaScript; screenshots images/web_run4_*.

| Case | Description | Web A | Web B |
|---|---|---|---|
| T25 (מקרה 25) | Commas between Latin items | ✗ list merged into one LTR run: b.txt read before a.txt | ✓ |
| T26 (מקרה 26) | Shell command with symbols | ✓ | ✓ |
| T27 (מקרה 27) | Latin with parentheses | ✓ | ✓ |
| T28 (מקרה 28) | Menu path with > at sentence end | ✓ | ✓ |
| T29 (מקרה 29) | Key combos with slash | ✓ | ✓ |
| T30 (מקרה 30) | Assignments with numbers | ✓ | ✓ |
| T31 (מקרה 31) | Two Latin terms joined by Hebrew | ✓ | ✓ |
| T32 (מקרה 32) | Time with AM | ✗ shows AM 10:00 | ✓ |
| T33 (מקרה 33) | Product names with versions | ✓ | ✓ |
| T34 (מקרה 34) | Hex error code at end | ✓ | ✓ |
| T35 (מקרה 35) | Latin inside parentheses at end | ✓ | ✓ |
| T36 (מקרה 36) | Number before Latin unit | ✗ shows hours 3 | ✓ |

Screenshots: images/web_run1_*, images/web_run2_*, images/chrome_run2_*, images/chrome_run3_*.

## Findings

- Web and Chrome set each paragraph's direction from its first strong character (dir="rtl" on Hebrew paragraphs). A Hebrew line that starts with a Hebrew word renders correctly without control characters (run 2).
- A line whose first strong character is Latin becomes left-to-right: left-aligned, Hebrew runs and punctuation out of order. RLE fixes it (run 1).
- LRI/PDI matter wherever neutral characters (comma, space, minus, %) sit between two Latin/number runs: without them a negative number shows 3.5-, a range shows 15%-10%, "10:00 AM" shows AM 10:00, "3 hours" shows hours 3, and a comma list of file names is merged into one left-to-right run. With LRI/PDI all render correctly (cases 18, 19, 25, 32, 36).
- Dollar amounts, including two in one line, were not turned into math, with or without the escape; the escape backslash is not shown.
- * Phone run 1 is the user's report of how my own reply rendered on the device he was using at 22:39 (Variant A broken on every line because each starts with the Latin "T"; Variant B correct). Not yet repeated with run 2 and run 3.
