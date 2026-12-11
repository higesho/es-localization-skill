# Encoding, fonts, glyphs, and line breaking

> The game titles cited in parentheses come from earlier Japanese localization work. The engine lessons carry over; the Spanish-specific parts are written for es-ES and es-419 alike. Sources for the facts: [spanish-notes.md](spanish-notes.md).

## Character set to support
- **One spelling for all variants.** RAE and ASALE publish one orthography (2010) for every Spanish-speaking country; es-ES and es-419 differ in vocabulary and grammar, not in letters.
- **Letters:** á é í ó ú ü ñ and the capitals Á É Í Ó Ú Ü Ñ: 14 glyphs beyond ASCII. Capitals keep their accents (mandatory in Spanish orthography; "ÁRBOL", "ÑANDÚ"). ü appears in güe/güi (pingüino, vergüenza, Güe-); plan for it even if rare.
- **Punctuation:** opening ¿ and ¡ are part of the language, not decoration; every question and exclamation needs both marks. They may open mid-sentence: "Si sales ahora, ¿quieres guardar?".
- **Symbols:** ª º (1.º, 1.ª, n.º; use º U+00BA, not the degree sign °), quotation marks (« » first in normative print, “ ” in CLDR and most screen text, Netflix " "; decide once per title), raya — for dialogue and asides in prose, ellipsis … (or three dots if the font lacks it), € for es-ES. Straight ASCII quotes and hyphens are acceptable fallbacks; record the choice in the glossary.
- **Scan the whole translation** (including strings that live in the exe) for every character outside the planned set, and fail the build on any miss. A single unplanned character shows up as a blank or a garbled glyph (LEGO SW).

## Choosing the byte encoding
- **Start from what the game's text path and font actually support**, not from what the OS supports. Dump the font and test one string with each candidate letter before writing anything.
- **UTF-8 / UTF-16 engines** (Unity, Unreal, Infinity EE, Electron, most modern code): the encoding is solved; only glyphs may be missing from the atlas.
- **Windows cp1252 / Latin-1 games:** every Spanish letter and ¿ ¡ fit (¿ BF, ¡ A1, ñ F1, Ñ D1). Latin-1 lacks € “ ” — … (they sit in cp1252's 0x80–0x9F), so check which one the code really uses.
- **DOS games and CP437:** CP437 is unusually kind to Spanish. It has á é í ó ú ü ñ (A0 82 A1 A2 A3 81 A4), É Ü Ñ (90 9A A5), ¿ ¡ (A8 AD), ª º (A6 A7) and « » (AE AF). It lacks only **Á Í Ó Ú**. Options:
  - Keep CP437 and add the four capitals into free or rarely used slots of the game's own font.
  - CP850 has all of them (Á B5, Í D6, Ó E0, Ú E9) and keeps the CP437 positions of every other Spanish character, but replaces some box-drawing and Greek/math glyphs. It only matters for the VGA text-mode font; graphics-mode games draw from their own font table, whose layout is the real encoding. CP858 is CP850 with € at D5.
  - A custom mapping is usually simpler (next point).
- **Custom mapping into free slots** when the font is ASCII-only or the high half is taken:
  - Exclude every code the engine treats specially: string terminators, color and hotkey markers, format characters (`%`, `^`, `@`, `~`), 0xFF and other sentinels (Ultima V lost an NPC action code that was written as 0xFF), codes that skip the following byte (MOO2's 0x1F), tile and rune codes that share the range (Ultima II, Ultima V).
  - Prefer the same codes as cp1252/Latin-1 (or CP437 for DOS) when they are free; that keeps the text files readable in an ordinary editor.
  - If slots are very scarce, assign the most frequent letters statically (MM2, Stronghold) and composite the rest (see below), or assign glyphs dynamically to a small ring of slots at draw time (Gold Box, Krynn, Wasteland). Spanish needs few slots: 14 letters plus ¿ ¡, and ¿ ¡ can sometimes reuse ? ! drawn rotated.
- **Freeze the mapping in a file (codes.json).** If a rebuild reassigns codes, names stored in save files turn into garbage (BaA, Apocalypse).

## What the game's own text code breaks (search for all of it)
- **Case conversion:** toupper/tolower, CharUpperBuff, `add/sub 0x20`, per-byte uppercase tables. In the C locale accented letters stay lowercase ("ESPADA MáGICA", "ARAñA"); `sub 0x20` happens to work for Latin-1 letters (ñ 0xF1 → Ñ 0xD1) but garbles CP437 and custom codes. Find every call site and patch it to a correct table or a no-op (HoMM1/2, ToEE, Apocalypse, Dungeon Lords).
- **Signed bytes:** `movsx`, signed `isalpha`/`isalnum`, `cbw` make 0x80 and above negative, so accented letters index outside tables or count as separators. Change to `movzx` or route every site through a callback (Menzoberranzan had 11 sites; HoMM4, Krynn).
- **Punctuation tables:** code that capitalizes the letter after `.?!` or splits sentences at them does not know ¿ ¡, and may capitalize the ¿ or treat ¡ as a letter. Code that treats bytes ≥ 0x80 as word characters may glue ¿ to the previous word in wrapping.
- **MultiByteToWideChar(CP_ACP)** and the A-family APIs depend on the player's system code page. They work on a Spanish Windows (1252) and break on other locales or with the UTF-8 beta option. Pass 1252 (or 28591) explicitly (Divine Divinity, ToEE). Save and file names built from player text need the same care (HoMM3 had to move to W APIs).
- **C-locale `wcstombs` / `wctomb`:** non-ASCII becomes empty or "(null)" (FoT, SpellForce).
- **Input filters:** name entry often accepts only A–Z. Spanish and Latin American keyboards type ñ directly but accents with dead keys, so games reading scan codes or WM_KEYDOWN never see á or ñ. Either widen the filter and read WM_CHAR, or keep entry ASCII-only and say so on the page (Nuñez → Nunez).
- **Sorting and comparison:** strcmp sorts Á and Ñ after Z; Spanish alphabetical order puts ñ after n. Case-insensitive compares miss accented pairs. Matters for sorted lists and for typed commands or passwords the game compares (keep compared words untranslated unless the comparison is patched too).
- **Fixed-byte copies:** strncpy, `%c%c%c`, "first 3 characters of the name" truncate mid-character in UTF-8 or multibyte custom codes. With one-byte codes they are safe but can still collide (Clérigo/Caballero both become "C"). Check every slice and guard it with a build-time assert (MM2, MM3, Stronghold).
- **Shadow passes:** engines that draw the text several times for a shadow or outline must apply the mapping on every pass (MOO2).

## Supplying glyphs
- **Draw into the existing bitmap font, matching its style:** same cell, same stroke weight, same shadow or outline. Make the font draw the glyph through the game's own routine so color and shadow come for free (HoMM4, Divine Divinity's shadow font). To get the text color, draw a known glyph once and read the pixels back (Interceptor).
- **Compose at draw time when slots are scarce:** draw the base letter, then the acute accent, tilde or diaeresis as a small overlay at a per-letter offset. ñ needs its tilde clearly different from an acute accent at small sizes; ¿ ¡ are ? ! rotated 180° with the dot moved above.
- **Accented capitals need headroom.** An 8px cell may clip Á É Í Ó Ú Ñ Ü. Options, in order of preference:
  1. Shorten the capitals by one pixel in the whole font so marks fit.
  2. Squeeze the mark to one pixel high, or let it touch the letter.
  3. Raise the line height if the layout allows (and fix everything positioned from it; see below).
  4. Last resort: drop accents on capitals in ALL-CAPS UI only, never Ñ (ANO for AÑO changes the meaning). Spanish orthography does not allow it in running text; if a project does it, document it on the release page and in the glossary.
- **¿ and ¡ descend:** in many fonts they sit below the baseline like g or p. Check that the cell has a descender row.
- **Atlases (modern engines):**
  - Add glyphs per texture and recalculate the UVs of the original glyphs (SpellForce). Enlarge the font page (Dragonshard), merge pages at runtime (Enforcer), or composite into an existing font (Elite's DefineFont3).
  - Enlarging the font file overflowed a fixed buffer; leave the file alone and swap the font in at the setup function. Fill unused cells with space records; zero-width records broke loading (Demon Stone).
  - GL: keep a glyph cache per context, use a reserved texture-name range, and regenerate when widths change (KOTOR).
  - After building an atlas, decode it and compare it with the original; new glyphs must not overlap existing ones (LEGO LOTR).
- **Runtime OS fonts** avoid distributing a font at all (TMP CreateFontAsset in W3, CreateDynamicFontFromOSFont in Fallout Shelter).
- **Missing glyphs often fail silently:** the game skips the character, prints "?", or falls back to an English font. Test every planned character in every font size the game uses (Grimoire).

## Fonts (free licenses only)
- **Only SIL OFL or similarly free fonts** for anything distributed: glyphs drawn into bitmap fonts, atlases, and re-rendered images. Never Windows or other commercial fonts. Credit the font and include OFL.txt.
- **High-resolution text and images:** Noto Sans / Noto Serif, Source Sans 3, PT Sans / PT Serif, Fira Sans all cover Latin-1, which includes every Spanish character and the typographic punctuation.
- **Small pixel sizes:** drawing the extra glyphs by hand in the game's own style usually looks better than swapping the font. If a replacement is needed, check the license and the coverage; many pixel fonts are ASCII-only. GNU Unifont (OFL) covers everything at 8x16.
- **DOSBox high-resolution overlay** (Drakkhen, Arena, MOO1): rarely needed, but an option when an 8px font cannot hold accented capitals; draw sharper glyphs over the scaled output at recorded positions.

## Advance widths and metrics
- **Proportional fonts need width-table entries** for every new glyph; a missing entry often defaults to 0 (letters overlap) or to the full cell (gaps).
- **Know who adds letter spacing.** Some engines advance by ink width (Infinity EE); some add their own spacing on top of the advance (LEGO ft2). Set the advance accordingly.
- **Baselines:** Scaleform places the baseline at hhea ascent; without adjusting ascent/descent, descenders were clipped (HoMM6). Check ¿ ¡ and ñ's tilde after any metric change.

## Text expansion and layout
- **Spanish running text is commonly 20–30% longer than English**, much more in short UI labels (IBM: up to 2–3× the English length up to 10 characters). This, not encoding, is the main layout problem.
- **Detect overflow, don't guess:** log each drawn string with its box width, list the overflows, then check them at full size in screenshots.
- **Fixes, roughly in order:** rephrase shorter (with the translator), allow an extra line, widen the box when the layout is data-driven, condense the font or reduce letter spacing, shrink the em until it fits and clip to the window so nothing disappears (Arcanum).
- **Two wrap functions:** if one measures the box and another draws, patch both, or the last line gets cut (Al-Qadim).
- **Changing line height** means fixing everything positioned from it, such as button y coordinates (EoB1).
- **Abbreviations** for tight fields: Niv. or Nv. (Nivel), Máx., Mín., Cant. (cantidad), and as house choices Atq., Def. Hit points: PV (Puntos de vida) in many games, PG (Puntos de golpe) in official D&D; experience PX; magic points PM. Abbreviations keep their accents (Máx.). Keep each abbreviation in the glossary and use it everywhere.
- **Concatenated strings:** templates like "%s %s %s" assume English word order and no gender. Reorder (adjective after noun: "Espada larga") and give the parts gender/number tags so the template can agree (Beyond Divinity, Divine Divinity, SpellForce 2; see translation.md).

## Line breaking
- **Space-based wrapping usually just works.** No kinsoku rules and no inserted break spaces are needed.
- **Keep the opening marks attached:** never leave ¿ or ¡ at the end of a line, nor a closing ? ! at the start of the next. If the wrap breaks at any non-letter byte, make ¿ ¡ glue to the following word.
- **Raya dialogue** ("—Vete —dijo él—.") must not break between the raya and its word.
- **Hyphenation:** most engines do not hyphenate, and Spanish words are long (desafortunadamente, características). Prefer a shorter wording over a hand-inserted hyphen; if hyphenating, break between syllables only.
- **Non-breaking spaces** (between number and unit, "50 %" in es-ES, "1.º piso") are optional polish; use U+00A0 or the engine's own glue character only if the font and wrap handle it.
- **Bytes vs characters:** wraps that count bytes break UTF-8 lines early (each accented letter, ñ, ¿ and ¡ count as 2) and can split a character in half. Patch the count, or measure in pixels.
- **Hard line breaks:** some engines stop auto-wrapping when a string contains `\r\n` (LEGO); keep the original newline convention.

## Numbers, dates, ordinals
- **Only if the engine formats them itself; otherwise leave the game's output alone.**
- **Spain:** decimal comma; thousands with a dot in practice and in CLDR (12.345,5), no grouping for four digits (1234,5). The RAE/ASALE norm prefers a thin space and rejects dots; pick one per title.
- **Mexico and most es-419 locales in CLDR:** decimal point and comma grouping (1,234.5), like English. Argentina, Colombia and others use 1.234,5. Netflix subtitles use the decimal comma for Spain and the point for Latin America.
- Currency: 1234,56 € (Spain); $1,234.56 (Mexico). Percent: "50 %" with a no-break space in CLDR es, "50%" in es-MX.
- Ordinals: 1.º, 2.ª, 1.er, 3.er (RAE); 1ro, 2do are common in Latin American informal writing but not advised by the RAE.
- Dates: D/M/Y everywhere (3/4/1999 is 3 April); month and weekday names lowercase. Time: 24-hour in Spain; 12-hour with "a. m." / "p. m." common in Mexico and much of Latin America.
