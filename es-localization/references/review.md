# Bilingual review (meaning check after translation)

Cases cited in parentheses come from Japanese localization work; the lessons carry over to Spanish.

**Before release, compare the translation with the source line by line.** Format checks (length, encoding, tokens, untranslated text, glossary application) find no meaning errors at all. A title shipped without this step had to be fully re-reviewed after players reported errors (Spiderweb Software RPGs).

Error rates found by review (a title of ~18,000 sentences):
- Body text: ~1.2%
- Per-character notes (character sheet): ~4.5%

One error in the character sheet or glossary spreads to many lines and names, so fix those before the body text.

## Sources of errors (cut them off at translation time)

### Character sheet
- **Notes written by the first agent and inherited by later ones spread errors.** With parallel chunks, the first agent guesses the character from a name and a few lines without the introduction; later agents conform, and the error runs through the whole game.
  - Example: an innkeeper woman became a "haughty scholar"; a fortress's chief administrator became a "timid young apprentice", and that voice entered dozens of lines.
  - In Spanish the damage is larger: a wrong gender changes every self-referring adjective and participle (cansado/cansada, seguro/segura, "estoy listo/lista"), and a wrong address form changes every verb, clitic and possessive.
- **Build the sheet before translating, from evidence, with a stronger model.** Decide from:
  1. The introduction: the narration at first appearance ("A tall, matronly woman ...").
  2. Counts of he / she pronouns in narration.
  3. All of the character's lines (at least the original manner: polite or coarse, broken speech).
- **Record per character:** gender (write "unknown" explicitly), how they address the player (tú / usted / vos / vuestra merced; vosotros or ustedes for the party), own formality, quirks. No gendered self-agreement and no coarse slang, voseo or archaic vos for a character without evidence.
- **Do not group characters by English name alone.** Use "file (town) + name"; different people share names.
  - Examples: mayors of different towns, multiple ghosts or statues, a merchant and a mayor with one name.
  - One speaker code may be shared by many townsfolk. Split the code by file or town where possible; otherwise write for the speakers who actually use the line and list the exceptions for hand fixes.

### Glossary and names
- **Decide short words from kind, definition source and usage.** A name plus one example is not enough.
  - Examples: general-goods Plate translated as "armadura de placas" (should be plato), general-goods Scales as "escamas" (balanza), Divine Host as "anfitrión" or "host" (hueste).
  - Comments in item definitions ("crap items", "junk") and presence in ability lists are clues.
- **Do not fix homographs to one glossary translation** (Ward = rank title vs magical ward; Bolts = virotes vs rayos). Translate each name-field entry separately.
- **Shortening a name to fit a limit is fine; replacing it with another word or cutting letters into a different name is not.**
  - Not allowed: Drake → "Dragón"; Glantris → "Glatris".
  - Always keep personal names; shorten the title ("Trinket Mage Pryss" → "Maga Pryss" is fine; "Maga de las baratijas" loses the name). The sheet decides mago/maga.

## Procedure

```
1 make review jobs (character sheet -> glossary -> body text)
2 review sheet/glossary jobs in parallel -> human checks and applies -> push terms into body text
3 rebuild body jobs (to carry the fixed sheet/glossary) -> review in parallel
4 human checks (read every meaning-type fix) -> apply -> format checks + lints -> build -> release
```
- **Two variants:** if each variant was translated separately, review both fully. If one was adapted from the other, review the base fully, then review the adaptation diff (lines that differ beyond table substitutions) plus the variant lint.

### 1. Make jobs
Three kinds; one job = 1,000–2,000 lines (~400 units).

- **Character-sheet job:** per character:
  - current notes
  - English introduction
  - he-type / she-type counts in narration
  - number of lines and sample translations (ES examples), including the address form and self-agreement actually used
- **Glossary job:** per term:
  - English, current translation (per variant)
  - kind (person, monster, item, ability, quest name, in-text term)
  - grammatical gender and article (including el for stressed a-: el hacha)
  - length limit and abbreviation, if any
  - definition notes (comments in definition files)
  - usage examples
- **Body job:** in dialogue order.
  - At the top: the sheet entries for characters in that range and the glossary table.
  - Each unit: `@key [kind] {speaker}` with EN / ES, the length limit, and a hint whether it is a fragment displayed joined to its neighbors (runtime-assembled, %s with unknown gender).
  - Identical source + identical translation listed once; a fix applies to all.
  - Add mechanical suspicions as `Note:` lines (see the lint lists below). Tell the reviewer to check each one and fix only real errors.

### 2–3. Parallel review
- Reviewers are a stronger model (Sonnet class). Do not have the light model review its own output.
- Run about 15 in parallel; start the next as each finishes.
- Reviewers return only the fixed units as JSON.
  - Shape: `{"key", "type", "why", "es"}`
  - `type`: meaning / omission / addition / register / speaker / term / fragment / agreement / variant / punctuation
  - `es`: the full text of the fixed unit
- Check returned JSON with a script: key exists, token rules, length limit, delimiter count, leading/trailing whitespace, ¿? ¡! pairing, variant lint, missing accents.

### 4. Human check and apply
- **meaning / omission / addition / speaker / fragment: read all, with source, old and new side by side.**
- register / term / agreement / variant / punctuation: read the list of reasons (why), open the source only for doubtful ones.
- Rejected fixes go to a reject list; hand rewrites to a manual list that beats reviewer output. Log what was applied; back up first.
- **If the glossary overrides body text, fix the glossary entry too.** Glossary-locked strings (quest names etc.) revert otherwise.
- After applying, redo format checks, lints, term propagation and the build.
- State in the release notes that the text was checked against the source, and the main error types.

## Mechanical flags for Spanish (`Note:` lines and post-checks)
- **Inverted marks:** per unit, count ¿ vs ? and ¡ vs !; flag a question or exclamation without its opening mark, and an opening mark at a line end. A question starting mid-sentence opens there ("Si vienes, ¿me avisas?").
- **Variant lint, es-ES words in es-419 text:** vosotros, os (as a clitic), vuestro/a/os/as, 2nd-person plural verb endings (`\b\w+(áis|éis|ís)\b` minus país/maíz-type nouns; imperatives `\b\w+(ad|ed|id)\b` at sentence start: Id, Venid, Atacad), ordenador, ratón (UI only: also the animal), mando (UI only), coger, vale (speech), móvil (phone), zumo, coche, vídeo, Ajustes/Parámetros where the glossary says Configuración.
- **Variant lint, es-419 words in es-ES text:** ustedes as informal plural where the sheet says vosotros, computadora, computador, mouse, control (controller), celular, carro, jugo, video without accent (if the style sheet chose vídeo), agarrar for coger, "lo" vs "le" only if the style sheet fixed one.
- **Voseo leaks** in tú text (and the reverse in a Rioplatense build): `\b(vos|tenés|podés|querés|sabés|sos|mirá|vení|decí)\b`.
- **Portuguese/Italian contamination:** não, você, também, obrigado/obrigada used for "thanks", muito, -ção, -ções, nh/lh digraphs in common words (senhor), perché, molto, anche, "e" as the conjunction "and" outside the y → e rule (`\be\s+[^iIhH]`).
- **Article and contraction errors:** `\bla\s+(agua|arma|alma|hacha|águila|aula|área|hambre)\b` (should be el), `\b(este|ese|aquel)\s+(agua|arma|hacha|alma)\b` (should be esta/esa/aquella), `\ba el\b`, `\bde el\b` (should be al/del unless El is part of a name), `\by\s+(i|hi)[^aeoué]` (should be e), `\bo\s+h?o` (should be u).
- **False-friend pairs** (EN word → ES word in the same unit): actually/actualmente, eventually/eventualmente, realize/realiz- (review only: "realizar una tarea" is fine), embarrassed/embarazad-, assist/asist-, library/librería, sensible/sensible, college/colegio, involve/envolv-, casualty/casualidad, fabric/fábrica.
- **Missing accents and ñ:** tambien, despues, aqui, mas (as "more"), accion, -cion, -sion, numero, pequeno, ano (for año: read every hit), espanol, senor. Many hits mean an ASCII fallback in the encoding or font step; fix the pipeline, not the lines.
- **Agreement vs sheet:** female speaker with masculine self-agreement ("Estoy cansado", "Soy nuevo aquí", "Encantado") or the reverse; tú and usted in one speaker's lines; %s followed by a gendered adjective or participle, or preceded by al/del/el/la.
- **Orthography choices:** solo/sólo and este/éste per the style sheet (RAE: no accent); guion not guión; ordinals 1.º not 1º° or 1ro (unless the style sheet chose informal Latin American forms).
- **Length and abbreviations:** same abbreviation for the same term everywhere (FUE, not FUER in one screen); counts of each spelling variant of a name or term.

## What to put in the reviewer instructions
- The goal is fixing errors, not polishing wording to taste. When unsure, do not submit.
- No skimming. Read 250 lines at a time to the end; for each unit map every EN clause, subject, object, negation and number to ES.
- Errors to catch:
  - **Polysemy and syntax misreadings.** "Haste is requested" (hurry, please) → "Se solicita Celeridad" (spell name); "So I gathered" (so it seems) → "Así que reuní"; "more than one space" (two or more squares) → "una casilla o más".
  - **Subject/object reversal.** "You know what I know", "If I were you". Spanish drops subject pronouns, so check who does what in every verb ending.
  - **Negation, wish and certainty confused.** "I hope ..." → "debe de ser ..."; "You can't return" → "No necesitas volver".
  - **Literal idioms.** "as far as I can throw one"; "rolls her eyes" → "rueda los ojos" (pone los ojos en blanco).
  - **Onomatopoeia misread.** "Hawk! Ptooo!" (hawking and spitting) → "¡Halcón!".
  - **False friends**, and **"it" given the English gender** instead of the Spanish noun's (la espada → ella).
  - **Omitted sentences and additions** not in the source.
  - **Speaker swaps:** player-side lines translated as NPC lines.
- Register: the sheet is the authority, narration's he/she overrides it. Party lines follow the player character's gender through a gender token (add one in the patch if the engine lacks it). Narration does not address the party in a register that contradicts the style sheet.
- Before applying a sheet entry to a same-named character, confirm identity from the introduction or location.
- Respect length limits and token rules. When fixing register, fix every pronoun, verb form, possessive and clitic in the line (tú tienes / tu / te ↔ usted tiene / su / lo, le; vosotros tenéis / vuestro / os ↔ ustedes tienen / su / los, les).
- Do not "fix" forms that are correct in the target variant (coger, ordenador, vosotros, leísmo with a male person in es-ES; computadora, ustedes, lo in es-419; vos in a Rioplatense build).
- Final reply: count, breakdown by type, keys of the 3 most serious fixes only (no full text).

## Fixes not to apply
- Register fixes applied to a different character with the same name (giving a young female ghost another ghost's archaic vos).
- Names over the length limit; fixes that cut letters from a name or replace part of it with another word.
- Fixing a homograph general word to one glossary translation.
- Changing the spelling of only some entries so they no longer match the rest (if some entries cannot be fixed within limits, keep them all consistent).
- With English-keyed lookup, rewording a one-word shared fragment (verb "break" in DidX, standalone "more"/"less") for one context; every other use of that English changes too. Same for adding an article or gender ending to a fragment inserted at run time.
- Rewriting a line shared by both player-gender paths into one gender.
- Conforming to general words in an auto-built bilingual table (capitalized ordinary words: Great, Around, A rope). Build those tables only from proper-noun-like terms: multi-word, all-capitalized entries.
- Conforming to bilingual tables that disagree with each other (Freehold vs Yd Freehold translated differently). Count which form dominates the current text, pick one, unify via manual.json (Caves of Qud).
- "Corrections" that turn one variant into the other (a reviewer changing ordenador to computadora in es-ES text, or vosotros to ustedes).
- "Corrections" that replace the generic masculine or gendered forms with neutral rewording, doubling or inclusive endings.
- Reviewer Spanish that reads unnaturally. Where English leaves gender or relation open (cousin, friend, sibling, singular they), decide in Spanish (primo/prima, amigo/amiga), record it in the sheet, and rewrite the line by hand.
