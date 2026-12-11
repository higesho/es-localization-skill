# Spanish as the source language

Notes for translating a game **from Spanish** into other languages. Facts marked with a code come from the sources in `es-localization/references/spanish-notes.md` (codes DPD, CLDR, CP, MC, STEAMLANG, WP-NEU) or the list at the end; unmarked items are working practice and should be checked per title.

## Finding and extracting text
- **Encodings to try:** Spanish needs only á é í ó ú ü ñ, their capitals and ¿ ¡, so most text is ASCII with a few high bytes. Windows games: cp1252/Latin-1 (ñ F1, ó F3, ¿ BF, ¡ A1); DOS games: CP437 or CP850 (ñ A4, ó A2, ¿ A8, ¡ AD; Á Í Ó Ú only in CP850 at B5 D6 E0 E9, CP437 lacks them) (CP); modern engines: UTF-8 (ñ C3 B1, ¿ C2 BF) or UTF-16LE.
- **Search patterns.** ASCII search finds most words; search also for words containing the high bytes, because an encoding guess is confirmed by them:

| Word | cp1252 | UTF-8 | CP437/850 |
|---|---|---|---|
| Opción | 4F 70 63 69 F3 6E | … 69 C3 B3 6E | … 69 A2 6E |
| Año | 41 F1 6F | 41 C3 B1 6F | 41 A4 6F |
| ¿ / ¡ | BF / A1 | C2 BF / C2 A1 | A8 / AD |

- **Mixed and broken encodings:** UTF-8 read as cp1252 shows as `Ã±` (ñ), `Ã³` (ó), `Â¿` (¿). Data that went through such a round trip must be decoded twice.
- **Accent-stripped text:** older or 7-bit engines (and many 8-bit home-computer games) often wrote Spanish without accents, sometimes with ñ mapped to a spare symbol such as `#`, `{` or `~` in a custom font *(unverified pattern; check the font)*. Recover the real letters from context when translating; the target does not need them, but the glossary and names do.
- **Engines and tools in the market:** the Spanish 8-bit era (1983–1992: Dinamic, Topo, Opera Soft, Aventuras AD on ZX Spectrum, Amstrad CPC, MSX; WP-GOLD) produced many Spanish-only text adventures; Aventuras AD built its games with DAAD, a system derived from Gilsoft's PAW *(DAAD link unverified here; WP-PAW covers PAW only)*. Modern Spanish and Latin American studios mostly use Unity, Unreal, Godot or GameMaker with CSV/JSON/PO string tables *(unverified generalization)*.
- **Original fonts:** Latin fonts (proportional, or 8×8/8×16 cells) with Latin-1 coverage; CJK or Cyrillic targets need new fonts, not a re-map.
- **Variant markers in files:** folders and keys named `es`, `es_ES`, `es-ES`, `spanish` (Spain) vs `es_MX`, `es-419`, `latam`, `es_AR` (Latin America) (STEAMLANG, MC). Check which one the original writers wrote first; the other may be an adaptation.

## What Spanish does not mark (the translator must decide)
- **Subject pronouns are usually dropped:** "Lo vio" can be he/she/you (usted)/it saw him/it. Recover the subject from the verb ending, context and speaker. Third-person verb forms are shared by él, ella and usted, and plural by ellos, ellas and ustedes.
- **su / sus** = his, her, its, their, your (usted/ustedes); decide per line.
- **Generic masculine:** "los jugadores", "bienvenidos" cover mixed or unknown groups (RAE-AD). Do not read every masculine plural as all-male; in targets with gendered plurals decide by context.
- **Impersonal se and passive se:** "Se abrió la puerta" (the door opened / was opened / someone opened it); targets that need an agent must pick one.
- **Formality is marked, but its meaning shifts:** usted can be respect, distance, or (in some Latin American regions) ordinary use even between family members *(regional detail unverified)*; tú in game UI is just the normal platform voice (STEAM, PS). Do not over-translate tú as rudeness or usted as stiffness.

## What Spanish marks that targets may lose
- **Grammatical gender of every noun and of the speaker's self-reference:** "Estoy cansada" tells you the speaker is female; English, Japanese, Korean and Chinese lose it unless the target adds it elsewhere. Record speaker gender from such forms in the character sheet.
- **Player gender variants:** strings often come in pairs (bienvenido/bienvenida) or with markers (`{o/a}`, `@`, `[M:…|F:…]`); keep the mechanism working in the target even if the target text does not differ.
- **Address form:** tú / usted / vos / vosotros / ustedes / reverential vos (DPD voseo, vosotros). Map them to the target's honorific or politeness system per character pair; a change from usted to tú is often a plot point (growing trust).
- **Number and person of "you":** vosotros/ustedes plural "you" is explicit; English "you" is not.
- **Subjunctive mood:** wishes, doubt and hypotheticals ("Ojalá venga", "Si fuera rico") are marked by verb form; make sure the target keeps the non-factual meaning.
- **Diminutives/augmentatives** (-ito, -illo, -ón, -azo) carry affection, irony or size; translate the nuance.

## Layout assumptions that break
- **Length:** a box sized for Spanish usually fits English or other Romance languages; CJK needs fonts with thousands of glyphs; German and Russian may still overflow.
- **Fixed one-byte character cells:** DOS-era Spanish games assume one byte per character; CJK targets need double-byte or UTF-8 text paths and wider cells.
- **Inverted marks ¿ ¡:** remove them in other languages, including templates that prepend "¿" to a variable sentence.
- **Line breaking:** Spanish text wraps at spaces; CJK and Thai targets need their own break rules; the raya "—" used for dialogue in Spanish prose must be converted to the target's dialogue convention.
- **Numbers:** Spain writes 1.234,5 (and 1234,5 for four digits); Mexico 1,234.5 (CLDR). A number parsed from text by the game may break when the target uses another separator.

## Style features that need equivalents
- **Register and dialect:** Spain Spanish (vosotros, coger, vale, ordenador), Mexican, Rioplatense voseo (vos tenés, che), Caribbean, Andean, archaic or royal speech (vos sois, vuestra merced). Map dialect to the target's own regional or social speech, not to a stereotype; neutral Latin American text (español neutro, WP-NEU) usually maps to a neutral standard.
- **Wordplay and rhyme:** puns on homophones that depend on seseo (casa/caza) or on b/v; rhymes in riddles; spoonerisms. Rewrite rather than translate literally.
- **Onomatopoeia and interjections:** ¡Zas!, ¡Pum!, ¡Bah!, ¡Ay!, "jajaja" (laughter), ¡Olé!, ¡Hala!, ¡Órale! (MX), ¡Che! (AR). Use the target's own forms.
- **Names:** compound given names (José María, María José: the first is male, the second female), two surnames (paternal + maternal: "García Márquez" is one person's two surnames, not a double-barrelled name), nicknames with article (el Bosco, la Chata). Keep accents and ñ in names (Ramón, Núñez); where the target cannot show ñ, follow its convention rather than silently writing n.
- **Titles:** don/doña + given name (doña Inés), señor/señora/señorita convey respect and age.

## Common LLM/MT misreadings of Spanish
- **Dropped subject guessed wrong:** "Le dijo que se fuera" (he/she told him/her to leave) — models default to "he"; check the scene.
- **se constructions** read as reflexive ("se vende" = for sale, not "sells itself"); "se me olvidó" (I forgot).
- **False friends from the Spanish side:** actual (current), asistir (attend), embarazada (pregnant), constipado (with a cold, in Spain), librería (bookshop), carpeta (folder), éxito (success), sensible (sensitive) (UPR for the first three).
- **Leísmo:** "le vi" (Spain) is "I saw him", not "I saw to him"; laísmo/loísmo in dialogue mark regional or colloquial speech.
- **Regional vocabulary:** coger (take in Spain, vulgar in much of Latin America: DLE), guagua (bus in Canarias/Caribbean, baby in the Andes), pibe (boy, AR), güey/wey (dude, MX) *(these three unverified)*. Identify the source variant first.
- **Ordinals and abbreviations:** 1.º/1.ª, n.º, Sr./Sra., Ud./Uds. (usted/ustedes), EE. UU.; "1.er" is "first", not "1. er".
- **Tense mapping:** the present perfect ("he visto") in Spain covers events of today, where Latin American Spanish prefers the simple past *(unverified)*; the preterite/imperfect contrast (vi / veía) carries aspect the target may need to express with other words.

## Sources (in addition to spanish-notes.md)
| Short | Source |
|---|---|
| WP-GOLD | Wikipedia, "Golden Era of Spanish Software" — https://en.wikipedia.org/wiki/Golden_Era_of_Spanish_Software |
| WP-PAW | Wikipedia, "Professional Adventure Writer" — https://en.wikipedia.org/wiki/Professional_Adventure_Writer |
