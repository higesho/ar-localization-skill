# ar-localization — Arabic game localization patch skill

> A combined edition that covers all 15 languages, with any of them as the source or the target, is at [game-localization-skill](https://github.com/higesho/game-localization-skill). Overview of all editions: https://higesho.github.io/ja/skills/

A guide for building Arabic (Modern Standard Arabic) translation patches for PC games, mostly from English, written as a Claude skill (`SKILL.md` plus reference files).

It comes from [jp-localization-skill](https://github.com/higesho/jp-localization-skill), which collects the techniques, decisions and pitfalls from localizing about 250 English PC games into Japanese, from DOS/DOSBox titles to native Windows games and newer engines (Unity, Unreal, Infinity Engine EE, Electron and others). The engine-level parts (finding text, injection, test harnesses, release checks) carry over directly. The Arabic parts were written for this edition:

- **Script:** contextual shaping and lam-alef ligatures, and pre-shaped presentation forms for engines that draw glyph by glyph.
- **Layout:** wrapping in logical order before reversing each line, digits and Latin names inside right-to-left text, right alignment and mirroring.
- **Encodings:** cp1256, CP864, CP720 and ISO-8859-6.
- **Grammar:** the gender and number of "you", the six CLDR plural categories, and number-noun agreement.
- **Religion:** keeping Islamic vocabulary out of the fictional faiths of fantasy games.

*دليل لإعداد ملفات تعريب ألعاب الحاسوب إلى العربية الفصحى (النص بالإنجليزية والأمثلة بالعربية).*

## Contents

| Path | What it covers |
|---|---|
| `ar-localization/SKILL.md` | Step 0, rules, overall workflow, which files to read at each stage |
| `references/core/investigation.md` | Identifying executable formats and engines, finding text and fonts, DOSBox build differences, SteamStub, editions, copy protection |
| `references/core/injection.md` | Injection methods in order of preference, proxy DLLs, string relocation, rebuilding resources, runtime hooks, movie subtitles |
| `references/core/encoding-fonts.md` | Encodings, glyph supply, fonts, metrics, line breaking, expansion; section 11: right-to-left scripts and contextual shaping |
| `references/core/translation.md` | Extract → parallel LLM translation → merge pipeline, runtime-assembled text, strings that must not be translated, LLM pitfalls, religious vocabulary in the target culture |
| `references/core/review.md` | Bilingual review after translation |
| `references/core/testing.md` | Background input injection, screen capture, drawn-text logs, cleanup |
| `references/core/release.md` | Pre-release checklist, package contents, bug reports |
| `references/core/title-index.md` | Index of cases by engine and technique |
| `references/source/en.md` | English as the source language |
| `references/target/ar/guide.md` | Arabic as the target, in 10 fixed sections: scope and variants, encoding, fonts, layout, register and voice (with fictional faiths), runtime-assembled text, terms, review lints, drawn-text checks, release additions |
| `references/target/ar/notes.md` | Sourced facts behind the guide (Unicode, UAX #9, W3C alreq, CLDR, code page tables, platform and game strings, style guides), with a source table |

(`references/` means `ar-localization/references/`.)

`source-notes/ar-as-source.md` (outside the skill folder) covers the reverse direction: what to know when a game written in Arabic is the source of a translation.

## Translation policy

- **Real usage first.** Arabic is written the way Arabic games, platforms, books and players write it. Corporate style guides (Microsoft, Netflix) are recorded as house style; where they differ from real usage, both are given.
- **No neutral rewording by default.** Characters keep their gender and voice. Lines that address or describe the player are written once per gender where the game knows it.
- **Fictional faiths.**
  - Fictional gods are إله / آلهة, never الله.
  - Islamic set phrases and ritual words are not used for fictional religions.
  - The content itself is translated without cuts, and the readme and download page carry a short content notice.
- **Unconfirmed facts are marked.** Facts that could not be confirmed are marked as such. Have a native speaker read a patch before you publish it.

## Usage

- **Claude Code**: put the `ar-localization` folder in `~/.claude/skills/` or in a project's `.claude/skills/`. Claude loads it for requests such as "translate this game into Arabic".
- **Claude apps (claude.ai etc.)**: zip the `ar-localization` folder and add it with the skill upload feature.
- It also works as a plain manual for people.

## License

CC0 1.0 (public domain). See `LICENSE`.
