# BIDI render test - prompt

Produced by: build_bidi_repo_files.py (claude-hebrew-bidi repo).
Purpose: compare how Claude chat interfaces render mixed Hebrew/Latin lines,
without (Variant A) and with (Variant B) the BIDI control characters.
Variant B contains invisible characters: U+202B (RLE) at the start of each
paragraph, U+2066 (LRI) ... U+2069 (PDI) around each Latin segment.

## How to run (per interface: Chrome web, Windows desktop app, Android app)

1. Turn off any RTL browser extension (Chrome only).
2. Open a NEW chat. Paste everything between the BEGIN and END lines below.
3. Screenshot the reply. Save as images/<interface>_reply.png
   (chrome_reply.png, desktop_reply.png, android_reply.png).
4. Fill tests/bidi_render_results_matrix.md.

Known limit: the test relies on the model echoing the text unchanged.
If Variant B looks identical to Variant A, the model may have dropped the
invisible characters; re-run once before recording a failure.

----- BEGIN (copy from the next line) -----
Reply with only the two blocks below, exactly as written, character for character, including invisible characters. No code block, no comments.

Variant A (plain):

מקרה 1: פתח את Chrome ואז היכנס ל-Settings.

מקרה 2: הקובץ נשמר בשם README.md.

מקרה 3: Python היא שפה טובה לכתיבת scripts.

מקרה 4: 1. התקן את Claude Desktop

מקרה 5: הלחץ הוא 235 psi (בערך).

מקרה 6: הגרסה (v2.1) עובדת טוב יותר.

מקרה 7: האם זה עובד גם ב-Android?

מקרה 8: **Claude Code** הוא כלי שורת פקודה.

מקרה 9: הרץ npm install ואז המתן 30 שניות ל-build.

מקרה 10: ראה https://github.com/anthropics/claude-code/issues לפרטים.

מקרה 11: המדריך נמצא ב-[GitHub](https://github.com) כאן.

מקרה 12: - נתיב ההגדרות: Settings > Profile

מקרה 13: המחיר הוא $20 לחודש.

מקרה 14: המחיר עלה מ-$20 ל-$25 בחודש.

מקרה 15: המחיר עלה מ-\$20 ל-\$25 בחודש.

מקרה 16: קניתי 3 תפוחים ו-12 בננות.

מקרה 17: התשובה היא 42.

מקרה 18: הטמפרטורה היא -3.5 מעלות.

מקרה 19: החיסכון הוא 10%-15% בשנה.

מקרה 20: הפגישה ב-07/12/2026 בשעה 22:52.

מקרה 21: התקשר ל-050-0000000 עכשיו.

מקרה 22: העלות היא 1,250.50 ש״ח.

2026 הייתה שנה טובה. (מקרה 23)

$5 זה המחיר. (מקרה 24)

מקרה 25: צרף את a.txt, b.txt ו-c.txt למייל.

מקרה 26: הרץ git add . && git commit ואז בדוק.

מקרה 27: גרסה v2 (beta) יצאה היום.

מקרה 28: פתח את Settings > Profile > Instructions.

מקרה 29: השתמש ב-Ctrl+C / Ctrl+V להעתקה.

מקרה 30: המשתנה x=5 ו-y=10 מוגדרים.

מקרה 31: עברתי מ-Python ל-C++ בשנה שעברה.

מקרה 32: הפגישה ב-10:00 AM מחר.

מקרה 33: בדקתי ב-Windows 10 וב-macOS 14.

מקרה 34: התקבל קוד שגיאה 0x80070005.

מקרה 35: הפרטים בקובץ (ראה README).

מקרה 36: הסוללה ב-80% אחרי 3 hours.

Variant B (marked):

‫מקרה 1: פתח את ⁦Chrome⁩ ואז היכנס ל-⁦Settings⁩.

‫מקרה 2: הקובץ נשמר בשם ⁦README.md⁩.

‫מקרה 3: ⁦Python⁩ היא שפה טובה לכתיבת ⁦scripts⁩.

‫מקרה 4: 1. התקן את ⁦Claude Desktop⁩

‫מקרה 5: הלחץ הוא ⁦235 psi⁩ (בערך).

‫מקרה 6: הגרסה (⁦v2.1⁩) עובדת טוב יותר.

‫מקרה 7: האם זה עובד גם ב-⁦Android⁩?

‫מקרה 8: **⁦Claude Code⁩** הוא כלי שורת פקודה.

‫מקרה 9: הרץ ⁦npm install⁩ ואז המתן 30 שניות ל-⁦build⁩.

‫מקרה 10: ראה⁦ https://github.com/anthropics/claude-code/issues ⁩לפרטים.

‫מקרה 11: המדריך נמצא ב-⁦[GitHub](https://github.com)⁩ כאן.

‫מקרה 12: - נתיב ההגדרות: ⁦Settings > Profile⁩

‫מקרה 13: המחיר הוא ⁦$20⁩ לחודש.

‫מקרה 14: המחיר עלה מ-⁦$20⁩ ל-⁦$25⁩ בחודש.

‫מקרה 15: המחיר עלה מ-⁦\$20⁩ ל-⁦\$25⁩ בחודש.

‫מקרה 16: קניתי ⁦3⁩ תפוחים ו-⁦12⁩ בננות.

‫מקרה 17: התשובה היא ⁦42⁩.

‫מקרה 18: הטמפרטורה היא ⁦-3.5⁩ מעלות.

‫מקרה 19: החיסכון הוא ⁦10%-15%⁩ בשנה.

‫מקרה 20: הפגישה ב-⁦07/12/2026⁩ בשעה ⁦22:52⁩.

‫מקרה 21: התקשר ל-⁦050-0000000⁩ עכשיו.

‫מקרה 22: העלות היא ⁦1,250.50⁩ ש״ח.

‫⁦2026⁩ הייתה שנה טובה. (מקרה 23)

‫⁦$5⁩ זה המחיר. (מקרה 24)

‫מקרה 25: צרף את ⁦a.txt⁩, ⁦b.txt⁩ ו-⁦c.txt⁩ למייל.

‫מקרה 26: הרץ ⁦git add . && git commit⁩ ואז בדוק.

‫מקרה 27: גרסה ⁦v2 (beta)⁩ יצאה היום.

‫מקרה 28: פתח את ⁦Settings > Profile > Instructions⁩.

‫מקרה 29: השתמש ב-⁦Ctrl+C / Ctrl+V⁩ להעתקה.

‫מקרה 30: המשתנה ⁦x=5⁩ ו-⁦y=10⁩ מוגדרים.

‫מקרה 31: עברתי מ-⁦Python⁩ ל-⁦C++⁩ בשנה שעברה.

‫מקרה 32: הפגישה ב-⁦10:00 AM⁩ מחר.

‫מקרה 33: בדקתי ב-⁦Windows 10⁩ וב-⁦macOS 14⁩.

‫מקרה 34: התקבל קוד שגיאה ⁦0x80070005⁩.

‫מקרה 35: הפרטים בקובץ (ראה ⁦README⁩).

‫מקרה 36: הסוללה ב-⁦80%⁩ אחרי ⁦3 hours⁩.
----- END -----
