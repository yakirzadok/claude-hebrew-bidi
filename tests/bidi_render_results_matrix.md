# BIDI render test - results matrix

Produced by: manual fill after running tests/bidi_render_test_prompt.md (template from build_bidi_repo_files.py; re-running the script overwrites this file).
Symbols: ✓ = reads in correct order, right-aligned; ✗ = left-aligned, words/punctuation out of order; ~ = minor glitch (see notes); blank = not tested yet.
A = plain text (no control characters). B = RLE + LRI/PDI method.
Run 2 = each line starts with a Hebrew label ("מקרה N:") - the normal case for a Hebrew reply.
Run 1 = each line starts with a Latin label ("T01") - stands for Hebrew lines whose first word is English, a number+unit, a product name or a path.

Web = claude.ai in the Claude desktop app's built-in browser (Chromium), 2026-12-07. Echo verified: the reply kept all 12 RLE and every LRI/PDI pair.
Desktop = Claude app for Windows (chat UI). Android = Claude app for Android.

| Case | Description | Web A run2 | Web B run2 | Web A run1 | Web B run1 | Desktop A | Desktop B | Android A | Android B |
|---|---|---|---|---|---|---|---|---|---|
| T01 (מקרה 1) | Latin word mid-sentence | ✓ | ✓ | ✗ | ✓ |   |   |   |   |
| T02 (מקרה 2) | Sentence ends with Latin + punctuation | ✓ | ✓ | ✗ | ✓ |   |   |   |   |
| T03 (מקרה 3) | Line starts with a Latin word | ✓ | ✓ | ✗ | ✓ |   |   |   |   |
| T04 (מקרה 4) | Numbered list item | ✓ | ✓ | ✗ | ✓ |   |   |   |   |
| T05 (מקרה 5) | Number with Latin unit, parentheses | ✓ | ✓ | ✗ | ✓ |   |   |   |   |
| T06 (מקרה 6) | Version in parentheses | ✓ | ✓ | ✗ | ✓ |   |   |   |   |
| T07 (מקרה 7) | Question ending with Latin | ✓ | ✓ | ✗ | ✓ |   |   |   |   |
| T08 (מקרה 8) | Bold Latin at line start | ✓ | ✓ | ✗ | ✓ |   |   |   |   |
| T09 (מקרה 9) | Two Latin terms with a number between | ✓ | ✓ | ✗ | ✓ |   |   |   |   |
| T10 (מקרה 10) | Bare URL (link must stay clickable) | ✓ | ✓ | ✗ | ✓ |   |   |   |   |
| T11 (מקרה 11) | Markdown link | ✓ | ✓ | ✗ | ✓ |   |   |   |   |
| T12 (מקרה 12) | Bullet with Latin and colon | ✓ | ✓ | ✗ | ✓ |   |   |   |   |

Screenshots: images/web_run2_hebrew_first_variant_A.jpg, images/web_run2_hebrew_first_variant_B.jpg, images/web_run1_latin_first_variant_A.jpg, images/web_run1_latin_first_variant_B.jpg

## Findings (web)

- Run 2: plain and marked render identically and correctly. The web client already sets paragraph direction from the first strong character.
- Run 1: when a line's first strong character is Latin, plain text becomes an LTR paragraph (left-aligned, Hebrew runs and punctuation out of order). RLE fixes all 12.
- LRI/PDI made no visible difference in these 12 cases in the web client.
