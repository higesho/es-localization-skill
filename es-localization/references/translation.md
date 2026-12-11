# Translation pipeline

Cases cited in parentheses come from Japanese localization work; the lessons carry over to Spanish. Sources for the Spanish facts: [spanish-notes.md](spanish-notes.md).

## Standard flow
```
extract.py       source -> src.json / units.json (ID, speaker, context, max width/bytes, gender/number tags)
chunk(s).py      chunks in dialogue order with speakers (text/chunks/cNNN.json)
(translate)      light-model subagents (Haiku class) via Workflow: 7 agents x 4 chunks, max 20 concurrent
check_chunk.py   tokens, tags, length, untranslated, ¿? ¡! pairing, variant/Portuguese/accent lint; re-translate failures
merge.py         priority fixes.json (English key) > fixes_auto > out_<variant>/; normalizes
postfix.py       postfix.tsv (shared), then postfix_es.tsv / postfix_419.tsv; * and regex allowed
make_patch.py    patch blob, data files, TLK (one set per variant)
make_font.py     collect every character used (á ñ ü ¿ ¡ « » “ ” — º) and check glyph coverage
build.bat [test] build the DLL; make_release.py zips (refuses a test DLL)
```

## Choosing the variant
- **Decide es-ES, es-419 or both before translating.** A text mixing vosotros and ustedes, or ordenador and computadora, reads as an error.
- **es-419 means one Latin American text**, normally the neutral variety of Latin American dubbing (Mexican-based, tú and ustedes, no strong regionalisms). A Rioplatense build with voseo (like Minecraft's es_ar) is a separate choice.
- **Both from one source:** glossary columns `en | es_es | es_419 | note`, one style sheet per variant, outputs `out_es/` and `out_419/`.
  - Translate each variant in its own pass, or adapt one into the other with a stronger model given the table below. Never by word substitution alone: vosotros → ustedes changes verbs, clitics (os → los/les/se) and possessives (vuestro → su, de ustedes).
  - Then the variant postfix pass: whole-word, case- and plural-preserving, and the article changes with gender (el ordenador → la computadora). `fixes.json` values: a string (both) or `{"es": ..., "419": ...}`.
  - Ship two packages or one with a variant switch, never a mix. Steam treats them as two languages (`spanish`, `latam`).

| Concept | es-ES | es-419 (neutral) |
|---|---|---|
| plural you (informal) | vosotros tenéis, os, vuestro | ustedes tienen, los/les/se, su |
| imperative plural | ¡Id!, ¡Venid!, ¡Atacad! | ¡Vayan!, ¡Vengan!, ¡Ataquen! |
| direct object, male person | le (leísmo accepted) or lo | lo |
| computer | ordenador, el PC | computadora, equipo, la PC (MX) |
| mouse / controller | ratón / mando | mouse / control |
| settings | Ajustes, Parámetros | Configuración |
| video / item | vídeo / objeto | video / objeto, ítem |
| take, grab | coger | tomar, agarrar (coger is vulgar in much of the region) |
| speech: OK / car / phone / juice | vale / coche / móvil / zumo | está bien / carro, auto / celular / jugo *(unverified)* |

## Register
- **Forms:** tú, usted (formal, 3rd-person verb), vosotros (es-ES informal plural), ustedes (formal plural in Spain, every plural in the Americas), vos (Rioplatense/Central American informal singular), reverential vos (archaic: "vos sois", os, vuestro), vuestra merced, Vuestra Majestad.
- **Decide per character in the character sheet:** address form toward the player, formality, quirks (a medieval guard may use usted or vuestra merced to the hero, a king vos, a friend tú).
- **UI text (menus, system messages):** games and platforms in both Spain and Latin America address the player with tú (Steam, PlayStation, Minecraft): "Puedes guardar…", "Pulsa Intro". Do not copy usted from corporate software guides into a game.
- **Archaic speech:** vos + 2nd-person plural verb ("Vos sois mi señor"), os, vuestro, adjectives agreeing with the real person (vos, señora, sois generosa); never mixed with tú eres in one speaker.
- **Rioplatense projects:** voseo verbs in the present and imperative (tenés, podés, mirá), tú-forms in most other tenses; te and tu stay.
- **An NPC addresses the player the same way in every line** unless the story changes it. Switching pronoun means switching every verb, possessive and clitic (tú tienes / tu / te ↔ usted tiene / su / lo, le, se). "su" is ambiguous; use "de él/de ella/de usted" when it matters.

## Runtime-assembled text
- **Agreement with %s:** "%s está roto" fails for a feminine item (la espada está rota); articles (el/la/los/las/un/una), adjectives and participles follow the inserted noun.
- **el before stressed a-:** el hacha, el arma, el águila, un alma, but "las hachas", "esta arma", "la afilada hacha", and adjectives stay feminine ("el hacha oxidada"). Item tables need an article field, not a rule derived from gender alone: tag `f-el` for these nouns.
- **Contractions:** a + el = al, de + el = del, only before masculine singular el. "Entraste en %s" needs the article per name ("en el castillo / en la torre"); "Vas a %s" → "al castillo / a la torre". No contraction when El belongs to a proper name ("de El Cairo").
- **y/e and o/u in lists:** "Fuerza y %s" becomes "Fuerza e Inteligencia"; "%d o %d" becomes "7 u 8" before ocho/once. Resolve at draw time from the next word, or rephrase.
- **Plurals:** "1 monedas". Use singular/plural keys if the engine has them, else "Monedas: %d". CLDR: one = exactly 1 ("0 monedas", "1,5 monedas"); "1 millón de monedas". Noun plurals: arco/arcos, poción/pociones (accent drops), luz/luces.
- **Ordinal apocope:** el primer nivel (1.er), la primera puerta.
- **Word order:** Long Sword → Espada larga; Sword of Fire → Espada de fuego; Raistlin's Staff → Bastón de Raistlin. Name + noun concatenation must be reordered. Spanish capitalizes only the first word of titles and item names; fix the item and quest name style in the style sheet.
- **Strategies:** gender/number tags (`m/f/mp/fp`, plus `f-el`) in item and name tables with template variants (`{el}`, `{del}`, `{al}`, `{un}`, `{-o/-a}`) resolved at draw time; whole-sentence keys rather than fragments; a hook that picks the sentence variant from the inserted noun's tag. Write the natural Spanish sentence with its articles and agreement; do not flatten it to avoid them.
- **Player gender:** cansado/cansada, bienvenido/bienvenida, "¿Estás seguro/segura?". Keep a masculine and a feminine string per gender token (like dialog/dialogF in BG/EE); if the engine has none, add one in the patch (read the player's sex, pick the string at draw time). Use the gender the original gives each character; a mixed party takes the masculine plural ("Bienvenidos").

## Before translating
- **Glossary and per-variant style sheets** fixing each speaker's register (SpellForce 2).
- **Proper nouns and context-heavy texts with a stronger model (Sonnet class), body text with the light model** (fheroes2).
- **Reuse existing translations.**
  - Sister titles by exact English match (TFTD from UFO 559 lines, HoMM1 from HoMM2 689, FiD from SF2 21,093).
  - Official Spanish editions of tabletop rules, tie-in novels and earlier official releases for setting terms (Dungeon Lords). Wizards' free Spanish D&D material (SRD 5.1 ES, starter sheets, glossary) gives Puntos de golpe, Clase de Armadura, Tirada de salvación, Mediano, Explorador, Brujo, Hechicero. Two official vocabularies exist (acción adicional / valor de desafío vs acción de bonificación / índice de desafío): pick one per series glossary and never mix them.
  - Fan wikis (FoT, Elite), community mods (DA:O, Darkest Hour): **check the license and ask the authors; do not copy without permission.** Take a line only when its % formats match the current English.
  - Existing proper nouns beat glossary guesses (BG2EE). One series-wide glossary (classes, races, alignments, skills) for every title.
- **Length.**
  - Running text grows about 20–30%; short labels much more (IBM: up to 2–3× up to 10 characters). Give the translator each string's max width or bytes. Accents, ñ, ¿ ¡ are 1 byte in cp1252/CP850, 2 in UTF-8.
  - Read loader limits from the exe (MOO2: over-long text aborts). Enforce fixed fields in merge (Dungeon Lords 21/31 bytes); overflow corrupts stats or crashes (Dungeon Hack).
  - Abbreviation glossary used everywhere: FUE/DES/CON/INT/SAB/CAR, CA, PG or PV, PX, PM, Niv., Máx. Abbreviations keep their accents.
  - Too-tight limits make the model butcher terms; re-expand by regex (Stronghold). What cannot fit stays English and is listed (UA).
- **UI conventions:** infinitive buttons (Abrir, Guardar), tú-imperative instructions ("Elige una clase"), gerund progress ("Cargando…"), errors without please/sorry ("No se puede guardar la partida."), sentence-case labels.
- **Hotkeys:** reassign from the translated label's letters (Salir → S, Opciones → O), unique per menu, never Ñ or accented letters, mark the key in the label. Hard-coded keys are shown: "[Q] Salir". Press every key before release.

## After translating: bilingual review
**After the format checks, always check meaning against the source**; sheet and glossary first, body after ([review.md](review.md)). Decide short terms from kind, definition and usage (general-goods Plate = plato, not armadura de placas).

## Strings the game compares: do not translate
**Strings the game compares, stores or parses stay English; translate only at draw time.**
- **Detection:** intersect strings in scripts/data with exe constants; for each hit, check the exe: push offset then strcmp/strncmp means a keyword. List them in the builder's NEVER list (keep_en.json).
- **Cases:** Dark Sun END/CLOSE/MAP/BOOK (translated, conversations stalled); Wizardry 7 answer lists `{02}…/`; Arena's Seth temple name (same padding as the compare source); BTTF LED dates, `[empty]`, resource IDs (HoMM4 "Middle" crashed); cheat codes (MOO1/2), NPC party names (Ravenloft), "paragraph N" (Wasteland); name tables that build sprite file names (HoMM1: keep an English copy, repoint); literals merged with config keys (BaA), save names, input fields.
- **Save-folder and profile names stay English** (BG2EE: "disk full" on one reporter's PC). Folder names with ñ or accents add path bugs.
- **Translated labels compared with English: map back before the compare** (Arcanum follower commands).
- **Engines using a name's first N letters** for compares or file names: keep a Spanish→English map (LoL voice files, Ultima V JOIN).
- **Words used as exe literals and in file I/O:** handle each use separately (Eschalon EMPTY).
- **Typed answers and passwords:** if the patch can hook the compare, accept English and Spanish, case-, accent- and ñ/n-insensitive. Otherwise show the keyword: "el alcalde (MAYOR)" plus "escribe la respuesta en inglés".
- **Riddles:** never print the answer. Check needed numbers and names survived (MM3). Multiple choice: the answer, decoys, "type it yourself" (Bard's Tale). Manual-lookup copy protection is the opposite: showing the answer is fine.

## LLM pitfalls and post-processing
- **Deduplicated short strings lose context:** E/N/S/W (N/S/E/O, O = Oeste), Space (espacio vs the key), Save (Guardar vs Salvar = rescue), Open (Abierto on a shop sign vs Abrir), "OK" → "Normal". Review short UI strings separately (ui_short.py); fix per ID (keyfix.json).
- **unify_dupes erases per-speaker, per-register and per-gender variants** (Geneforge). A line shared by several speakers must fit each of them; split it per speaker where the engine allows (Arcanum).
- **Glossary general words get over-forced** (Divine Divinity). Unify by explicit replacement, not fuzzy (DA:O Shade/Fade).
- **Names:** accents added or dropped (Hexplore dropped é); names that should stay get translated (Stone, Hawk). Restore % format case (HoMM4).
- **Lyrics may be refused**; translate by hand (DA:O). Reject fixes that drop English brand names (Elite). No quotation marks the English lacks (SpellForce).
- **"it"** → él/ella or a null subject by the Spanish noun (la espada → ella, or just "está rota"), not English.
- **Spanish-specific:**
  - Missing opening ¿ ¡, or ¿ placed at the start of the sentence when the question starts mid-sentence.
  - False friends (list in [spanish-notes.md](spanish-notes.md)): actual = current, asistir = attend, realize = darse cuenta, embarrassed = avergonzado.
  - Calques: English Title Case; overused ser-passive ("fue asesinado por" where "lo mató" is natural); possessives where Spanish uses the article ("levanta su mano" → "levanta la mano"); a subject pronoun on every verb.
  - Variant drift (es-419 words in es-ES output and the reverse, vosotros in Latin American text, usted in a tú style sheet) and drift into Portuguese or Italian (não, você, também, -ção, muito, perché).
  - Missing accents (accion, tambien, pequeno for pequeño) usually mean an ASCII fallback in the pipeline; fix the encoding step.
- **False "keep English" detection** ("Ghost Planet 1.1" taken as a file name, HoMM2). Split long texts: empty pieces marked "-" (Gold Box).

## Check scripts
- **check_all.py:** MISSING / TOKENS / NOACCENT / MOJIBAKE / NO_GLYPH (SpellForce 2), plus QPAIR (¿ vs ?, ¡ vs ! per unit).
- **Lints** (lists in [review.md](review.md)); name_scan.py, glosscheck.py for spelling variants; scan_gap.py, cache_scan.py for English left; texttest.py for overflow (every string through width, wrap, draw); qa_text.py for conditional prompts, quantity fragments, color spans (Eschalon); *_slots.py for shared pointers.

## Voice and movie transcription
- faster-whisper with word timestamps; re-run some videos with VAD off.
- movie_words.py → movie_units.py (FIX dictionary) → hand translation into movies_<variant>.txt → movie_build.py → gen_moviesub.py (FoT, SpellForce, KOTOR, DeathKeep).
- Subtitle norms (Netflix Spanish: 2 lines of 42 characters, 17 characters/second, numbers, dual speakers, italics): [spanish-notes.md](spanish-notes.md). Break by syntactic unit; never split article/noun, noun/adjective, first name/surname, verb/auxiliary, verb/clitic or negation.

## Review builds (for helpers)
- F12 toggles English/Spanish and shows bilingual-table IDs (MOO2, BaA); ID tags in short fixed fields crashed, so test save/load. Review code sits inside `#review{ }` markers, stripped at release (pkg.py).

## Post-release fixes
- `fixes.json` (English key, highest priority). If re-extracting shifts IDs, add via fixes (HoMM6). Per-key overrides (keyfix.json); output without overrides must stay byte-identical (HoMM7).
- Translation in a UTF-8 TSV outside the DLL: players can fix it, fewer AV false positives (W3, Darkest Hour).

## Template and list pitfalls
- **Strip placeholders before testing "English left?"** `$day`, `=name=`, `*x*` counted as English and good templates were discarded (CoQ).
- **Reorder "A, B and C" → "A, B y C" only when every item is translated** (and apply y → e before i-/hi-). Passing capitalized words as names turned "Save and Quit" into "Save, Quit".
