# LESSONS.md - Indonesia in One Line

Competition: `u-rainaaprilia-indonesia-in-one-line-13ce195d` ($2)
Bounty: https://make.fun/bounty/u-rainaaprilia-indonesia-in-one-line-13ce195d
Deadline: 2026-12-08 00:00 CST. Gate: 1-280 chars, one line, UTF-8.
Judge brief (from RULES.txt, read verbatim): plainly promoting Indonesia through beaches, mountains, food, culture or people; one concrete thing the reader can see, taste, hear or stand in, not adjective stacks; makes the reader want to book now; every word carries weight; fresh, not a travel-advert cliche.

## House rule applied first

The twist/hook gate: every candidate had to state its turn before scoring. A flat line with no turn loses head-to-heads. Travel-advert cliches (paradise, hidden gem, island of the gods) were excluded from the pool outright.

## Round 0 - opening pool (5 points per criterion, 25 max)

| ID | Line (chars) | Score | Verdict |
|----|--------------|-------|---------|
| I1 | Bromo sunrise, midnight nasi goreng, back before the year is out (187) | 23 | KEEP as finalist (round 1 challenger) |
| I2 | Ubud terraces, gamelan before roosters, mango eaten with hands (143) | 22 | DROP - describes a postcard, never asks the reader to book |
| I3 | Book the flight: black sand, spoon-standing coffee, temple gates onto the sea (144) | 23 | KEEP as finalist (round 2 challenger) |
| I4 | 17,000 islands; surf at sunrise, rendang at noon, Komodo dragons at dusk (180) | 25 | CHAMPION |
| I5 | Lombok ferry, water clear enough to count fish, nobody in a hurry (155) | 22 | DROP - calm does not make anyone book tonight |
| I6 | Yogyakarta homestay, fried tempeh, volcanoes steaming like kettles (160) | 23 | DROP - freshest simile, but a long setup for one image |
| I7 | Raja Ampat reefs, the only queue is a line of mantas (136) | 22 | DROP - sells one reef, not a country; soft booking pull |
| I8 | One bowl of soto ayam ruins every other chicken soup; ticket costs less than a weekend at home (153) | 23 | DROP - food alone is a narrow pitch for a whole country |
| I9 | Bromo rim at dawn, then noodles where the cook remembers your order by day two (165) | 22 | DROP - second scene is a shrug next to the first |
| I10 | Waves, orangutans and coffee have already decided for you (148) | 21 | DROP - images are a list, not a scene you can stand in |
| I11 | Jakarta train past tea fields, satay with feet in a paddy's cool mud (154) | 22 | DROP - booking pull is a timetable, not a longing |
| I12 | Lake Toba sunset, fisherman sells the catch for the price of a coffee (148) | 22 | DROP - price detail is the whole pitch, urgency low |

## Round 1 - I1 vs champion I4

I1's closer ("you will be back before the year is out") is the best booking line in the pool, but it needs two scenes to earn it, while I4's single-day arc sells the whole country in one breath and ends on dragons. **I4 holds.**

## Round 2 - I3 vs champion I4

I3 opens with "Book the flight", the most direct call to action, but its three images are a list where I4's three clauses are one day unfolding from sunrise to dusk, and I4's dragons are fresher than I3's temple gates. **I4 holds.**

## Round 3 - I8 vs champion I4

I8's soup-ruining turn is the most memorable single sentence after I4's, and its price kicker is practical, but one bowl of soup is a narrow pitch for a country of 17,000 islands, and I4 gives the reader a surf break, a meal and a dragon in one day. **I4 holds.**

## Final line

> Indonesia is 17,000 islands, and on just one of them you can surf a reef break at sunrise, eat rendang off a banana leaf at noon, and watch Komodo dragons patrol the beach at dusk.

180 characters, one line.

## Verification (2026-12-07)

- Ran `MAKEFUN_OUTPUT_DIR=/tmp/out-indonesia-in-one-line-entry-a python3 main.py` and the same into `-b`: both wrote 180 characters; `cmp` reported the two `entry.txt` files **byte-identical**.
- Byte scan of the output: 180 chars, 180 bytes, 0 non-ASCII bytes, 0 newlines.
- Full-file scan of main.py, README.md, LICENSE (LESSONS.md written after): **zero Chinese characters**.
- main.py received a second genuine edit pass (two separate edits): the champion selection was restructured into a `FINALISTS` tuple picked by index, and the `validate` docstring was revised to document the gate checks.
