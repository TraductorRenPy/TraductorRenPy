# Changelog

## 1.1.9

- **Brightness panel now works on Ren'Py 7.4 to 8.1**: on those games the panel installed by 1.1.8 did nothing and F7 did
  not open it, because it relied on a setting that only exists from Ren'Py 8.2. Install the translation again to update
  `zz_brillo.rpy`.

## 1.1.8

- **Guide explains RPG Maker folders**: choosing an RPG Maker MV/MZ game used to show «no `game` folder found». The guide now says it is an RPG Maker game and to press «Translate this game automatically».
- **Brightness panel (F7), always installed**: many games look dark. Installing a translation now also writes
  `game/zz_brillo.rpy`; in the game, F7 opens a panel with brightness, contrast and saturation bars (remembered between
  sessions, labels in the target language). It starts slightly brighter (+0.15) and only affects the picture layer, not the
  dialogue box or menus. Needs Ren'Py 7.4+ (older games skip it); an existing `zz_brillo.rpy` not made by the app is left
  alone. Explained in the help and the tutorials.
- **Stat names stored as dictionary keys are translated**: games that keep stats in a dict (`{"Sadness": 0, "Trust": 1}`) and
  build the text in code (`"Sadness: 1"`, `"Myriam's Lust +1"`) showed them in English. The scan for pieces of code-built text
  now also reads names used as keys with number values, so they are translated and swapped in when shown.
- **Top button row wraps**: «Start over…», «Support the project» and «Cancel» were pushed out of the window in Spanish (the
  next-step button is long) and could not be reached at the default size. The row now wraps like the step buttons.
- **New dialogue-box option «Tall»**: translations are up to 25 % longer than English, and in games with a fixed-height
  box the last lines ran off the bottom of the screen. «Tall» makes the dark bar 50 % higher (it grows upward, the name tag
  goes with it), based on the game's own box height. Pick it in «Dialogue box…»; choosing «Game original» undoes it.

## 1.1.7

- **Font check now reads fonts packed inside `.rpa` files**: many games ship their fonts inside `scripts.rpa`, and the check only looked
  at loose files, so a font that cannot draw n-tilde, accents or the opening question mark was never reported (the bottom menu
  showed empty boxes in «ATRÁS», «GUARDADO RÁPIDO»). The fonts are copied to the work folder to be read; the game is not touched.
  The suggested replacement now prefers a regular font over an italic or light one.
- **Font check: demo fonts with a stamp**: some free/demo fonts draw a logo («Free Version») on every accented letter and
  on ¿ ¡ ñ ü instead of leaving them empty, so the check saw nothing wrong. Those glyphs are now recognized by being far heavier
  than a normal letter of the same font (checked against 35 fonts with no false alarms).

- The "unrpyc.py (optional: already included)" field is gone from the window: the bundled unrpyc is always used, so there was
  nothing to fill in. (A path saved by an older version is ignored.)

- **`show text "..."` lines are now found**: loose texts shown on screen with `show text` (narration over a black
  screen, "Good!", "F A I L", labels) are not dialogue, so they never reached the tl and stayed in English. The
  "Texts the game shows without marking them" step now collects them (tags and trailing spaces kept, as Ren'Py matches
  the exact string). One game had 150 different ones.

- **Pending table updates while translating**: after each batch the table shows how much is left per file, with a new
  column "Translated (to install)" for lines already translated and saved but not yet written into the game. Before,
  the table kept the numbers from before the run, even after it finished.

- **"Download my translation"** now also includes `zz_fragments.rpy` (the table for texts the game builds by code), so
  the shared patch translates places, times and similar labels like the original install does.

- **Python modules and small data files in the work copy**: a game can ship its own Python libraries inside the `.rpa`
  (e.g. `mutagen/`, `python-packages/`) or read a `.json` at startup; the work copy only had scripts, so the SDK
  stopped with `ModuleNotFoundError`. They are now copied too (up to 2 MB per file, 40 MB in total).

- **Games that fail at startup because the work copy has no audio/images**: the work copy only holds scripts, and some
  games build a list from `renpy.list_files()` when they start (e.g. a music dictionary used by an `init` block), so the
  SDK stopped with a `KeyError`. The copy now gets empty files with the names of the images, audio and video of the game
  (from the `.rpa` indexes and the loose files); nothing is played or drawn while the translation is generated.

- **Sentences with `[variables]` in cards and hints**: the game fills in the variable before the text reaches the
  translation hook, so «Maybe I should pay [name] a visit» never matched its translation and stayed in English with
  the name already inside. The hook now also matches those sentences as patterns (the variable stands for any text)
  and puts the value it received into the translation.

- **Texts passed to a screen** (`show screen Alert("text")`, `call screen ...`) are now found by the scan for texts
  without a translation mark; before, any line starting with `show` was skipped, so pop-ups such as «New mystery» kept
  the English text underneath the translated title.

- **Basic security check (new step 1)**: before anything else the app reads the game WITHOUT running it and reports
  engine files that differ from your Ren'Py SDK's, executables or Windows scripts that should not be there, scripts
  (loose, compiled or inside `.rpa`) with dangerous calls, compiled files with code their source does not have,
  images with data after their end and saved games that ask for dangerous functions. Levels: normal / warnings /
  suspicious; if suspicious, automatic mode stops and asks first (the Ren'Py SDK loads the game and runs its startup
  code to build the text list). Report in the work folder (`seguridad.txt`). Quick mode takes seconds to about half a
  minute; an optional deep mode reads every file. Not an antivirus. Tested on real games with no false alarms.
- **Time estimate**: the remaining time now counts down every second, goes up slowly and down faster, and follows a
  service that keeps getting slower, instead of jumping around after each batch.
- The row of step buttons now wraps to the window width instead of running off the edge.
- **New: RPG Maker MV/MZ games** (NW.js `.exe` with a `www/data` folder; not Ren'Py). A new "RPG Maker (MV/MZ)" row of
  buttons counts the texts, translates what is missing, writes the translation into the game's `data` files and can
  restore the originals. It reads event dialogue, choices, items, system terms and, for games that keep their dialogue
  in script commands (`$gameVariables.setValue(21, "Code.Text")`), those strings too (the code prefix is kept). Control
  codes (`\C[2]`, `\N[1]`, `%1`...) are protected and checked; longer Spanish lines are re-wrapped; the first time, a
  copy of every original file is saved and each write starts from the originals. Short script strings (they may be
  identifiers that other scripts compare) are left alone. Tried on a game with about 32,000 unique texts.
- **Texts the game builds by code now get translated** (`"NOW: " + place + " (" + ...`, name dictionaries like
  `labels = {"level_anne": "Anne's House"}`): the extras step finds those pieces, they are translated like any text, and
  the dynamic-text hook swaps each piece inside the finished text (table in `zz_fragments.rpy`), only when no English
  word is left uncovered, so sentences are never half-translated. **Fix:** the dynamic-text hook never worked on
  Ren'Py 7.3 and older (no `renpy.translate_string`); it now falls back to `renpy.translation.translate_string`.
- Texts built from name **lists** (`times = ["Morning", ...]`, `weekdays = [...]`) are found as pieces too, and the hook
  now finds texts that reach it **without their tags** (`{color}`, `{image}`) or with spaces at the edges (the hints
  with an icon and a place stayed in English).
- **Glossary: character gender.** Add `@f` (female) or `@m` (male) at the end of a glossary line
  (`Principal Hadle = Directora Hadle @f`) and the AI uses the right gender for titles, articles, adjectives and
  pronouns whenever that character is named or referred to ("the principal", "she"), in translating and in reviewing.
  English does not mark gender, so before it could pick "director" for a woman.
- **Spanish is now Latin American neutral**: the instruction to the AI says to use "tú" and "ustedes" and never
  "vosotros", "os", "vuestro", "-áis/-éis" or "vale" (before, it only said "neutral" and the model sometimes
  wrote Spain Spanish, e.g. "entreteneros"). The selector now reads "Español neutro (Latinoamérica)". Lines already
  translated are not changed; the review step can fix them.
- **Fix (a game that already ships its own translation)**: when the game brought its own Spanish files for part of the
  episodes (inside its `.rpa` or as compiled `.rpyc`), installing ours put a same-named `.rpy` on top of them and
  deleted their `.rpyc`, so that part of the game went back to English. Now ours is installed next to theirs with
  a `zz_app_` prefix and the game's own files are never touched.
- **Fix (a game that ships an EMPTY Spanish template)**: some games include their `tl/Spanish` as the blank template
  Ren'Py generates (every translation empty). The SDK counted it as already translated, so those episodes were never
  generated or translated, and loaded in the game they showed no text at all. The app now recognizes such a template,
  ignores it, generates and translates those files itself, and installs ours over it. Only real translations from the
  game's author are kept (ours goes next to them).
- **Fix (games the current SDK cannot start)**: when a game's scripts have syntax the SDK now rejects (a screen
  parameter without a default after one with a default) the app fixes it in its work copy, and when the SDK still
  cannot start the game (it is a different Ren'Py version) it generates the translation list with the game's own
  engine (the game's .exe). The game itself is never modified.
- The credit file (`zz_credit.rpy`) no longer fails at start-up in a game that does not define `gui.about`.
- **Fix (games from old Ren'Py / Python 2)**: scripts with the old `<>` operator ("not equal") made the SDK stop
  with "invalid syntax" at step 4. The app now rewrites it as `!=` in its work copy only; the game is not touched.

## 1.1.6

- **Fix (false antivirus alerts)**: seven antivirus engines (all but one share the same Bitdefender signature)
  flagged the program as a generic "stealer". The cause was how the API keys were encrypted: a direct call to the
  Windows `CryptProtectData`/`CryptUnprotectData` functions, which is also what password stealers use. The keys are
  still encrypted with the same Windows DPAPI (same scope, same entropy), now through PowerShell's .NET
  `ProtectedData`, so keys saved by older versions are still read and the format did not change. A scan of this
  build shows no detections. Starting the app and saving settings take about half a second longer.

## 1.1.5

- New optional button **"Download my translation…"**: saves a .zip with only the translation installed in the game
  (`game/tl/<language>` plus the app's small `zz_*.rpy` files), without the game, to share with friends or a
  community. It includes `LEEME_PARCHE.txt` with the install steps. Nothing is sent anywhere. Updated Help and
  tutorials.

## 1.1.4

- **License**: from this version the program is free to use but all rights are reserved, and the source code is no
  longer published. This repository now holds only the downloads (Releases), the documentation, issues and
  discussions. Versions 1.0.0 to 1.1.3 were published under the MIT License and stay under it for anyone who
  already has them. There are no functional changes.

## 1.1.3

- **Fix**: the translation credit was not added to games whose "About" text is empty (the Ren'Py template leaves
  `gui.about` blank and the screen only shows "Made with Ren'Py"). On install the app now creates
  `game/zz_credit.rpy`, which sets the credit only when that text is empty. Delete the file to remove it.

## 1.1.2

- **Fix**: texts with several paragraphs shown through `[variable]` (e.g. the history list of a character sheet) stayed
  in English. Ren'Py draws each paragraph as a separate fragment, so the stored whole-block translation never matched.
  On install the app now also writes one entry per paragraph (`zz_dynamic_strings.rpy`), reusing the translation
  already made (no extra API cost). If the translation has a different number of paragraphs than the original, it is
  not guessed.

## 1.1.1

- **Fix**: the app's own `zz_*` files could keep the language name with the wrong capitalization (`spanish` instead of
  `Spanish`) from an earlier run, and installing again copied them over the game, so the extra translations (phone
  messages, character sheets...) went to a language the game never shows. Extras and install now rewrite the language
  name in those `zz_*` files to the exact name before copying. Other people's translation files are never touched.

## 1.1.0

- **Fix (data loss)**: the app launched the Ren'Py SDK against the game with the game's own save folder
  (`%APPDATA%/RenPy/<save_directory>`). With games made with an old Ren'Py (Python 2, e.g. 7.x) the SDK (Python 3)
  rewrote the persistent data (preferences, gallery, seen text) in a format the game cannot read, so the game lost
  them. The SDK now runs with an isolated save folder inside the work folder and never touches the game's data.
  Saved games (`.save`) were never affected.

- "Improve existing translation" now honors the **Simultaneous requests** setting (it ran one batch at a time
  before, ignoring it). Same safeguards as translating: a fatal error or repeated failures stop the job, Cancel only
  waits for batches already sent, and everything reviewed is saved.
- **Faster, cheaper review**: the AI now returns only the lines it corrects (short answers), so each request carries
  twice the lines per batch (up to 100). Lines it does not list count as correct and are remembered. On a 40,000-line
  game this goes from about 1,020 requests to about 370.
- Phrases of one or two words are skipped by default (they almost never have errors); a checkbox includes them.

## 1.0.9

- **Improve existing translation** (new button): asks Gemini or Grok to review every line of an already translated
  game (e.g. a community translation made without context) with its scene, the glossary and the game notes, and to
  fix only real errors. Reviewed lines are cached (`revision.json`, resumable), a readable report is written
  (`revision.txt`) and nothing touches the game until you press "Apply corrections" (backup + verification).
- **Game notes** (new button): per-game context (setting, vocabulary, tone) that is also used when translating.
- Texts that a game shows through `"[variable]"` (character sheet descriptions, histories...) were never translated:
  Ren'Py translates the screen's text, not the variable's content. On install the app now creates
  `game/zz_dynamic_text.rpy` (a `config.replace_text` hook that translates each text fragment right before drawing
  it) and `tl/<language>/zz_dynamic_strings.rpy` (the same translations without the edge line breaks, which the hook
  could not match). No extra API cost. Tested in Ren'Py: `[variable]` texts now show translated.

## 1.0.8

- **Update notice**: on start the app asks GitHub for the latest Release and, if it is newer, shows a notice with a
  "Download" button (it only opens the page; it installs nothing). It can be turned off ("Check for updates on
  start") and there is a "Check for updates" button in "About". Failures are silent; nothing about you or your games
  is sent (the request does reveal your IP to GitHub, like any web visit).

## 1.0.7

- The translation-language field now says it can be typed, and shows the exact language name when the app finds
  the game already has it with another capitalization (e.g. `Spanish`).
- New **"Start over..."** button: clear only the window, restart a game's list (keeps the cache) or delete a game's
  whole work folder (with confirmation). Clearing the game folder now also empties the summary and tables, which
  used to keep showing the previous game.

## 1.0.6

- The translation credit is no longer optional: **"Translated with TraductorRenPy"** (in the translation's language)
  and the project page address are always added at the end of the game's "About" screen. It is skipped only when the
  game has no "About" screen or it is not translated yet. Installing again never repeats it.
- Ren'Py language names are case-sensitive ("Spanish" is not "spanish"). If the game already has the language you
  typed with another capitalization (e.g. a community translation in `tl/Spanish`), the app now uses that exact
  name and says so in the log, instead of creating a parallel language the game never shows.

## 1.0.5

- **Font check** when installing (and a "Game fonts..." button): detects game fonts that do not draw the target
  language's letters (missing glyphs or empty ones, e.g. n-tilde and the opening question mark) and, with your
  permission, writes `zz_fuentes_<language>.rpy` to use another font only with that language. Pure Python reader,
  no extra dependencies.
- Games that already have a translation: the glossary no longer overwrites names that the other translation
  adapted. Only the game title is forced on entries that were already translated.
- Updated Help and tutorials (letters that do not show, games with an existing translation, language names are
  case-sensitive in Ren'Py).

## 1.0.4

- New button **"Retry the lines that failed validation"**: it saves a copy of the cache, removes those lines and
  translates them again with the chosen engine (they used to stay in the cache and were never retried).
- Updated in-app **Help** (what to do when it stops, playing while you translate, advanced settings, adult content,
  undo, the Windows warning) with a button that opens the full tutorial.
- Full **tutorials** as plain text inside the zip: `TUTORIAL.txt` (Spanish) and `TUTORIAL_EN.txt` (English).

## 1.0.3

- Validation now restores the `\n` line breaks at the start or end of a text when the model drops them
  (they were the most common reason for lines being left untranslated). Interior breaks and lost tags are still
  rejected, never guessed.

## 1.0.2

- Plain-text instructions inside the zip (`LEEME.txt` / `READ_ME_FIRST.txt`), including what to do when Windows
  shows "Windows protected your PC". Releases now get a description with the same warning.
- Optional **translation credit**: a line added at the end of the game's "About" screen (empty by default).
- **Notification** (sound, taskbar flash and a window) when a long job finishes or stops.
  Expected errors such as an exhausted daily quota now show a clear message instead of a technical trace.
- Remaining-time estimate uses the **recent pace** instead of the overall average.
- **Simultaneous requests** (advanced, for paid accounts): several batches at once, with a shared pause when the
  service asks to wait. Default 1 (unchanged behavior).
- Sharper icon at small sizes (every edge aligned to the pixel grid) and a 1024 px logo.

## 1.0.1

- Changing the interface language now offers to restart the application by itself (it waits if a job is running).
- New window and `.exe` icon (a white "T" on a blue tile with a text strip, with sizes for every screen scale).
  The window no longer shows the default Tk feather.
- "Support the project" now opens the donation form directly instead of the full Ko-fi page.
- "Give feedback" button, linked to the repository Discussions.

## 1.0.0

First public release.

- One-button automatic mode, guide list with remembered progress, manual step-by-step buttons.
- Engines: Gemini, Grok (xAI), Microsoft Translator; per-game glossary; scene context; response splitting and
  retries; free-tier rate-limit handling; cache by English text.
- Extraction of scripts from `.rpa` (RPA-2/3), decompilation with bundled unrpyc, `tl` generation with the Ren'Py SDK.
- Detection of unmarked texts (`renpy.input`, screen `text`/`textbutton`, notifications…).
- Reuse of earlier translations and community patches (by id and by text), `q=` artifact cleanup.
- Validation (tokens, quotes, tags) with automatic tag repair; backups; post-write verification.
- 8 target languages and any other Ren'Py language name; English and Spanish interface.
- Optional dialogue-box tweaks in a separate file (including a softened copy of custom `screen say`).
- "Report a problem" (opens a pre-filled GitHub issue with a sanitized diagnostic you review first) and "Give feedback"
  buttons; they appear once the project URLs are set.
- API keys stored encrypted (Windows DPAPI). Automatic Ren'Py SDK detection. Windows `.exe` build script.
