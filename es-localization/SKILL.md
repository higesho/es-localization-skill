---
name: es-localization
description: Step-by-step guide for building Spanish translation patches for English PC games ("traducción al español", "parche de traducción"), covering Spain Spanish (es-ES, castellano) and Latin American Spanish (es-419, español latinoamericano, including Mexican and Rioplatense usage) equally. Targets DOS/DOSBox games, native Windows games and newer engines (Unity, Unreal, Infinity Engine EE, Electron and others). Covers engine identification and choosing an injection method, accented-letter and ñ/¿/¡ encodings and fonts, text expansion and layout, Spanish grammar problems in runtime-assembled text (gender/number agreement, al/del, el agua/el hacha, plurals, y/e and o/u), tú/usted/vos/vosotros register, LLM-assisted parallel translation with glossaries and style sheets, bilingual review, test harnesses, pre-release checks and handling player bug reports. Use for requests such as "translate this game into Spanish", "make an es-ES/es-419 patch", "traducir un juego al español", "parche de traducción", "fix a bug in the Spanish patch".
---

# Spanish Game Localization Patch Skill

A guide for turning English PC games into Spanish with a patch. It was derived from a skill written after localizing about 100 games into Japanese: the engine-level techniques (finding text, injecting it, testing, releasing) carry over directly, while encoding, fonts, layout and grammar were rewritten for Spanish. Game titles in parentheses name the game where a technique or lesson came from; use them as leads when you meet a similar engine.

## Rules

1. **Never overwrite the game's files.** Removing the patch DLL or data must bring back the English game. Keep the translation outside the DLL where possible, as UTF-8 text the players can edit. If the game already has an override mechanism that needs no DLL, use it first.
2. **Never ship the original program or data.** Ship images as diffs (XOR etc.) restored at run time, or generate them at run time.
3. **Draw distributed glyphs and images only with freely licensed fonts** (SIL OFL and similar, e.g. Noto). Include the license text and credit it in the readme. Do not use commercial fonts bundled with the OS or office software.
4. **Do not translate strings the game compares or parses**: command words, keywords, resource IDs, strings used to build file names, save-folder names, cheat codes. Translate them only at draw time (references/translation.md, "Strings the game compares").
5. **Every menu item keeps a working hotkey.** Reassign keys from letters of the translated label, unique within each menu, and avoid Ñ and accented letters as keys (players on US keyboards cannot type them, and scancode-based games never see them). Before release, press every key of every menu in the real game, and finish character creation.
6. **Never print riddle answers outright.** Offer multiple choice with plausible decoys plus "type it yourself". Manual-lookup copy protection is the opposite: showing the answer is fine. If the shipped build already accepts any answer, nothing is needed; check the comparison first.
7. **Pick the variant deliberately.** Decide per project whether the output is es-ES, es-419 or both, keep variant columns in the glossary, and never mix variants or address forms inside one text (vosotros vs ustedes, tú vs vos). State the variant in the readme.
8. **Treat text expansion as a first-class problem.** Spanish running text is commonly 20–30% longer than English, short labels far more. Give the translator per-string limits, detect overflow automatically, and prefer relocating strings over truncating them.
9. **Do not disturb the person using the PC.** During tests do not bring the game to the foreground, move the real mouse or go fullscreen. Inject input in the background and capture the screen without taking focus (references/testing.md). If foreground input is unavoidable, ask first.
10. **Keep test code out of release builds.** Guard it with `#ifdef <PREFIX>_TEST` and build it only with `build.bat test`. Give every PE you ship a VERSIONINFO resource (author, project URL, language 0x0C0A for es-ES, 0x080A for es-MX or 0x580A for es-419). Test code and missing VERSIONINFO invite antivirus false positives.
11. **A proxy DLL forwards every export of the real system DLL** (winmm has 192). Generate the list from the real DLL; never hand-pick. A partial list breaks other system DLLs that import from it on users' machines.
12. **Write scripts containing backslashes with a file-writing tool**, not a shell heredoc, which mangles `\\`, `\n` and `\1`. Keep Windows batch files in CRLF.
13. **Ask before downloading** fonts, mods, packages or any other external files.
14. **For games with online features, read the EULA first** (translation, modification, mods, server communication) and make sure data sent to servers stays identical to the English game.
15. **Write the Spanish the target culture actually uses.** Players in Spain and in Latin America get their own vocabulary, address forms (tú/usted, vosotros or ustedes, vos where the target region uses it) and conventions. Use grammatical gender and the generic masculine naturally, give each character the gender the original gives them, and keep one string per player gender (bienvenido/bienvenida). Do not flatten sentences into neutral wording and do not adopt inclusive-language forms (doubling, @, x, -e endings, "alumnado"-style rewording) as a default.

## Workflow

```
0 Triage → 1 Investigation → 2 Injection method → 3 Encoding, fonts, layout
 → 4 Extract, translate, merge → 4b Bilingual review → 5 Testing
 → 6 Pre-release checks → 7 Bug reports
```

Details live in references/. Read only what the current stage needs.

| Stage | Read |
|---|---|
| 0–1 Investigation, versions, engine identification | [references/investigation.md](references/investigation.md) |
| 2 Injection methods | [references/injection.md](references/injection.md) |
| 3 Encoding, fonts, line breaking, text expansion | [references/encoding-fonts.md](references/encoding-fonts.md) |
| 4 Translation pipeline, variants, grammar of assembled text | [references/translation.md](references/translation.md) |
| 4b Bilingual review (meaning, register, glossary) | [references/review.md](references/review.md) |
| Sourced facts: variants, address forms, UI conventions, game terms, locale formats, code pages, subtitles | [references/spanish-notes.md](references/spanish-notes.md) |
| 5 Test harness | [references/testing.md](references/testing.md) |
| 6–7 Pre-release checklist, bug reports | [references/release.md](references/release.md) |
| Find cases by engine | [references/title-index.md](references/title-index.md) |

### 0. Triage
- Identify the editions: Steam, GOG, Epic, classic vs. remaster, fan patches and mods.
- Look up the same engine or sister titles in [references/title-index.md](references/title-index.md). Translations of sister titles can be reused by exact English match.
- Check for existing official or community Spanish translations (many older games had a Spain-only Spanish release). Use them for terminology only, and respect their licenses.
- For games with online features, read the EULA (rule 14).

### 1. Investigation
- Create a work folder inside the game folder (e.g. `_es\`) with `src/ tools/ text/ work/ build/ capture/ orig/ test/`. Keep findings in a notes file, one section per edition.
- Identify the executable format: for DOS, Watcom LE, Borland, EXEPACK, Turbo Pascal; for Windows, 32/64-bit, ASLR, SteamStub, RTTI. Identify the engine.
- Find the text storage format and the fonts. Identify the whole set of drawing functions (draw, width, wrap, line break).
- Text rarely lives in one place. Check exe strings, data files, save data, maps, scripts and text baked into images.
- Check early whether the fonts already contain á é í ó ú ü ñ ¿ ¡ and the capitals, and which code page the text path assumes.

### 2–3. Choosing the approach
1. Consider injection methods in this order:
   1. Override without a DLL
   2. File redirection through a proxy DLL
   3. Replacement at load time
   4. Replacement at draw time (hash of the English string → translation)
2. Choose the byte encoding from what the game's text path and fonts can carry: cp1252/Latin-1 or UTF-8/UTF-16 where supported, CP850 or a CP437-based mapping for DOS fonts (CP437 has ñ Ñ ¿ ¡ and the lowercase accents but lacks Á Í Ó Ú). Freeze any custom mapping in a file.
3. Plan for longer text: relocate strings out of fixed-size slots, widen boxes where the layout is data-driven, define standard abbreviations.

### 4. Translation
1. extract (with per-string length limits)
2. chunk (dialogue order, with speakers)
3. Translate in parallel with LLM subagents, attaching the glossary (with es-ES/es-419 columns) and the style sheet. Decide proper nouns and the character sheet (gender, address form tú/usted/vos/vuestra merced, speech style) first with a stronger model; translate the body with a lighter model.
4. check_chunk (placeholders, tags, length, leftover English, Portuguese/Italian drift, variant mixing, unpaired ¿ ¡)
5. merge (priority: fixes.json, then automatic fixes, then out/)
6. postfix (term and variant normalization)
7. make_data / make_font
8. build
9. **Bilingual review**: compare against the source line by line and re-check the character sheet, glossary, meaning and agreement ([references/review.md](references/review.md)). Do not release on format checks alone.

Share one glossary across a series.

### 5. Testing
- Test builds get a unique window title, input through shared memory, and a drawn-text log (drawn.txt).
- Capture the screen from the back buffer or the SDL surface.
- Read drawn text at full size and compare it with the translation: look for lost accents, n drawn for ñ, missing ¿ ¡, boxes in place of letters, clipped accent marks on capitals, truncation and overflow.
- After testing, restore cfg files, saves, registry entries, placed DLLs and steam_appid.txt.

### 6. Pre-release checks
- Complete the checklist in [references/release.md](references/release.md). Distribution and hosting are out of scope.

### 7. Bug reports
- Try to reproduce first. Even without a reproduction, fix it if the cause is plausible. Suspect differences in the reporter's setup (edition, mods, settings, non-ASCII paths, DLC, system code page).
- After a fix, look for the same cause elsewhere: other patches using the same engine or encoding, and every instance of the same code pattern.
- Add lessons that generalize to the references of this skill.
