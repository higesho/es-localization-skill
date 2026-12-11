# Spanish reference notes (sourced)

Facts the other files rely on, with their sources. Where sources disagree, both are given; pick one per title and record it in the style sheet. Items marked *unverified* are common knowledge that no source checked here states.

**Policy: follow the target culture.** Write the Spanish a player in Spain or in Latin America expects: grammatical gender, the generic masculine, the speaker's own forms, the address forms of the setting. Vendor inclusive-language guidance (collective nouns instead of the generic masculine, doubling, neutral endings) is not a default; characters keep the original's gender, and player-gender lines get one string per gender. The RAE calls indiscriminate doubling artificial and unnecessary; the generic masculine is the unmarked, inclusive form (RAE-AD).

**Corporate style guides are not the culture.** MS-* and NF-ES describe Microsoft's and Netflix's house styles. Example: MS-ES tells translators to avoid generic masculine nouns ("personal", not "trabajadores"; "alumnado", not "alumnos"); that is company policy, not Spanish usage, and is not followed here. MS-NEU lists Microsoft products that use usted, while games and platforms address the player with tú (STEAM, PS, MC). The default is what speakers read and write: games published in each market, platform UIs, books and comics, player communities, dictionaries and the academies (RAE, ASALE).

## Sources
| Short | Source |
|---|---|
| MS-ES | Microsoft Spanish (Spain) Localization Style Guide — https://aka.ms/spanish-spain-styleguide |
| MS-MX | Microsoft Spanish (Mexico) Localization Style Guide — https://aka.ms/spanish-mexico-styleguide |
| MS-NEU | Microsoft Spanish (Neutral) Localization Style Guide — https://aka.ms/spanish-neutral-styleguide |
| NF-ES | Netflix Spanish (Latin America & Spain) Timed Text Style Guide — https://partnerhelp.netflixstudios.com/hc/en-us/articles/217349997 |
| DPD | RAE/ASALE Diccionario panhispánico de dudas, 2nd ed., entries el, del, y, o, voseo, vosotros, leísmo, guion, números, ordinales — https://www.rae.es/dpd/ |
| RAE-AD | RAE "Español al día": solo and demonstratives without accent; doubling of masculine/feminine — https://www.rae.es/espanol-al-dia/ |
| DLE | RAE/ASALE Diccionario de la lengua española, "coger" — https://dle.rae.es/coger |
| FUNDEU | FundéuRAE, "equipar, uso adecuado" (2025) — https://www.fundeu.es/recomendacion/equipar-uso-adecuado/ |
| CLDR | Unicode CLDR JSON (numbers, delimiters, ca-gregorian for es, es-MX, es-419, es-AR, es-CO, es-US; plurals and ordinals) — https://github.com/unicode-org/cldr-json |
| CP | Unicode mapping tables — https://www.unicode.org/Public/MAPPINGS/VENDORS/MICSFT/ (PC/CP437, CP850; WINDOWS/CP1252) |
| LCID | [MS-LCID] Windows Language Code Identifier — https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-lcid/ |
| KBD | Keyboard identifiers for Windows — https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/windows-language-pack-default-values |
| STEAM | Steam client strings steamui_spanish.txt vs steamui_latam.txt — https://github.com/SteamDatabase/SteamTracking (ClientExtracted/public) |
| STEAMLANG | Steamworks supported languages — https://partner.steamgames.com/doc/store/localization/languages |
| PS | PlayStation support, /es-es/ and /es-mx/ — https://www.playstation.com/es-es/support/subscriptions/ps5-ps-plus-cloud-storage/ |
| MC | Minecraft Java 1.21.4 es_es.json / es_mx.json / es_ar.json (community-translated, shipped officially) — https://github.com/InventivetalentDev/minecraft-assets |
| WES | Battle for Wesnoth po/wesnoth/es.po (community) — https://github.com/wesnoth/wesnoth |
| DND | Wizards of the Coast Spanish D&D: SRD 5.1 ES — https://media.wizards.com/2023/downloads/dnd/SRD_CC_v5.1_ES.pdf ; glossary (2022) DnD_glossary_printable_ES.pdf and starter sheets dnd_startercharactersheets_es.pdf on media.wizards.com |
| WP-NEU | Wikipedia (es), "Español neutro" — https://es.wikipedia.org/wiki/Español_neutro |
| W3C | W3C, Text size in translation (IBM figures) — https://www.w3.org/International/articles/article-text-size |
| UPR | Univ. de Puerto Rico, "Falsos amigos" — generales.uprrp.edu (competencias-linguisticas, Falsos-amigos.pdf) |

## Variants
- **How games ship:** Steam treats "Spanish - Spain" (API `spanish`, Web API `es`) and "Spanish - Latin America" (`latam`, `es-419`) as separate languages (STEAMLANG). Many PC games ship one Spanish only, usually Spain's (the Infinity Engine EE games carry an `es_ES` folder and no es-419). Minecraft ships es_es, es_mx, es_ar and more (MC).
- **Neutral Latin American Spanish** ("español neutro") is a real industry practice in Latin American dubbing and subtitling: one variety for all of Latin America, based mainly on Mexican usage, with tuteo and ustedes, avoiding slang and regionalisms; it is also criticized as artificial (WP-NEU). NF-ES asks for a neutral approach for Latin America and gives no such rule for Spain; MS-NEU defines "neutral Spanish" as picking terms all markets understand (it uses "equipo" or "PC" instead of ordenador/computadora/computador). This is about regional vocabulary, not gender-neutral language.
- **Plural you:** Spain uses vosotros for informal plural (calláis, os, vuestro); the Americas, Canarias and western Andalucía use ustedes (DPD vosotros). MS-ES uses vosotros, MS-NEU ustedes. Wizards' Spanish D&D glossary addresses players with vosotros (DND).
- **Voseo:** general in Argentina, Uruguay and Paraguay (vos llegás, imperative tomá, comé, viví; clitic te and possessive tu remain); coexists with tú in Chile (verbal only), most of Central America, Zulia, Pacific Colombia, Tabasco and Chiapas (DPD voseo). Rioplatense voseo is fully accepted in educated written use. Minecraft es_ar uses it ("Solo podés dormir de noche", MC).
- **Reverential vos** (vos sois, os, vuestro, adjectives agree with the person: "Vos, don Pedro, sois caritativo") survives only in solemn acts and literature imitating older periods (DPD voseo). Use it for archaic or royal speech.
- **Leísmo:** le as direct object for a male person ("A tu marido no le he visto") is accepted by the DPD because of its spread among educated speakers, mostly in Spain; le for things, laísmo and loísmo are not. MS-ES allows "Le ayudarás"; MS-MX uses lo ("Lo ayudarás").
- **coger:** neutral "take/grab" in Spain; marked as vulgar ("malsonante") for sex in Argentina, Mexico, Venezuela and much of Latin America (DLE). MS-MX: not used in Latin America. Minecraft es_ar uses agarrar.

| Concept | es-ES | es-419 | Source |
|---|---|---|---|
| computer | ordenador, PC (el PC) | computadora (MX), computador (CL, CO); equipo, PC (la PC in MX) | MS-ES, MS-MX, MS-NEU, STEAM |
| mouse | ratón | mouse | MS, MC |
| controller | mando | control | STEAM |
| settings | Ajustes (PS), Parámetros (Steam) | Configuración (PS), Configuraciones (Steam) | PS, STEAM |
| upload | cargar (Steam, PS) | subir (Steam), cargar (PS) | STEAM, PS |
| video | vídeo | video | STEAM, MS |
| item (game) | objeto | ítem (MX), objeto/ítem (AR) | MC |
| take | coger | tomar, agarrar | DLE, MC, MS-MX |

## UI conventions (MS-ES, MS-MX)
- Sentence-style capitalization in UI ("Guardar como página web completa"); nationalities, languages, months, weekdays lowercase; accented capitals mandatory; opening ¿ ¡ required.
- Errors: no "please"; short phrases separated by a period ("Disco lleno. No se puede guardar el archivo.").
- Infinitive for commands to the program; Microsoft voice uses tú in Spain and Mexico. Placeholders: agree with what the variable holds.

## Orthography (DPD, RAE-AD)
- **solo** and the demonstratives (este, ese, aquel) are written without accent; an accent is optional only where real ambiguity exists, and the general recommendation is never to use it (RAE-AD). Older and some current books still write sólo *(unverified)*.
- **guion, ion, truhan** have no accent (monosyllables for spelling purposes) (DPD guion).
- **Article el before stressed a-/ha-** feminine nouns: el agua, el aula, el hacha, el águila; also un, algún, ningún (un hacha, ningún arma). Not when another word intervenes (la afilada hacha), not before adjectives (la alta cumbre), not in the plural (las hachas), not with demonstratives (esta agua, not este agua), not with mucho/todo/otro (mucha hambre), and not before the letter names a/hache or women's names (DPD el). Adjectives stay feminine: el agua fría.
- **al/del** contract the masculine article only; no contraction in writing when El is part of a proper name or title (de El Paso, de El Aleph) (DPD del).
- **y → e** before /i/ (Fuerza e Inteligencia, aguja e hilo) but not before a diphthong (madera y hierro); **o → u** before /o/ (siete u ocho, latón u hojalata, 7000 u 8000) (DPD y, o).
- **Ordinals:** 1.º, 1.ª, 3.er, 21.er with a period before the raised letter; 1ro, 2do, 7mo (American usage, after English 1st/2nd) are not advised (DPD ordinales). Use º (U+00BA), not the degree sign °.
- **Numbers:** the DPD rejects dots and commas for thousands and admits only a thin space, normally none in four-digit numbers; decimal comma or point by country (DPD números). Real usage and CLDR differ (below).

## Runtime text (CLDR, ICU practice)
- CLDR cardinal plurals for es: one = exactly 1 (1 moneda, 0 monedas, 1,5 monedas); many = exact millions (1 millón de monedas); other. Ordinal category "one" for 1 and 3 (primer, tercer apocope: 1.er, 3.er), other otherwise.

## Text expansion
- IBM (via W3C), translation length as % of English: ≤10 chars 200–300%; 11–20 180–200%; 21–30 160–180%; 31–50 140–160%; >70 130%. The usual 20–30% for running Spanish text is *unverified*; measure your corpus.

## Encodings (CP; checked against the mapping tables)
| Code page | Missing Spanish characters |
|---|---|
| CP437 | Á Í Ó Ú (has á é í ó ú ü ñ É Ü Ñ ¿ ¡ ª º « » at A0 82 A1 A2 A3 81 A4 90 9A A5 A8 AD A6 A7 AE AF) |
| CP850 | none (Á B5, Í D6, Ó E0, Ú E9; replaces some box-drawing glyphs); CP858 adds € at D5 |
| cp1252 | none; € “ ” — … at 80 93 94 97 85 |
| ISO-8859-1 | letters all present; no € “ ” — … |
| Mac Roman | none |
- Windows LCIDs: es 0x000A, es-ES 0x0C0A (0x040A = traditional sort, es-ES_tradnl), es-MX 0x080A, es-419 0x580A (Windows 8.1+), es-AR 0x2C0A, es-CO 0x240A, es-CL 0x340A, es-US 0x540A (LCID).
- Keyboards: Spanish 0000040A, Latin American 0000080A (KBD); both have an Ñ key and accent dead keys *(details unverified)*. Games reading raw scancodes never see composed letters.

## Locale formats (CLDR unless noted)
| Item | es (Spain) | es-MX / es-419 | es-AR, es-CO |
|---|---|---|---|
| Number | 1234,5 / 12.345,5 (no grouping for 4 digits) | 1,234.5 | 1.234,5 |
| Currency | 1234,56 € | $1,234.56 | $ 1.234,56 |
| Percent | 50 % (no-break space) | 50% | 50% |
| Short date | d/M/yy | dd/MM/yy (MX), d/M/yy (419) | d/M/yy, d/MM/yy |
| Long date | 5 de diciembre de 2026 | same | same |
| Time | 18:30 | 6:30 p.m. (12-hour) | 18:30 (AR), 6:30 p. m. (CO) |
| Quotes | “ ” then ‘ ’ (CLDR); « » first in normative print (MS-ES); NF-ES " " | “ ” then ‘ ’ | same |
- NF-ES: Spain decimal comma (2,50), Latin America decimal point (2.50); no separator in four-digit numbers (2000), no-break space in five digits (50 000); Spain 24-hour time, Latin America follows the source (6:00 p. m.).

## Subtitles (NF-ES)
- At most 2 lines of 42 characters; one line when possible; pyramid shape when syntax allows.
- Reading speed: adults 17 characters/second, children 13.
- One to ten in words, numerals above (except cien, mil); spell out a number starting a sentence.
- Dual speakers: hyphen and space, one speaker per line. One … character. No semicolons. Italics for voices not present (phone, narration, inner monologue), lyrics, foreign words.

## Game terms
| English | es-ES | es-419 | Source |
|---|---|---|---|
| Achievements | Logros | Logros | STEAM |
| Continue / Quit / Cancel | Continuar / Salir / Cancelar | same | STEAM |
| Options / Controls | Opciones / Controles | same | MC |
| Save Game / Load Game | Guardar partida / Cargar partida | *(es_419 not translated in WES)* | WES |
| Saved data / saves | Datos guardados, partidas guardadas | same | PS, STEAM |
| Back to Game / Singleplayer | Volver al juego / Un jugador | same | MC |
| Delete | Eliminar, Borrar | Eliminar, Borrar | STEAM, MC |
| Download / Screenshots | Descargar / Capturas | same | STEAM, PS |
| Inventory / Statistics | Inventario / Estadísticas | same | MC, STEAM |
| Max Health / Experience level | Salud máxima / Nivel de experiencia | same | MC |
| Difficulty: Easy / Normal / Hard | Fácil / Normal / Difícil | same | MC |
| HP / XP / MP (movement) | PV / PX / PM | — | WES |
| Password | Contraseña | Contraseña | STEAM |

**D&D 5e (DND, Spain Spanish):** Puntos de golpe (PG), Clase de Armadura (CA), Dados de golpe, Tirada de salvación, Prueba de característica, Bonificador por competencia, Espacio de conjuro, Conjuro (spell), Truco, CD, PX; Fuerza, Destreza, Constitución, Inteligencia, Sabiduría, Carisma (FUE DES CON INT SAB CAR); Legal bueno, Neutral, Caótico malvado; Mediano (Halfling); Guerrero, Clérigo, Paladín, Pícaro, Mago, Explorador (Ranger), Brujo (Warlock), Hechicero (Sorcerer), Bárbaro, Bardo, Druida, Monje; PNJ (NPC); coins pc, pp, pe (electro), po, ppt; metric units (9 m, 0,5 kg). Two Wizards vocabularies differ: SRD 5.1 ES and the starter sheets say acción adicional and valor de desafío (VD); the 2022 glossary says acción de bonificación and índice de desafío.

**Usage vs recommendation:** Fundéu notes that game texts say "equipar un objeto", while the recommended construction is "equipar a alguien con algo" (FUNDEU). The button "Equipar" and "equipar la espada" are normal game Spanish; keep the standard construction in narrative prose.

## False friends
Confirmed (UPR): actual (= current, not real), asistir (= attend), casualidad (casualty = víctima), colegio (college = universidad), dormitorio, envolver (involve = involucrar), embarazada (embarrassed = avergonzado), fábrica (fabric = tela), grosería (grocery), realizar (realize = darse cuenta).

## Not yet confirmed by a source checked here
celular/móvil (phone), eventually/eventualmente, library/librería, sensible, carpet/carpeta, keyboard dead-key details, abbreviations Atq./Def./Niv., the publishers of the printed Spanish D&D books (Edge, Devir).
