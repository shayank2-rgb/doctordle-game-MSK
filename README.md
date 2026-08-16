# Doctordle: MSK Anatomy

A Wordle-style clinical anatomy game built from two lectures:

- **MSK01** — Back & Upper Limb I (Dr. Bagian, 8/11)
- **MSK04** — Upper Limb II (Dr. Bagian, 8/12)

**Play it here:** https://shayank2-rgb.github.io/doctordle-game-MSK/

## How it works

You get a clinical vignette one clue at a time and name the anatomical structure. Six clues, six guesses — every wrong guess unlocks the next clue. Clue 1 is vague, clue 6 is nearly a giveaway.

A badge above the clues tells you what *kind* of structure the answer is (Nerve, Muscle, Artery, Vein, Lymphatic, Space, Bone, Joint), so you aren't guessing blind across categories. You can also filter to one lecture at a time.

103 cases: 32 nerve, 39 muscle, 10 artery, 3 vein, 1 lymphatic, 8 space, 7 bone, 3 joint.

## Editing or adding cases

Everything lives in **`cases.csv`**. One row per case. You can edit it in Excel or Google Sheets — just save/export as CSV and re-upload it here. No code changes needed.

| Column | What goes in it |
|---|---|
| `answer` | The structure being asked for, e.g. `Axillary nerve`. This is what shows in autocomplete. |
| `category` | One of: `Nerve`, `Muscle`, `Artery`, `Vein`, `Lymphatic`, `Space`, `Bone`, `Joint`. Anything else shows as an unstyled badge. |
| `topic` | `MSK01` or `MSK04`. Drives the lecture filter buttons. |
| `accepted_answers` | Other spellings that should count as correct, **separated by semicolons**, e.g. `axillary; axillary n; circumflex nerve`. Don't use commas here. |
| `clue_1` … `clue_6` | The six clues, vague to obvious. |
| `explanation` | Shown after the case ends. |
| `high_yield` | The one-line takeaway in the blue badge. |

Capitalization, extra spaces, trailing periods, and a leading "the" are all forgiven when checking a guess — so you don't need an alias for `the axillary nerve.`

To add a lecture beyond MSK01/MSK04 you'd also add a filter button in `index.html` (search for `filter-bar`).

## Files

- `index.html` — the whole game: layout, styling, and logic in one file. No build step, no dependencies.
- `cases.csv` — the case bank.

## Notes

- The CSV parser is built into `index.html` rather than loaded from a CDN, so the page can't hang on "Loading cases…" if an external script is slow or blocked.
- `index.html` needs to be served over http/https to read the CSV. Opening the file directly from your hard drive won't work — use the GitHub Pages link above.
- The MSK04 handout has a typo: its muscle table swaps the DIP/PIP labels for flexor digitorum superficialis and flexor digitorum profundus. The insertions give it away — FDS reaches the *middle* phalanges (so it flexes PIP), FDP reaches the *distal* phalanges (so it flexes DIP). Those two cases flag this in their explanations.
