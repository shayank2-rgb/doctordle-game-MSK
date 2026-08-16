# Doctordle: Back & Upper Limb

A Wordle-style clinical anatomy game. You get a vignette one clue at a time and name the anatomical structure — nerve, muscle, artery, space, bone or joint.

Open the GitHub Pages link for this repository to play.

## How it works

Six clues, six guesses. Every wrong guess unlocks the next clue. Clue 1 is vague, clue 6 is nearly a giveaway.

A badge above the clues tells you what *kind* of structure the answer is (Nerve, Muscle, Artery, Vein, Lymphatic, Space, Bone, Joint), so you aren't guessing blind across categories. You can also drill one set at a time.

103 cases: 32 nerve, 39 muscle, 10 artery, 3 vein, 1 lymphatic, 8 space, 7 bone, 3 joint. Weighted toward the clinical pattern that gets tested most — stab wound, gunshot wound, fracture, or "this muscle is knocked out, which nerve is it?"

## Editing or adding cases

Everything lives in **`cases.csv`**. One row per case. You can edit it in Excel or Google Sheets — save/export as CSV and re-upload it here. No code changes needed.

| Column | What goes in it |
|---|---|
| `answer` | The structure being asked for, e.g. `Axillary nerve`. This is what shows in autocomplete. |
| `category` | One of: `Nerve`, `Muscle`, `Artery`, `Vein`, `Lymphatic`, `Space`, `Bone`, `Joint`. Anything else shows as an unstyled badge. |
| `topic` | `Lecture 1` or `Lecture 2`. Drives the filter buttons. |
| `accepted_answers` | Other spellings that should count as correct, **separated by semicolons**, e.g. `axillary; axillary n; circumflex nerve`. Don't use commas here. |
| `clue_1` … `clue_6` | The six clues, vague to obvious. |
| `explanation` | Shown after the case ends. |
| `high_yield` | The one-line takeaway in the blue badge. |

Capitalization, extra spaces, trailing periods, and a leading "the" are all forgiven when checking a guess — so you don't need an alias for `the axillary nerve.`

To add a third set, add a filter button in `index.html` (search for `filter-bar`) and give those rows a new `topic` value.

## Files

- `index.html` — the whole game: layout, styling, and logic in one file. No build step, no dependencies.
- `cases.csv` — the case bank.

## Notes

- The CSV parser is built into `index.html` rather than loaded from a CDN, so the page can't hang on "Loading cases…" if an external script is slow or blocked.
- `index.html` must be served over http/https to read the CSV. Opening the file directly from your hard drive won't work — use the GitHub Pages link.
