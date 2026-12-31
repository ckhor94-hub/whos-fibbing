# Original PerDiem Hearsay clues and rules — catalogue and audit of Who's Fibbing standard mode

Compiled 31 December 2026.

## Sources

- Original game page source, https://perdiem.games/hearsay (downloaded 31 Dec 2026). Its inline JavaScript contains the clue makers (`MAKERS`), rule definitions (`RULES`), weekday configuration (`DAYS`) and generator. Templates below are taken from that source, so they are the forms the original can generate, not just forms seen on particular boards.
- Original guide, https://perdiem.games/guides/hearsay (fetched 31 Dec 2026), for its published examples.
- Concrete boards observed earlier (19, 26 and 27 Dec 2026) are consistent with the source templates; this catalogue relies mainly on source + guide.
- Our game: `index.html` in this repository (`HearsayCore`, `standardBuilders`, `makeRules`), plus a generated sample of 1,000 standard puzzles (200 seeds × 9/12/15/18/20 people) enumerated 31 Dec 2026 to confirm which forms actually occur.

Notation: `<Name>` a person's name, `N` a number, `row R` / `column C` a line, `<jobs>` a plural job name (cooks, pilots, nurses, guards, coders, judges, farmers, singers, clerks). The original spells "neighbor/neighbors" (American). A clue's Truth line is what the game shows after the speaker is marked a liar: the exact negation.

Important generator fact that shapes every form below: in the original, an honest speaker's clue is built from the true board, and a liar's clue is built from a slightly perturbed board (each person flipped with probability 0.14, at least one flip) and then kept only if it is false on the real board. So a liar's count clue is a count that was true of a nearby board, not an arbitrary wrong number, and every clue text is unique within a puzzle (`seen` set).

## 1. Original clue forms (13 types)

Weights are the base type weights; weekday tiers multiply them (see §4).

### 1.1 neighbors (weight 5, tier 1)
Target person is the speaker with probability 0.6, otherwise a "picked cell" (55% a neighbour of the speaker, else anyone). Count is honest or liar neighbours with equal probability. Neighbours include diagonals.

- Zero: `None of my neighbors are liars.` / `None of <Name>'s neighbors are honest.`
- One: `I have exactly 1 liar neighbor.` / `<Name> has exactly 1 honest neighbor.`
- More: `I have exactly N liar neighbors.` / `I have exactly N honest neighbors.` / `<Name> has exactly N liar neighbors.`
  - Note the source says "exactly N **liar** neighbors" (adjective), although the guide's example says "I have exactly 2 liars as neighbors."
- There is **no** "All of my neighbors are …" form: if every neighbour is a liar, the clue still says "I have exactly N liar neighbors."
- Truth lines: zero → `At least one of my neighbors is a liar.` / `At least one of <Name>'s neighbors is honest.`; otherwise → `I don't have exactly N liar neighbors.` / `<Name> doesn't have exactly N honest neighbors.` (contractions, curly apostrophe).

### 1.2 line (weight 3, tier 1)
Random row or column (50/50), honest or liar count (50/50). The speaker may be inside the line; nothing prevents it.

- Zero: `There are no liars in row R.` / `There are no honest people in column C.`
- One: `There is exactly 1 liar in column C.` / `There is exactly 1 honest person in row R.`
- More: `There are exactly N liars in row R.` / `There are exactly N honest people in column C.`
- Count can equal the line size (e.g. "There are exactly 3 honest people in row 3" on a 3-person row, from the original's own walkthrough).
- Truth lines: zero → `There is at least one liar in row R.`; otherwise → `The number of liars in row R isn't N.` / `The number of honest people in column C isn't N.`

### 1.3 prof / job count (weight 3, tier 1)
Random job present on the board; group size always stated. Honest or liar count 50/50.

- Zero: `None of the N <jobs> are liars.` / `None of the N <jobs> are honest.`
- All: `All N <jobs> are liars.` / `All N <jobs> are honest.`
- One: `Exactly 1 of the N <jobs> is a liar.` / `Exactly 1 of the N <jobs> is honest.`
- More: `Exactly N of the N <jobs> are liars.` / `… are honest.`
- Truth lines: zero → `At least one of the N <jobs> is a liar.` (or `is honest`); all → `At least one of the N <jobs> is honest.` (opposite kind); otherwise → `The number of liars among the N <jobs> isn't N.`

### 1.4 direction (weight 3, tier 1)
Target is the speaker (50%) or a picked cell; direction left/right/above/below. **Rejected if the direction region has fewer than 2 people**, so nobody says anything about a single square in a direction. No word "directly".

- `There are no liars to the left of Dex.` / `There are no honest people above me.` / `There are no liars below <Name>.`
- `There is exactly 1 liar to the right of <Name>.` / `There are exactly N honest people below me.`
- Truth lines: zero → `There is at least one liar to the left of Dex.`; otherwise → `The number of liars to the left of Dex isn't N.`

### 1.5 pair (weight 2, tier 2)
Two other people, **neither of them the speaker** (both picked cells, rejected if either is the speaker or they coincide).

- `<Name> and <Name> are the same: both honest or both liars.`
- `<Name> and <Name> are opposite: one honest, one a liar.`
- Truth line is the other form.

### 1.6 self (weight 2, tier 1, further scaled by weekday `selfW`)
Speaker plus one other person (picked cell, not the speaker).

- `<Name> and I are the same: both honest or both liars.`
- `<Name> and I are opposite: one honest, one a liar.`
- Truth line is the other form. (This is the "me and someone else" trick: it settles the other person either way.)

### 1.7 compare (weight 2, tier 2)
Two distinct rows or two distinct columns; honest or liar counts 50/50. Both "more" and "same number" forms exist, for both kinds.

- `Row R has more liars than row R.` / `Column C has more honest people than column C.`
- `Row R and row R have the same number of liars.` / `Column C and column C have the same number of honest people.`
- Truth lines: more → `<other line> has at least as many liars as <line>.`; same → `<line> and <line> have different numbers of liars.`

### 1.8 oneOf (weight 2, tier 2)
Named person is a picked cell and **never the speaker** (rejected if it is). The line is that person's own row or column. The kind named is whichever kind that person actually is in the (possibly perturbed) board the clue was built from, so both liar and honest versions occur, and the count is that kind's true count in the line in that board.

- `<Name> is the only liar in row R.` / `<Name> is the only honest person in column C.`
- `<Name> is one of N liars in row R.` / `<Name> is one of N honest people in column C.`
- There is **no self form**: nobody ever says "I am one of N liars in row R" or "I am the only liar in row R."
- Truth line: `Either <Name> is honest, or row R doesn't have exactly N liars.` (kind flipped in the first half; N is the stated count, 1 for the only-form).

### 1.9 connected (weight 2, tier 3)
Random row or column, honest or liar group 50/50. Only generated when that group in the source board has **at least two** people in the line and they are contiguous (no gaps, diagonals irrelevant inside a line).

- `All liars in column C are connected.` / `All honest people in row R are connected.`
- Meaning: at least two, with no gaps between them.
- Truth line: `Column C has fewer than two liars, or there's a gap between them.`

### 1.10 subset / "every … is a neighbor" (weight 2, tier 3)
Target person is the speaker (50%) or a picked cell; random row or column; honest or liar group 50/50. Generated only when, in the source board, at least one person of that kind is in the line, **all of them are neighbours of the target**, and **at least one cell of the line is not a neighbour of the target** (`reg & ~nb` non-empty). That last condition means the target can sit inside the line only if some line cell does not touch them — on the original's 3-wide boards a person inside a row touches the whole row, so an inside-the-row target is impossible there; inside a 5-tall column, the far cells do not touch the target, so it can occur for columns.

- `Every liar in row R is my neighbor.`
- `Every honest person in column C is a neighbor of <Name>.` (named form is "a neighbor of X", never "X's neighbor")
- Meaning: at least one such person exists.
- Truth line: `Row R has no liars, or at least one of them isn't my neighbor.` / `Column C has no honest people, or at least one of them isn't a neighbor of <Name>.`

### 1.11 between (weight 2, tier 2)
Two endpoints in one row or column with at least one person strictly between them; count of honest/liar people strictly between. Endpoints may include the speaker; if the second endpoint is the speaker the order is swapped so it reads "between me and <Name>".

- `There are no liars between Ada and Cleo.` / `There is exactly 1 liar between Ada and Cleo.` / `There are exactly N honest people between me and <Name>.`
- Truth lines: zero → `There is at least one liar between Ada and Cleo.`; otherwise → `The number of liars between Ada and Cleo isn't N.`

### 1.12 parity (weight 1.2, tier 3)
Random row or column, honest or liar count 50/50.

- `Row R has an odd number of liars.` / `Column C has an even number of honest people (zero counts as even).`
- The "(zero counts as even)" suffix appears on **every** even statement, and on the Truth line when the negation is the even form.
- Truth line is the opposite parity (with the zero suffix if even).

### 1.13 corners (weight 1, tier 2)
Honest or liar count among the four corners.

- `None of the four corners are liars.` / `None of the four corners are honest.`
- `All four corners are liars.` / `All four corners are honest.`
- `Exactly 1 of the four corners is a liar.` / `Exactly N of the four corners are honest.`
- Truth lines: zero → `At least one of the four corners is a liar.`; all → `At least one of the four corners is honest.` (opposite); otherwise → `The number of liars in the four corners isn't N.`

## 2. Original Truth-line forms (summary)

Every clue carries its negation from the maker; the game displays `Truth → <negation>.` Patterns:

- Count zero → "There is at least one …" / "At least one of … is …".
- Count N ≥ 1 (line, direction, between) → "The number of <kind> <where> isn't N."
- Job/corners exact count → "The number of <kind> among the N <jobs> isn't N." / "The number of <kind> in the four corners isn't N."
- Neighbour count → "I don't have exactly N …" / "<Name> doesn't have exactly N …".
- Same/opposite → the other form.
- Compare more → other line "has at least as many … as …"; compare same → "have different numbers of …".
- One-of → "Either <Name> is <opposite kind>, or <line> doesn't have exactly N <kind>."
- Connected → "<Line> has fewer than two <kind>, or there's a gap between them."
- Subset → "<Line> has no <kind>, or at least one of them isn't <target>."
- Parity → opposite parity, with "(zero counts as even)" when even.
- The original never uses "It is not true that …" or "There are not exactly N …" as a Truth line.

## 3. Original rule forms (10 defined, 8 used by weekday)

Exact wording from source:

1. `Every row has exactly one liar.` (rowsOne)
2. `Every column has exactly one liar.` (colsOne)
3. `Every column has exactly two liars.` (colsTwo)
4. `Every job has exactly one liar.` (jobs)
5. `Every liar has another liar next to them, even diagonally.` (clump)
6. `No two liars touch, even diagonally.` (apart)
7. `Every row has at least one liar.` (rowsAny)
8. `There are more honest people than liars.` (moreHonest)
9. `There are exactly N liars.` (count; N chosen per puzzle)
10. `The four corners are all honest.` (corners)

There is **no** "Every column has at least one liar" rule, and no "None of the four corners are liars" rule wording (the corners rule is "The four corners are all honest."). Rules 6 (apart) and 10 (corners) are defined in source but appear in **no weekday's rule list** (they can only be reached via a rule override), so daily players never see them. Note rule 6 means the no-touching-liars idea **is** an original rule form, worded "No two liars touch, even diagonally."

Liar-total ranges the solution is sampled from, per rule (N = board size): corners 30–50% of N; rowsOne exactly #rows; colsTwo exactly 2×#cols; clump 25–40%; apart near the packing maximum (ceil(cols/2)×ceil(rows/2), minus up to 2); jobs exactly #jobs; rowsAny #rows to 45%; moreHonest 25% to just under half; count N uniform in 25–45% of board; colsOne exactly #cols.

## 4. How the original gives puzzles (generation constraints)

### Weekday configuration
| Day | Board | Jobs present | Rules possible | Self-clue weight | Tier multipliers [1,2,3] | Combine target |
|---|---|---|---|---|---|---|
| Mon | 3×3 (9) | 3–4 | rowsOne, jobs, colsOne | 1 | 1, 0.3, 0 | 0 |
| Tue | 3×3 (9) | 3–4 | rowsOne, colsOne, jobs | 0.8 | 1, 0.7, 0.15 | 0.1 |
| Wed | 3×4 (12) | 4–5 | jobs, colsTwo, clump | 0.5 | 1, 0.8, 0.25 | 0.1 |
| Thu | 3×4 (12) | 4–5 | clump, rowsAny, count | 0.3 | 1, 1, 0.7 | 0.18 |
| Fri | 3×5 (15) | 5–6 | clump, rowsAny | 0.2 | 1, 1, 1 | 0.2 |
| Sat | 3×5 (15) | 5–6 | count, moreHonest | 0.1 | 0.8, 1, 1.3 | 0.26 |
| Sun | 3×5 (15) | 5–6 | clump, count, moreHonest | 0.05 | 0.6, 1, 1.6 | 0.32 |

Tier 3 clue types (connected, subset, parity) have weight **zero on Monday**. The rule for a date is chosen uniformly from that weekday's list. Board is always 3 columns in daily play (the code supports up to 4×5=20, with names Pip, Rhea, Sol, Tess beyond Opal, but no weekday uses it).

### Jobs
Each job present gets at least 2 people; remaining people get a uniformly random job from those present, so counts are uneven and unbounded above in principle. Job list per board is a random subset of the 9 jobs.

### Revealed person
One person chosen uniformly at random from the whole board, **honest or liar** — the reveal is not always honest. (Observed: Jude revealed liar 26 Dec 2026.)

### Provable path / difficulty shaping
Generation builds a deduction chain from the revealed person: at each step, whatever the rule alone or any single clue proves is taken; if stuck, the first pair of clues that proves something is used (one person taken from it); if still stuck, a new clue is added for an unclued person, chosen from 60 candidates scored to unlock a deduction, penalising repeated types, penalising clues that settle many people at once (`-0.3` per person beyond 2), and — on non-easy days — penalising clues that would shortcut an earlier "combine two clues" moment. Remaining people then get clues that likewise avoid shortcutting combine moments on harder days. Up to 40 candidate puzzles (pool limits 4–8 by weekday) are generated and the one whose measured "combine fraction" (share of steps needing two clues) is closest to the weekday target is kept. There is no explicit uniqueness check separate from this: the chain construction itself guarantees every person is provable from the rule plus at most two clues at a time, which implies a unique solution. Clue texts are unique within a puzzle. A clue is never always-true/always-false by construction (it is true of the board it was built from and, for liars, checked false on the real board; makers also reject degenerate parameters as noted per type).

### Count ranges
Counts in clues are always the true count in the board the clue was built from (real board for honest, perturbed for liar), so a stated count is always achievable and usually near the real count. Zero and full-scope counts both occur for line/job/corners/direction/between/neighbour counts. The only scope-size restrictions are: direction region ≥ 2 people; between endpoints at least 2 apart; connected group ≥ 2 and contiguous in the source board; subset needs ≥1 of the kind in line, all touching target, and ≥1 line cell not touching target; oneOf named person ≠ speaker; pair neither person is speaker.

## 5. Audit: Who's Fibbing standard mode vs original

Our standard mode has 14 builders and 10 rules. "How given" compares parameters/constraints, not just wording.

### 5.1 Clue forms

| Our form | Matches original form? | Original counterpart | Wording differences | How given: differences from original |
|---|---|---|---|---|
| pair (incl. self) | Yes | pair + self | None. Same/opposite wording identical, "X and I" for self. | Original splits pair (neither is speaker) and self (speaker + other, weekday-scaled weight, rarer late week). Ours merges them: 38% self, any size/day, so self clues are far more common than original Fri–Sun. |
| neighbourCount | Mostly | neighbors | Ours: "exactly N **liars as neighbors**" (guide wording) vs source "exactly N **liar neighbors**"; ours adds "**All of** my neighbors are liars/honest" when count = all neighbours — original never says this, it gives the exact count. Truth line ours "I **do not have** / X **does not have** exactly N…" vs original contractions "I don't have / X doesn't have". | Target: ours speaker 60% else anyone uniformly; original speaker 60% else picked cell (55% speaker's neighbour). Count target kind: ours 72% liar / 28% honest; original 50/50. Liar's wrong count: ours actual ±1/±2; original true count of perturbed board. |
| rowCount / colCount | Yes | line | Zero-honest: ours "There **is no honest person** in row R" vs original "There **are no honest people** in row R". Truth line: ours "There are **not exactly** N…" vs original "The number of … **isn't** N." | Kind 72% liar vs 50/50. Count = line size allowed both (but ours bans all/none row/column counts at 18/20 except 3-person rows — a super-hard restriction the original does not have, since it has no 18/20 boards). |
| jobCount | Yes | prof | Statement wording identical. Truth line exact-count: ours "It is not true that exactly N of…" vs original "The number of … among the N <jobs> isn't N." | Kind 72% liar vs 50/50. |
| allJob | Duplicate | prof (all form) | Identical to jobCount's all-form. | Extra builder only raises frequency of "All N <jobs> are…"; original reaches that form only through prof when count = group size. |
| direction | Mostly | direction | Ours adds "**directly** above/below X"; original has no "directly". Zero-honest singular difference as line. Truth line "not exactly" vs "isn't" as line. | Ours allows direction regions of **1 person** (only rejects empty); original rejects regions < 2. Target ours anyone uniformly (speaker possible); original speaker 50% else picked cell. Kind 72% liar vs 50/50. |
| comparison | Partial | compare | "Row R has more liars than row R" identical. | Ours: **liars only, "more" only**. Original also gives honest comparisons and "have the same number of…" form. Truth line ours "Row R **does not have more** liars than…" vs original "Row R **has at least as many** liars as…". Ours rows 60% vs original 50%. |
| parity | Partial | parity | Ours omits "**(zero counts as even)**" on even statements and even Truth lines. | Ours **liars only**; original honest parity too. Rows 60% vs 50%. |
| connected | Partial | connected | Statement identical for liars. Truth line ours "Either row R has fewer than 2 liars, or its liars are not all connected" vs original "Row R has fewer than two liars, or there's a gap between them". | Ours **liars only**; original honest connected too. Original only generates when group is ≥2 and contiguous in source board (so an honest speaker's connected clue is always about a real connected group; a liar's was connected in perturbed board). Ours picks any line whose statement truth matches speaker, including liar speakers naming lines with 0/1 liars — a form/parameter combination the original never gives. |
| between | Yes | between | Zero-honest singular and Truth-line differences as line. | Endpoints: ours horizontal 60%; original 50%. Speaker endpoint wording "between me and X" both. Kind 72% liar vs 50/50. |
| oneOfN | **No — invented variant** | oneOf | Named-person liar form identical ("X is one of N liars in row R", "X is the only liar in…"). | **Ours allows the named person to be the speaker**: "I am one of N liars in row R" / "I am the only liar in…" — original explicitly rejects named = speaker. The self-liar form proves the speaker is a liar from the clue alone. Ours is **liars only**; original also honest one-of. Ours chooses count N freely 1..line size subject to truth matching; original count is the true count of the named person's kind in their line. Truth line ours "It is not true that…" vs original "Either X is honest, or row R doesn't have exactly N liars." |
| everyLiarNeighbour | Partial | subset | Ours "Every liar in row R is **X's neighbor**"; original named form is "a **neighbor of X**". "my neighbor" identical. Truth line ours "Either row R has no liars, or a liar in row R is not X's neighbor" vs original "Row R has no liars, or at least one of them isn't a neighbor of X". | Ours **row only, liars only**; original row or column, honest or liar. Inside-scope: ours now bans named person inside the stated row entirely; original's condition (≥1 line cell not touching target) also makes inside-a-3-wide-row impossible, but permits inside a tall column. Ours also requires neighbours reach into the row (equivalent to original's ≥1-in-line condition given truth matching). |
| cornerCount | Yes | corners | Statement identical. Truth line exact-count "It is not true that exactly N of the four corners…" vs original "The number of … in the four corners isn't N." | Kind 72% liar vs 50/50. |

No other standard clue forms exist in our game. In particular, standard mode has no knight/sandwich/conditional/etc. forms (those are alternative mode only, by design).

### 5.2 Rules

| Our rule | Original? | Notes |
|---|---|---|
| Every row has exactly one liar. | Yes | Identical wording. Original Mon/Tue only; ours any size/day. |
| Every column has exactly one liar. | Yes | Identical. Original Mon/Tue only. |
| Every job has exactly one liar. | Yes | Identical. Original Mon–Wed; ours restricted to 3 jobs or 18/20 boards. |
| There are exactly N liars. | Yes | Identical form. Original N = 25–45% of board, Thu/Sat/Sun; ours N from 3 to about half, any day/size (sample saw up to 9 on 20). |
| There are more honest people than liars. | Yes | Identical. Original Sat/Sun; ours any. |
| Every liar has another liar next to them, even diagonally. | Yes | Identical. Original Wed–Fri, Sun. |
| No two liars are next to each other, even diagonally. | **Form yes, wording no** | Original defines "No two liars touch, even diagonally." but never uses it on a weekday. Ours uses it in standard rotation with different wording. Pending removal note exists; if kept, original wording is "touch". |
| Every row has at least one liar. | Yes | Identical. Original Thu–Fri. |
| Every column has at least one liar. | **No** | Invented by symmetry; original has rowsAny only, no column version. |
| None of the four corners are liars. | **Form yes, wording no** | Original corners rule is "The four corners are all honest.", also never used on a weekday. Ours uses clue-style wording in standard rotation. |
| — (missing) | Original only | "Every column has exactly two liars." (colsTwo, Wed) has no counterpart in our game. |

### 5.3 How puzzles are given: generator-level differences

- **Board sizes/weekdays:** Original daily boards are 9 (Mon/Tue), 12 (Wed/Thu), 15 (Fri–Sun), always 3 columns, with rule pool, job count, clue-tier weights and difficulty target all tied to weekday. Ours: same sizes by weekday for standard auto, plus 18 (3×6) and 20 (4×5) super-hard boards the original never gives; rule pool and clue weights do not vary by weekday (one weight table all sizes), so e.g. tier-3 forms (connected/subset/parity) appear on Mondays in ours, never in original; self clues stay common all week in ours.
- **Revealed person:** Original reveals a uniformly random person, honest or liar. Ours always reveals an honest person (preferring one the rule alone does not settle). This is a real gameplay difference: original sometimes starts from a known liar.
- **Liar totals:** Original samples solution liar count from the rule's range (mostly 25–45% of board, or fixed by rule). Ours standard 9/12/15 accepts any rule-satisfying board with 2..N-2 liars; 18/20 prefers 1/3–1/2. So ours can give liar totals outside original ranges for the same rule (e.g. moreHonest with very few liars, clump with over half liars where rule allows).
- **Jobs:** Original 3–4 jobs (9), 4–5 (12), 5–6 (15), each ≥2 people, rest uniform random. Ours similar counts (18/20: 6–7 jobs) but caps each job at 5 and distributes more evenly.
- **Clue construction:** Original honest clues are true of the real board; liar clues are true of a perturbed board and false on the real board, so every stated count/parameter was real somewhere nearby. Ours constructs statements directly with truth matched to speaker; liar counts are actual ±1/±2, and some forms choose parameters the original never would (connected naming a line with <2 liars by a liar; one-of count chosen freely; comparison/parity/connected/subset restricted to liars).
- **Kind balance:** Original count/compare/parity/connected/subset clues are honest-kind vs liar-kind 50/50. Ours count clues are 72% liar-kind, and comparison/parity/connected/everyLiarNeighbour/oneOfN are liar-kind only. Our boards therefore talk about liars much more than the original's.
- **Uniqueness/provable path:** Both guarantee a provable path using rule + at most two clues at a time (original by chain construction; ours by exact uniqueness plus, at 18/20, an explicit provable-path search with minimum chain 12/14 steps and settle caps — much stricter than original, whose measured minimum chains on 15-person boards were 4–5 steps). Ours 9/12/15 does not shape difficulty by weekday combine-fraction; original does (Mon almost all single-clue, Sun ~32% combine steps).
- **Duplicate clue texts:** Both forbid duplicate statement text within a puzzle.
- **Impossible clues:** Original makers reject degenerate parameters (direction region <2, subset conditions, oneOf/pair speaker exclusions). Ours has a general always-true/always-false audit, which caught the empty-neighbourhood subset case, but does not reject self one-of-liars (not always false; it is degenerate because it forces the speaker liar) or 1-person direction regions.

## 6. Flagged invented / non-original standard forms (for decision)

1. **Self one-of-liars** — "I am one of N liars in row R / column C", "I am the only liar in …". Original oneOf explicitly excludes the speaker. (Already noted for removal, not yet implemented.)
2. **Every column has at least one liar** rule — no original counterpart.
3. **"No two liars are next to each other, even diagonally"** rule in standard rotation — original form exists ("No two liars touch, even diagonally.") but is never used daily and wording differs. (Already noted for removal, not yet implemented.)
4. **"None of the four corners are liars"** as a rule — original corners rule wording is "The four corners are all honest." and is never used daily.
5. **"All of my/X's neighbors are liars/honest"** neighbour-count form — original always gives exact neighbour count.
6. **"directly above/below"** direction wording, and direction clues about a 1-person region — original has neither.
7. **Liar-only restrictions** (comparison, parity, connected, subset, oneOf) and missing forms (compare same-number, honest variants) — not invented forms, but our standard mode gives a narrower, more liar-focused set than the original.
8. **Truth-line wordings** "It is not true that …", "There are not exactly N …", "does not have more …", "I do not have …" — original uses "The number of … isn't N", "has at least as many … as …", contractions, and the Either/or one-of negation.
9. **Always-honest reveal** — original reveal can be a liar.
10. Missing original rule **"Every column has exactly two liars."**
