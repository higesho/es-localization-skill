# es-localization — Spanish game localization patch skill

> A combined edition that covers all 13 languages, with any of them as the source or the target, is at [game-localization-skill](https://github.com/higesho/game-localization-skill). Overview of all editions: https://higesho.github.io/ja/skills/

A guide for building Spanish translation patches for English PC games, written as a Claude skill (`SKILL.md` plus reference files). It covers Spain Spanish (es-ES) and Latin American Spanish (es-419) equally, with notes on Mexican usage and Rioplatense voseo.

It is derived from [jp-localization-skill](https://github.com/higesho/jp-localization-skill), which collects the techniques, decisions and pitfalls from localizing about 100 English PC games into Japanese, from DOS/DOSBox titles to native Windows games and newer engines (Unity, Unreal, Infinity Engine EE, Electron and others). The engine-level parts (finding text, injection, test harnesses, release checks) carry over directly. Encoding, fonts, layout and grammar have been rewritten for Spanish: accented letters, ñ and the opening marks ¿ ¡, 20–30% text expansion, gender/number agreement, al/del and "el hacha" in runtime-assembled text, es-ES/es-419 differences, and address forms (tú/usted, vosotros/ustedes, vos).

*Una guía (en inglés, con ejemplos en español) para crear parches de traducción al español, de España y de Latinoamérica, para juegos de PC en inglés.*

## Contents

| File | What it covers |
|---|---|
| `es-localization/SKILL.md` | Rules and the overall workflow |
| `references/investigation.md` | Identifying executable formats and engines, finding text and fonts, DOSBox build differences, SteamStub, editions, copy protection |
| `references/injection.md` | Injection methods in order of preference, choosing a proxy DLL, string relocation, rebuilding resources, engine-specific runtime hooks, movie subtitles |
| `references/encoding-fonts.md` | Spanish character set and code pages (CP437, CP850, cp1252), adding glyphs to game fonts, what the game's own text code breaks, text expansion and layout, line breaking, numbers |
| `references/translation.md` | Extract → parallel LLM translation → merge → normalization pipeline, es-ES vs es-419, register, grammar of assembled text, strings that must not be translated, LLM pitfalls, check scripts, transcription |
| `references/review.md` | Bilingual review after translation: line-by-line comparison, character sheets and glossary errors, agreement, inverted-mark and variant checks, what not to apply |
| `references/spanish-notes.md` | Sourced facts: es-ES/es-419 differences, voseo, RAE/ASALE rules, Microsoft/Netflix style rules, game and D&D terms, CLDR formats, code pages, keyboards |
| `references/testing.md` | Background input injection, screen capture, drawn-text logs and automatic comparison, common traps, cleanup |
| `references/release.md` | Pre-release checklist, package contents, handling bug reports, recurrence-prevention table |
| `references/title-index.md` | Index of cases by engine and technique |
| `source-notes/es-as-source.md` | Notes for translating games *from* Spanish into other languages |

(`references/` means `es-localization/references/`.)

## Usage

- **Claude Code**: put the `es-localization` folder in `~/.claude/skills/` or in a project's `.claude/skills/`. Claude loads it for requests such as "translate this game into Spanish".
- **Claude apps (claude.ai etc.)**: zip the `es-localization` folder and add it with the skill upload feature.
- It also works as a plain manual for people.

## Notes

- The cases cited in the references come from Japanese localization work. The engine techniques transfer, but always verify on the actual game and edition.
- The Spanish guidance follows how the language is actually used in each market (games, platforms, books, the academies), not corporate house styles; differences are recorded in `spanish-notes.md`.
- Respect each game's EULA and copyright when making and distributing patches. Do not ship the original program or data, and use only fonts whose license allows it. Be especially careful with games that have online features.
- Respect the licenses of existing community translations; use them for reference only unless you have permission.
- Script and folder names (`extract.py`, `win.py`, `_es/` etc.) are working names from the original projects. This repository contains no tools.

## License

[CC0 1.0 Universal](LICENSE): free to use, modify and redistribute.
