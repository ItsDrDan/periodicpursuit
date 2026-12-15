# Periodic Pursuit! (CHEM 3A and CHEM 1A detective chase)

A detective chase across the periodic table. Live at https://itsdrdan.github.io/periodicpursuit/

Current version: 1.1

- v1.1: three additions.
  - 🧪 **Crime lab bench.** The lab reports are gone. The thief leaves a sample at each stop (up to 4), with enough for one test: add water, conductivity bulb, litmus, flame test or acid drop. The student picks the test, watches a small animated bench, then answers what the result means (wrong picks get the rule and another try). At the arrest, more tests can be run for 2 hours each (free in training). An arrest that fits every test run so far, but is wrong, says to run another test. Bulb and litmus on a sample that will not dissolve report that instead. Detective Training shows how many suspects still fit. Stats topic: Lab tests.
  - 📒 **Case Book.** Every thief caught without Show answer is filed with all five test results. Thieves not yet caught come up more often. Catching all 10 opens **The Ringleader**: a 6-stop, 44-hour final case against The Catalyst, who is disguised as one of the gang. Two new badges.
  - 🎨 **Art brief** (`ART-BRIEF.md`): ChatGPT prompts for the logo, the 10 suspects, The Catalyst and the scenes. Pictures are off until they exist: add a suspect id to `ART` in `index.html` once `assets/sus-<id>.webp` is in the repo.
- v1.0: first version. Three modes (Detective Training, Case Files, Chief's Challenge), CHEM 1A (default) and CHEM 3A.

## How it plays

A masked raccoon from the Free Radicals gang steals something from the chemistry department and rides the Electron Express from element to element.

- **The chase:** at each stop, three witnesses each give one clue about the next element. The student taps the one element that fits all the clues on a periodic table map (main-group elements; CHEM 3A uses Periods 1–4, CHEM 1A uses Periods 1–5).
- **Clues:** period, group or family, valence electrons and Lewis dots, protons, mass number and neutrons, atomic mass, ion charge, ionic formulas, noble-gas electron counts, metal/nonmetal/metalloid, state, diatomic. CHEM 1A adds configurations, unpaired electrons and atomic radius.
- **The crime lab:** the thief leaves a sample at each stop. The student runs one test on it (add water, conductivity bulb, litmus, flame test, acid drop) and says what the result means. At the last stop the student picks the thief from 10 suspects, each carrying one substance.
- **Clock:** on the clock, a witness costs 1 hour, a trip 3, a wrong trip 4, a wrong arrest 3, an extra lab test at the arrest 2. Detective Training has no clock.
- **Feedback:** a wrong pick names the clue that element or substance fails. A right one explains every clue. Hints are free; Show answer earns no point, and that case does not count toward rank.

## Files

- `index.html`: the whole game (standalone). Built from `Study Games/game-template.html`; loads the shared `chemparse.v2.js`, `tour.v2.js`, `games/track.js`, `present.js`, `icons.js`, `embed.js` and `party.v1.js`.
- `ART-BRIEF.md`: prompts for the painted art.
- `meta.json`: catalog entry and the reusable pieces (`provides`).

## Checking it

Open the page and run `audit()` in the browser console. It builds 300 cases for each mode and course and checks that every set of clues fits exactly one element, the five lab tests together single out every suspect, every lab question has its answer among the choices, and every wrong choice has a reason.

## Where the chemistry lives

- `ALL`: element data (Yellow Sheet masses). `cluesFor` builds the clues; `pickClues` picks 3 that fit one element.
- `SUS`: the 10 suspects and their test results. `TESTS`, `evidenceFor`, `interp` and `benchSVG` run the crime lab; `renderBook` draws the Case Book.
- `mcLeg` and `mcSus`: multiple-choice forms of both question kinds, used by Present to class.
