# Periodic Pursuit! (CHEM 3A and CHEM 1A detective chase)

A detective chase across the periodic table. Live at https://itsdrdan.github.io/periodicpursuit/

Current version: 1.0

- v1.0: first version. Three modes (Detective Training, Case Files, Chief's Challenge), CHEM 1A (default) and CHEM 3A.

## How it plays

A masked raccoon from the Free Radicals gang steals something from the chemistry department and rides the Electron Express from element to element.

- **The chase:** at each stop, three witnesses each give one clue about the next element. The student taps the one element that fits all the clues on a periodic table map (main-group elements; CHEM 3A uses Periods 1–4, CHEM 1A uses Periods 1–5).
- **Clues:** period, group or family, valence electrons and Lewis dots, protons, mass number and neutrons, atomic mass, ion charge, ionic formulas, noble-gas electron counts, metal/nonmetal/metalloid, state, diatomic. CHEM 1A adds configurations, unpaired electrons and atomic radius.
- **The arrest:** a lab report at each stop (solubility, conductivity bulb, litmus, flame test, fizz with acid, metal or only nonmetals) describes the thief's substance. At the last stop the student picks the thief from 10 suspects, each carrying one substance.
- **Clock:** on the clock, a witness costs 1 hour, a trip 3, a wrong trip 4, a wrong arrest 3. Detective Training has no clock.
- **Feedback:** a wrong pick names the clue that element or substance fails. A right one explains every clue. Hints are free; Show answer earns no point, and that case does not count toward rank.

## Files

- `index.html`: the whole game (standalone). Built from `Study Games/game-template.html`; loads the shared `chemparse.v2.js`, `tour.v2.js`, `games/track.js`, `present.js`, `icons.js`, `embed.js` and `party.v1.js`.
- `meta.json`: catalog entry and the reusable pieces (`provides`).

## Checking it

Open the page and run `audit()` in the browser console. It builds 300 cases for each mode and course and checks that every set of clues fits exactly one element, every set of lab reports fits exactly one suspect, and every wrong choice has a reason.

## Where the chemistry lives

- `ALL`: element data (Yellow Sheet masses). `cluesFor` builds the clues; `pickClues` picks 3 that fit one element.
- `SUS`: the 10 suspects and their test results. `evidenceFor` and `pickEvidence` build the lab reports.
- `mcLeg` and `mcSus`: multiple-choice forms of both question kinds, used by Present to class.
