# Periodic Pursuit! (CHEM 3A and CHEM 1A detective chase)

A detective chase across the periodic table. Live at https://itsdrdan.github.io/periodicpursuit/

Current version: 1.10

- v1.10: ☢️ Decay Chase, a new line for CHEM 3A Chapter 14 (shown for CHEM 3A only). The stolen sample is radioactive: at each of 4 stops a radiation detector gives the nuclear equation with the product missing, and the student taps the new element and picks its mass number. Real decays only, and the two kinds of case take turns: 4-stop stretches of the three natural decay series (alpha and beta, on a strip of elements 81 to 92), then light isotopes (beta, positron emission, electron capture, on the usual map; same isotope lists as Nuclear Glow Up!). Wrong answers get a reason for the element and for the mass number separately. 💡 Hint adds the shared class method card (`nuc.decayTypes` from `games/brand/methods.v1.js`) and the lesson video. Lab tests, the arrest, scenes and second chance work as in other cases. In decay-series cases each stop starts with a 🛡️ shield test: the detector cannot name the particle, so the student puts paper, aluminum or lead in front of a Geiger counter, reads the count and says alpha, beta or gamma (numbers and rules from Nuclear Glow Up!'s Shield Lab and the class card `nuc.shielding`; a wrong call costs 2 hours and gets a reason). New skills in the report: Alpha decay, Beta decay, Positron emission, Electron capture, Shielding. New badge: ☢️ Decay Detective. `audit()` checks that every decay balances and each chain links up.

- v1.9: painted scene art (ART-BRIEF Set 2, 11 pictures in `assets/`: `sc-*.webp`, `bg-*.webp`, `stamp-paw.webp`).
  - The scenes keep the same SVG scene player and timings; the code-drawn station, train, thief and tunnel are replaced by `<image>` cut-outs (`IM`, `BG`, `ENG`, `CAR`, `thiefArt`). Backgrounds are drawn 1.7 times larger (544 x 340 in a 320 x 200 view) so the door and tunnel mouth match the thief and train; the track is at y 120 to 131 and wheels sit at `TY` = 127.
  - A spinning `sc-wheel` sits over each painted wheel; the thief switches from the tiptoe picture to two running pictures (`tf-s`, `tf-a`, `tf-b`); the chase background scrolls as two copies (`sc-bgs`).
  - Still drawn in code: smoke puffs, headlamp beam, eyes in the car window, lit door, alarm glow, the station sign with the element on it, paw prints.
  - The map engine and the Passport stamps use the painted engine and paw stamp.
- v1.8: more chemistry.
  - **New clue types.** Both classes: isotope symbols (`isosym`: the bottom number is the atomic number). CHEM 1A only: ionization energy down a group (`ie`), electronegativity across a period (`en`), and atomic radius down a group (a second form of `radius`). Group 13 is left out of the down-a-group trends (Ga is out of line with Al), ionization energy is never compared across a period, and electronegativity is never compared down a group, so no clue rests on an exception. Noble gases are left out of electronegativity.
  - 🎯 **Skill Drill** mode (`drillPlan`, `drillTypes`, `#drillRow` fold-out list of skill buttons): the student picks one skill from a list and gets 3 stops, no clock, each with a clue on that skill. Skills missed before are marked 🔁. The picked skill is the first clue, so the tracked topic is that skill. No opening scene in a drill.
  - `ART-BRIEF.md` has a Set 2 (side-view cut-outs and backgrounds for the scenes). Not made yet.
- v1.7: two more scenes and a passport.
  - 🛂 **Passport** (`renderPass`, `stampIt`, `J.stamps`): every element the student tracks the thief to without 👀 Show answer is stamped on their own small periodic table. Sets = a whole period or group of the class map (26 elements in CHEM 3A, 34 in CHEM 1A). Three new badges: Frequent Traveler (10 stamps), Full Set, Whole Table. Wrong trips first do not block a stamp; Show answer does.
  - 🚉 **Arrival scene** (`cutArrive`, `arriveArt`): after a right trip the train pulls in under a station sign with the element on it, paw prints appear on the platform, and a STAMPED! mark lands when the stamp is new. About 2 seconds, skipped with a tap.
  - 🚇 **Got-away scene** (`cutAway`): when the clock runs out the train carries the thief into a tunnel, then the usual explanation shows.
  - All of it is off with scenes off, in ♿ Support, with reduced motion and in Present to class. Stamps still count there.
- v1.6: scenes, animations and sound, all for show only (no change to answers, the clock or tracking).
  - 🎬 **Opening scene** for each case (`cutOpen`): a night station drawn in code as one side-view picture (`sceneArt`): the thief slips out of the building, the alarm lamp flashes, the thief runs to the train car, and the Electron Express pulls out with its wheels turning. Typed captions. The full scene plays the first time in each mode; after that a 2 second shot of the train at full speed. Tap the scene or Skip to end it. No scene on page load.
  - 🚆 **Travel animation** (`fxTravel`): a small side-view engine rides a track laid under the row to the element that was picked, then the pick is checked (a ? pops up at a wrong stop).
  - 🚨 **Arrest scene** (`cutArrest`): spotlight, mugshot and a CAUGHT! stamp; The Catalyst also gets the evidence jar. A wrong suspect card shakes.
  - Game feel: witness lines type out, the clock chip ticks when hours come off, buttons press in.
  - 🔇 **Sound** button (off by default, three settings: off, sound effects, effects + chase music). Everything is made in code with Web Audio (`SND`); the tune is an original 32-step loop.
  - Scenes and animations are off in ♿ Support, with the reduced-motion setting, in Present to class, and when 🎬 Scenes is turned off under More tips. The scene box is in the page flow (not a fixed overlay) so it works inside Canvas.
- v1.5: painted art. 19 pictures in `assets/` (256 px WebP, logo also 512 px): the logo, 10 suspect mugshots, The Catalyst, three mode pictures, the Electron Express and two badges. They show in the header, the lineup (now on phones too), the Case Book, the arrest message, the mode cards (Detective Training, Case Files, Chief’s Challenge, The Ringleader), the Travel button and the Full Case Book and Caught the Catalyst badges. Daily Case and Cold Cases keep their emoji. `ART`, `MODE_ART` and `pic()` near the top of the script control this.
- v1.4: two additions, and the game is now in the question bank skill map.
  - 🔁 **Second chance.** After a wrong trip, the next stop marks one witness 🔁: a free clue on the skill that was missed (an existing witness with that skill, or a fourth witness added for it). Hearing it and travelling right on the first try wins back the 4 hours and counts as a right answer for that skill. If the skill cannot apply to the next element, the next missed skill is tried, or it carries to the stop after (`C.again`, `againClue`).
  - 🔢 **Number clues.** Two new clue types, both courses, never in Detective Training: `pne` (an ion’s electrons and charge, sometimes with neutrons as extra information, give the protons) and `avgmass` (two real isotope masses and percents give the average atomic mass on the map; 11 elements in `ISO2`, checked by `audit()`).
  - `questionbank/skills.json` lists the six modes (chapters 3A-2 and 1A-2).
- v1.3: three additions.
  - **Why-not list.** A wrong trip now lists every clue the student has heard, marked ✗ with the reason the picked element fails it or ✓ when it fits. A wrong arrest does the same for every lab test. Every failed clue or test counts as a miss for that skill (before, only the first one did).
  - ♿ **Support mode** (button next to Tour, or `?dsps=1`): larger text, no clock in any case, and a 🔊 Read aloud button that reads the clues heard so far, the lab question or the test results. Stored in `ui.easy`. Copied from Mole-ky Way!.
  - 📋 **Instructor view** (`?teach=<class code>`), copied from Mole-ky Way!: this week and the three before it from the class board (nicknames and weekly XP only), plus student links. It writes nothing. The board cannot hold skills, so the per-skill view is the Professor Hub link; for that, each stop is now logged to track.js under a skill name (the missed clue, or the first clue when right) and each lab question under its test.
- v1.2: three reasons to come back.
  - 📋 **Case report and 🧊 Cold Cases.** The game now keeps right and wrong counts for every clue type and lab test (`J.sk`). A miss is a wrong trip that breaks a clue the student heard, a wrong first answer to a lab question, a wrong arrest that breaks a test result, or Show answer. Every case ends with a report of the skills missed. Cold Cases (Practice, 3 stops, no clock) builds its clues from the missed skills and asks for the missed lab tests; with no misses it uses the skills practiced least. A miss adds 2 to a skill's practice debt and a right answer pays back 1, so a skill leaves Cold Cases after it is answered right about twice.
  - 📅 **Daily Case.** One 4-stop, 36-hour case a day, the same for everyone in the same course (the random generator is seeded with the date). Solving it without Show answer gives +20 XP and a day streak. It can be replayed for practice; only the first solve counts.
  - 📋 **Detective's Log** and 🏆 **class board**, both copied from Mole-ky Way!. The log shows this week's tally (Daily Cases, cases closed, questions, first-try answers, XP), a 15-character proof-of-practice code tied to the name the student types, and a skill report. Nothing in the log is sent anywhere. An instructor sets a weekly goal with a link, `?goal=daily3`, `?goal=cases5`, `?goal=xp300` or several joined by commas (`?goal=off` clears it), and checks a code under "Instructor: check a code". The check is a light one: it stops typos and casual guessing, not a student who reads the page source. The class board is opt-in: a class code (2 to 9 characters) and a nickname show the class top 10 by XP this week, with a team goal (200 XP per detective, at least 1,000). Only the class code, nickname and weekly XP are sent, to the Class Game Firebase project under `mwboards/pp-<class>/<week>/<uid>`. The `pp-` in front keeps these boards apart from Mole-ky Way!'s and uses the rules already published (`finalexam/tools/firebase-rules.json`). A class link fills in the code: `?class=drdan`. `?net=local` keeps the board in the browser for tests.
  - Reset progress keeps the week's tally and the board entry.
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
