# A Level Recall — notes for Claude

Umar's flashcard app for Cambridge A Level revision (Nov 2027 series). It's a static, installable
web app served by GitHub Pages from this repo. Umar uses it on his Samsung phone, installed to the
home screen; it works offline.

## How it works

- `decks/index.json` lists the decks. `decks/<deck>.json` holds that deck's cards.
  **These are the files to edit when Umar asks for cards to be added, changed or removed.**
- Progress (spaced repetition), settings and any cards Umar makes on his phone are stored in his
  phone's browser (localStorage). Claude can't see them unless Umar pastes them into chat.
- `sw.js` caches everything for offline use. Decks are fetched network-first, so card changes show
  up next time he opens the app online (GitHub Pages can take a few minutes to update).
- **When you change any app file (`index.html`, `style.css`, `app.js`, `sw.js`, icons, vendor),
  bump `VERSION` in `sw.js` and `APP_VERSION` in `app.js` together.** Deck edits need no bump.

## Card format

```json
{ "id": "phy-0013", "topic": "Kinematics", "kind": "general", "front": "Question", "back": "Answer" }
```

- `kind` (Physics, Chemistry, Biology decks): `"definition"` for definitions and "state" questions
  (Define…, State… law, What is meant by…, What is X?) or `"general"` for everything else (explain,
  describe, formulas, calculations, conditions). The app splits each topic into **Definitions** and
  **Standard answers & formulas** using it (Umar asked for this on 2026-11-20). Always set it on new
  cards. The Chem 9701 · All Definitions deck is kept as its own deck and isn't split.
- `kind: "circle"` puts a card in a third part, **Circle link (shadow)** (SHM as the shadow of circular
  motion). Used for the Oscillations reference-circle cards `phy-0113`–`phy-0120` (Umar asked 2026-12-09).
- When Umar asks for Chemistry topic cards (e.g. Equilibria), include that topic's definitions as
  `"kind": "definition"` cards in `chemistry.json` too, even if they repeat cards in the All Definitions
  deck. He wants them in both places (2026-11-20).

- `id` must be unique and must never change once published, because progress is keyed on it.
  Number new cards after the highest existing id in that deck: `phy-` Physics, `che-` Chemistry,
  `bio-` Biology, `chd-` Chem 9701 · All Definitions (deck `chem-definitions`, every syllabus definition, `chd-0001`–`chd-0095` as of 2026-11-20). `phd-` Physics 9702 · All Definitions (deck `phy-definitions`, every AS + A Level define/state outcome, `phd-0001`–`phd-0145` as of 2026-11-20). For a new deck, pick a short prefix and add the deck to `decks/index.json`
  (`id`, `name`, `code`, `color` from yellow, green, pink, blue, orange, lavender, `file`).
- Never reuse a deleted card's id. Retired so far (starter cards Umar asked to remove on 2026-10-20):
  `phy-0001`–`phy-0012`, `che-0001`–`che-0012`, `bio-0001`–`bio-0010`. Always number from the
  highest id currently in the deck file (as of 2026-10-20 Biology runs `bio-0011`–`bio-0117`;
  as of 2026-11-13 Chemistry runs `che-0013`–`che-0103`; as of 2026-12-09 Physics runs `phy-0013`–`phy-0120`).
- Umar wants to make his own cards or ask for specific ones: don't add cards he hasn't asked for.
- Text supports `**key words**` (shown highlighted, like mark-scheme key words), line breaks (`\n`),
  maths with KaTeX between `$...$` (inline) or `$$...$$` (own line), and chemistry with mhchem
  (`$\ce{H2SO4}$`, `$\ce{N2 + 3H2 <=> 2NH3}$`). Remember to escape backslashes in JSON (`\\dfrac`).
- `topic` should use the Cambridge syllabus topic name.
- The app groups each subject into topics (Subject → Topic → cards). Topics are ordered by the syllabus
  number in the label on the last line of the front (e.g. `Formula · 18.2`, `Conditions · A Level 32.2.1`),
  so always end the front with that label and keep `topic` spelled exactly the same across cards.

## Content rules

- Syllabuses: Physics 9702, Chemistry 9701, Biology 9700 (Cambridge International A Level).
- Accuracy matters a lot: use Cambridge syllabus/mark-scheme wording for definitions, double-check
  every fact, unit and equation, and flag exam traps or common misconceptions on the back.
- Keep each card to one question/idea. Answers should read like a mark-scheme answer with key words bolded.
- Umar asked for dense cards that get the most out of each one (2026-10-20): one card per syllabus
  question, with every mark point numbered on the back, plus worked examples, a short memory hook
  and "Trap:" lines where useful. The Biology Ch 1–5 cards (from his notes PDF) follow this pattern.
- Long formulas: put fractions in `$$...$$` on their own line and keep them narrow enough for a
  360px-wide phone screen; two inline `\dfrac`s on consecutive lines overlap.
- Use simple notation; avoid unnecessary Greek letters.

## Cards Umar made on his phone

In Settings, "Copy my cards for Claude" produces JSON with `"type": "my-cards"` and cards whose ids
start with `my-`. To merge them: add each card to the right deck file **keeping its `my-…` id
unchanged** (so his progress carries over; the app then removes the phone copy automatically).
If a card uses a deck id starting with `my-` that isn't in `decks/index.json`, add that deck too.
Check the content for accuracy before merging and tell Umar about anything you corrected.

## Checking changes

- Validate JSON: `python3 -m json.tool decks/physics.json > /dev/null`
- Check ids are unique across all decks before committing.
- Commit with a clear message and push to `main`; GitHub Pages deploys automatically.
