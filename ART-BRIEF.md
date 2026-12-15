# Art brief: "Periodic Pursuit!" (CHEM 3A and 1A detective chase)

Paste this whole file into ChatGPT. Make **one image per request**, so each one comes out clean. Start with Image 1 (the logo). Once you like it, say "same style as the logo" on every later request so the set matches.

## The game

Periodic Pursuit! is a free study game for introductory and general college chemistry. It is a friendly detective chase:

- A gang of raccoons called the **Free Radicals** steals things from a chemistry department.
- The thief escapes on a little train, the **Electron Express**, which stops at every element of the periodic table.
- The student asks witnesses for clues, taps the right element on a periodic table map, and runs lab tests (flame test, litmus paper, a light-bulb conductivity tester) on a sample the thief left behind.
- Each raccoon always carries one household chemical. The lab tests show which raccoon it was.
- Catch all 10, then catch the ringleader, **The Catalyst**.

It is original. Do **not** copy the look, characters or logo of any existing game, film or show. No trench coats and no wide-brimmed fedora hats on anyone.

## The characters (draw them the same way every time)

- **The Free Radicals (the thieves):** small, round, cute cartoon raccoons standing upright. Gray fur, the natural black raccoon eye mask, a striped tail, a small sly smile. Each wears a **white lab coat that is a little too big** and carries **one item** (listed below) that shows which chemical it is. Mischievous, never scary. No weapons.
- **The Catalyst (the ringleader):** a taller, slimmer raccoon with **silver-white fur** and the same black eye mask, wearing a **deep purple lab coat** with a gold collar, holding a **glowing gold flask**. One eyebrow raised, very pleased with itself. Grand cartoon villain, not frightening.
- **The Electron Express:** a short, rounded, toy-like train engine in **teal with coral-red trim**, with one small **electron (a yellow dot on a ring)** orbiting its smokestack.

## Style (match the other ItsDrDan games)

- A round badge: a circle with a **soft gold ring border**. The background outside the circle must be **transparent**.
- Flat, friendly cartoon illustration with **clean, dark outlines** and soft pastel colors. No photorealism and no 3-D rendering. Simple white shine dots are fine.
- Inside the circle: a **pale sky-blue to cream** background.
- **No words, letters, numbers or chemical formulas anywhere in the image.** (Blank periodic-table boxes are fine.)
- Square image. It will be shown small (about 40 to 100 px), so keep it simple and readable at that size.
- Export as a PNG with a transparent background, at least 1024 × 1024.

## Image 1: the logo (most important)

A big **magnifying glass** with a dark blue handle, held over a few rows of **blank pastel periodic-table boxes** (blue, green and yellow squares with rounded corners). Inside the lens, one **raccoon in a lab coat** is caught mid-tiptoe, looking back over its shoulder. A dotted coral-red trail of small paw prints crosses the boxes behind it. Gold ring border, transparent outside.

File name: `logo.png` (this is also the Study Hub logo)

## Images 2–11: the 10 suspects (head-and-shoulders mugshots, same badge style)

Each is one Free Radical raccoon facing forward, holding its item up near its chin. Give each a slightly different look (ear shape, eyebrow, fur shade) so they are easy to tell apart. Use the background tint listed.

2. **Sal Tee** (table salt): holds a glass **salt shaker**. Pale yellow background. File: `sus-nacl.png`
3. **Kay Cee** (salt substitute): holds a salt shaker with a **lilac-purple cap**, and wears a small lilac bow tie. Pale lilac background. File: `sus-kcl.png`
4. **Icy Cal** (sidewalk ice melt): wears a knit winter hat and scarf, holds a **scoop of white pellets**, a few snowflakes around. Pale orange background. File: `sus-cacl2.png`
5. **Sue Crose** (table sugar): holds a **sugar cube** in each paw, with a sweet, innocent smile. Pale pink background. File: `sus-sugar.png`
6. **Lyme Stone** (chalk, limestone): dusty with white chalk, holds a **stick of chalk** and a small gray rock. Pale gray-green background. File: `sus-caco3.png`
7. **Ash Soda** (washing soda): holds a **box of laundry powder** (no label), with a few soap bubbles floating. Pale blue background. File: `sus-na2co3.png`
8. **Muriel Attic** (hydrochloric acid): wears safety goggles pushed up on her forehead, holds a **glass bottle with a red stopper**. Pale red background. File: `sus-hcl.png`
9. **Vinny Garr** (vinegar): wears a small chef's hat, holds a **cruet of clear vinegar**. Pale amber background. File: `sus-acetic.png`
10. **Lyla Lye** (lye, drain cleaner): wears thick rubber gloves, holds a **plunger** like a staff. Pale teal background. File: `sus-naoh.png`
11. **Mona Ammon** (ammonia window cleaner): holds a **spray bottle** and a squeegee, one sparkling clean window pane behind her. Pale sky-blue background. File: `sus-nh3.png`

## Image 12: The Catalyst

Head-and-shoulders portrait of The Catalyst as described above, filling the circle, with a **deep purple background** and a few small gold sparkles. File: `sus-boss.png`

## Images 13–16: scenes (same badge style)

13. **Detective Training:** a detective's desk seen from above: a magnifying glass, a notebook with blank lines, and a small rack of three test tubes. Calm green background. File: `mode-train.png`
14. **Case Files:** an open manila folder with a paper-clipped raccoon paw print card and a red string leading off the edge. Pale blue background. File: `mode-case.png`
15. **Chief's Challenge:** a gold police-style star badge with a blank center, next to a red emergency light. Pale coral background. File: `mode-chief.png`
16. **The Electron Express:** the teal train as described above, crossing a bridge made of blank periodic-table boxes. File: `train.png`

## Images 17–18: two badges

17. **Full Case Book:** a closed leather case book with ten small raccoon paw-print stamps on the cover. File: `badge-book.png`
18. **Caught the Catalyst:** the glowing gold flask, now sitting inside a glass evidence jar with a ribbon. File: `badge-boss.png`

## After the pictures are made

1. Convert each PNG to WebP at 256 × 256 (the logo also at 512 × 512) and put them in `assets/`.
2. In `index.html`, add each suspect id that now has a picture to the `ART` list near the top (`const ART=['nacl','kcl', …];`). The lineup and Case Book then show the mugshot instead of the raccoon emoji.
3. Copy `logo.webp` to `games/assets/games/periodicpursuit.webp` and add `"logo": "assets/games/periodicpursuit.webp"` to the game's entry in `games/data/hub.js`.
4. The mode tiles, train and badge pictures are not wired in yet: say when they exist and they can be added to the mode cards and badge list.
