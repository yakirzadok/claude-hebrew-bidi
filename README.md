# claude-hebrew-bidi

Readable mixed Hebrew/English replies in Claude, with no browser extension. Because the fix is in the text itself, it is meant to work in the web app, the desktop app and the mobile apps. Tested so far: web (see Results).

## The problem

When Claude answers in Hebrew (or Arabic, Persian) and the answer contains English words, file names, numbers with units or URLs, the chat interface often displays the line out of order: English words jump to the wrong side, punctuation lands at the wrong end. Pure-Hebrew lines are usually fine; mixed lines break. Technical conversations are almost always mixed.

This is widely reported (see the anthropics/claude-code issue tracker: Hebrew/RTL BiDi reports for the desktop app, claude.ai, VS Code and the terminal).

## Existing fixes, and the gap

Most fixes are browser extensions that set `dir="rtl"` on claude.ai. They work only in a desktop browser. They do not run in the Claude desktop app or in the iOS/Android apps.

## The method

Fix the text, not the page. Claude adds three invisible Unicode controls to its own output, so any interface that implements the Unicode Bidirectional Algorithm renders it in order:

| Control | Code point | Where |
|---|---|---|
| RLE (Right-to-Left Embedding) | U+202B | first character of every Hebrew paragraph, before any Markdown marker |
| LRI (Left-to-Right Isolate) | U+2066 | before each Latin segment inside Hebrew text |
| PDI (Pop Directional Isolate) | U+2069 | after that Latin segment |

Bare URLs get a space inside the isolate (`LRI space URL space PDI`) so the control characters do not become part of the auto-detected link.

Unlike approaches that move every English term onto its own line, this keeps the sentence on one line.

## Results so far

Web (claude.ai, 2026-12-07), 12 cases, details in [tests/bidi_render_results_matrix.md](tests/bidi_render_results_matrix.md):

- A Hebrew line that starts with a Hebrew word already renders correctly without any control characters: the client takes paragraph direction from the first strong character.
- A Hebrew line whose first word is English, a number with a unit, a product name or a path becomes a left-to-right paragraph: left-aligned, with Hebrew runs and punctuation out of order. RLE fixed all 12 such lines. In technical replies this is common.
- LRI/PDI made no visible difference in these 12 cases on the web. They are kept as a safeguard for clients with weaker BiDi handling until the desktop and mobile results are in.

## Before / after

Web, lines whose first word is Latin - without (left) and with RLE (right):

| Without | With |
|---|---|
| ![Without](images/web_run1_latin_first_variant_A.jpg) | ![With](images/web_run1_latin_first_variant_B.jpg) |

Windows desktop app and Android app: pending. Full case-by-case results: [tests/bidi_render_results_matrix.md](tests/bidi_render_results_matrix.md). Reproduce with [tests/bidi_render_test_prompt.md](tests/bidi_render_test_prompt.md).

## Install

Option 1 - Skill: add [SKILL.md](SKILL.md) as a skill in Claude.

Option 2 - Instructions: paste this into Settings > Profile ("Instructions for Claude"):

```text
BIDI (when replying in Hebrew):
- Every Hebrew paragraph starts with U+202B (RLE), before any Markdown marker.
- Wrap each Latin segment inside Hebrew text with U+2066 (LRI) ... U+2069 (PDI).
- Bare URL inside Hebrew: U+2066, space, URL, space, U+2069.
- Use only these three controls; never U+202E or U+202C.
```

## Limitations

- The model must actually emit the controls. Compliance is not guaranteed; a missed paragraph renders the old way.
- Copying text from a reply copies the invisible characters too. Anything meant to be copied (commands, paths) should be in a code block, which Claude writes without controls.
- If Anthropic fixes RTL rendering in the interfaces, this becomes unnecessary (and remains harmless).
- Not tested with screen readers or in-page search.

## License

MIT - see [LICENSE](LICENSE).
