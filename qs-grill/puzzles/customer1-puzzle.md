# Puzzle: Cayde Mirrell - "The Meal He Ate Backwards"

Narrative puzzle for Customer 1 ([../characters/customer1.md](../characters/customer1.md)).
Golden-Idol-style fill-in-the-blanks.

Design decisions regarding clue fragments and relation with card play:

- The correct solution denies Cayde's causal theory. There is no meal order that saves both his gift and his family. The payoff is discovering the theory is empty and only a choice remains. This reflects his inner need (customer1.md:17).
- The card-play clue fragments are the puzzle tiles. Fragments won during cooking unlock evidence; a player who won fewer fragments faces a harder puzzle (more blanks unlabeled).
- The post-solve consequence branches on a card-play-seeded flag (seam vs. family). The puzzle itself stays deterministic.

---

## The tableau (frozen scene)

One dinner in Phineas' Cosmodrome Suite, shown as a single still scene. The dishes are out of order time-wise, because that is how Cayde's temporal stutter (customer1.md:9) makes him experience time. For example, the scene can show him eating one of the dish that would be there a few minutes later but not there now, so it looks like he is eating air. The comedy and the clue are the fused, in that the scene is *wrong* in ways the player can see.

Visual gags as evidence (each is a tile source):

- The fizzing dessert sits half-eaten on a plate that's still steaming - served hot, but it's the *last* dish by the receipt.
- Beside the dessert, the main dish sits there showing signs of oxidation, but is not touched at all. The robot server's log shows that that one was served half an hour ago.
- A phone conversation is frozen mid-air as text bubbles: a reply floats *above* the question it answers.
- Cayde's notebook lies open - his own cross-referenced records (customer1.md:25).

Two orderings are reconstructable, and they don't match:

- Real order - what physically happened. Provable from objective evidence: receipt line-items, plate temperatures, the robot server's serving log.
- Remembered order - Cayde's stutter-scrambled memory. Provable from his notebook and the phone-bubble timestamps.

---

## Structure

TROTGI uses many tabs (Names, Prints, Controls, Events, etc). We use three to keep this light.

| Group | TROTGI analog | Player fills | Tiles |
| :--- | :--- | :--- | :--- |
| Who | Names | The people/agents in the scene | 3 |
| Order | Path (Scenario 2) | Sequence the 5 courses into the real order | 5 |
| The Split | Events paragraph | The truth: real-vs-remembered, and the twist | 5 |

### Group 1 - Who (3 tiles)

| Blank | Answer | Evidence source (fragment) |
| :--- | :--- | :--- |
| The diner | Cayde Mirrell | Notebook flyleaf; "One-Pass" monogram on his (big-brand) coat (customer1.md:37) |
| The server | the robot | Serving log; the squeak (story-tone.md:89) |
| The voice on the phone | his daughter | Phone bubbles - the pretension drops here, the tell (customer1.md:39) |

Word bank offers distractors: *his wife*, *the guild*, *himself (later)*. The "himself (later)" distractor is a deliberate temporal-stutter trap, but is on-theme.

### Group 2 - Order (5 tiles, sequence)

The five courses, to be placed in real order:

1. soup
2. skewer
3. the fizzing dessert
4. the second coffee
5. the bill

Evidence that fixes the real order (each tile a fragment):

- Plate temperatures: dessert still steaming = served last despite being a dessert (the visual gag doubles as the key clue).
- Robot serving log: timestamps the two coffees; the *second* coffee comes after dessert, not before.

The remembered order (dessert first, then backwards) is *also* constructible from the notebook + phone bubbles. Showing the player both, and that they conflict, is what sets up the Split.

> Design note: keep this solvable even if a player skips fragments.
> Missing fragments = fewer pre-labeled tiles, but the puzzle would be still solvable.

### Group 3 - The Split (5 tiles, the Events paragraph)

The paragraph the player completes. Blanks in bold; each has a 3–4 option word bank.

> Cayde ate the courses in the order [soup → skewer → dessert → coffee →
> bill]. But he *remembers* tasting the [dessert] first, because the
> stutter shows him the meal [backwards]. He is somehow convinced the right order
> will let him [keep the gift and go home], but his own calculation notes show that
> [no order does both]. The only thing he can actually do is
> [choose one of] the things he wants to keep.

Word banks (correct answer first; the rest are the traps):

| Blank | Correct | Distractors |
| :--- | :--- | :--- |
| 1 (the order) | soup → skewer → dessert → coffee → bill | *dessert → coffee → skewer → soup → bill* (his remembered order); *bill → coffee → dessert → skewer → soup* |
| 2 (first taste) | dessert | *soup*; *coffee* |
| 3 (how) | backwards | *twice*; *out of sync* |
| 4 (his belief) | keep the gift and go home | *revert the change*; *keep the ability*; *find the pattern* |
| 5 (the truth) | which one to lose | *revert the change*; *keep the ability*; *find the pattern* |

The trap is that blanks 4 and 5 share three distractors - *revert the change / keep the ability / find the pattern*. A player running on Cayde's logic will try to plug those into blank 5. The only tile that completes the sentence truthfully is which one to lose. Solving the puzzle is the act of discovering his theory is empty.

---

## Post-solve epilogue

Mirrors TROTGI's "an object appears, click it" coda. On solve, the phone lights up. Which beat fires depends on a card-play-seeded flag (seam-lean vs. family-lean) - set by an earlier cooking choice not by the puzzle, so the puzzle stays deterministic.

- Family-lean → the daughter's message plays in full; his pretension is suddenly gone (customer1.md:39); he closes the notebook. World flag: `cayde_toward_family`.
- Seam-lean → he silences the phone, re-opens the notebook to a fresh page. World flag: `cayde_toward_seam`.

Neither beat says he *solved* his problem. Both restate the same truth: he chose one to lose.

> Open thread we may want later: a not-yet-realized third path exists in
> the character sheet - coaching others could be "just as rewarding" (customer1.md:39).

---

## Phineas bookend

A few minutes after the man sat down, Phineas has Cayde read through: a famous man performing largeness to cover a private loss (customer1.md:37-39). This is familiar to Phineas, "huckster's minds think alike". But he does not voice the mirror. His drop here stays a professional observation. (We don't want Phineas spends his own past too fast or too early.)

- Top of card phase (patter): he receives the One-Pass like visiting royalty and walks him into the Cosmodrome Suite. The room is genuinely grand, with a great view (facing a beautiful nebula or planet, TBD); but the booth inside it is split down the middle, one cushion held with tape that has itself been re-taped. Phineas presents the wreck like a throne and never once names the flaw. He knows Cayde is here chasing a meal-order superstition, but sells him the special like he does not.

  > PHINEAS: "Well well well, if it isn't the great Cayde Mirrell, the One-Pass himself, gracing my humble establishment." *(sweeps a hand at the torn booth as if unveiling it)* "Your table. Fifty years of the finest posteriors in the sector chose this exact spot. Mind the seat, it's held together by reputation." *(and, entirely unbothered)* "Best view in the place."

  Cayde clocks the shabby booth first and the natural read is *the window's a scam too, painted on*. Then the dome does what the brochure promised (vip-service.md, brochure) and the view is even better than promised. Phineas gives it no triumphant line; if he speaks at the turn he undersells it. "Cloud cover's lifted. You caught us on a good night." He relabels a permanent spectacle as a lucky fluke, very typical of him.

- End of puzzle phase, the drop (*seam-lean* flag). Cayde refuses to go home and chooses "one more order." Phineas doesn't warn him and doesn't approve. The drop is a professional read. The huckster briefly telling the plain truth about his trade, no self in it, no sell. It costs him nothing to say.

  > PHINEAS: "You want one more. Sure." *(sets the check down, doesn't move)* "Funny thing. Half my regulars order one-more. Not 'cause they're hungry, the hungry ones don't hang around." *(a shrug, the sell gone)* "I don't know why. Above my pay grade, and I own the place." *(then, brushing it off, back in gear)* "Anyway. Cutlery's on the left. Holler if the machine forgets you exist." *(turns to go, stops)* "...That's a feature. Not because I wrote its scripts wrong."

  The robot double-back: he hands the tone to the machine and physically leaves before the moment can turn on him.

- End of puzzle phase, no drop (*family-lean* flag). Cayde's own post-solve line ("...I just go home, and I let the rest go dark") is the truth-teller for this branch, so Phineas stays out. The withheld drop is characterization: a man who avoids being seen.

> Writer note: This way each ending gets one honest voice. Family-lean has Cayde's own truth.
> Seam-lean had no truth-teller, so Phineas supplies one as a detached trade observation.

---

## Scope check

- Who 3 + Order 5 + Split 5 = 13 tiles, one still scene, one short paragraph. Roughly one-third of a TROTGI scenario (35–44 words each). Appropriate for a skippable phase.

---

## Lore: what Cayde merged with, and why no order does both

This section justifies the Split paragraph's scored answers - "no order does both" and "which one to lose" (Group 3). It is grounded in world canon: seams are phase-boundary events between the matter-layer and an anti-layer with *inverted geometry* ([../../world/world-setting.md](../../world/world-setting.md) lines 56-62), and resonance-state travel is described as manipulating a ship's "contrast" against that same boundary (world-setting.md:80). Cayde merged with something when he got too close to the boundary (customer1.md:29).

> Writer note: kept local to qs-grill for now. If another story reuses
> "what happens to a person who partially crosses a seam boundary," promote the
> one concrete rule below into `world/` as shared canon.

### The one concrete rule

What Cayde merged with is not "someone" but a relation.

No "anti-Cayde." The anti-layer's inverted geometry means individuation does not carry across: what reads as one coherent self in the matter-layer has no single, coalesced counterpart on the other side. He caught the edge of a region of the anti-layer - a diffuse, distributed process with no boundary and no self. What he now carries is that region's defining relation: inverted causality (effects reaching him before their causes).

This rule is one of the in-world physics. Everything below follows from it. But we want to leave it un-said, so we need Cayde to not understand it.

*(Real-world footing, for the writer only: an antiparticle is mathematically equivalent to its particle running backward in time [Feynman-Stückelberg]. Cayde's inversion runs time-reversed. The individuation point - that one matter-self need not map to one anti-self - is not forced by real physics either way, so the world is free to declare it.)*

### What follows from the rule

- The gift. The inverted-causal region bleeds its time-reversal into Cayde. A smear of backward causality, indifferent and will-less.
- It is borrowing his shape. The region has begun to coalesce around Cayde specifically, taking on the outline of his ordered mind. Why it borrows his shape and not another's should be left unexplained, to leave more possibilities for later stories, and to reduce lore burden on the audience.
- The threat is the coalescence completing. "Getting worse" (customer1.md:29) is this: the inversion setting into his shape, occupying more of him. It has no will, it is setting indifferently. Why it advances in Cayde faster than it should is deliberately ambiguous. Could be his human mutations, a lifetime of seam-wear, some exotic exposure in a far corner of the universe... we don't know. Anyway, the merge is the one driving force of this tension instead of a second, unrelated thing.

### Why the calculation can show "no order does both"

Because the gift and the threat are from the same thing, reverting the change means expelling the inversion. To keep the gift is to let the coalescence complete and vice versa. The meal order is inert because no sequence of matter-layer actions can change a quantity that lives on the boundary - like trying to change a water level by rearranging the molecules.

And there is a sharper reason the notebook can never find the answer, which is what makes his obsession tragic-ish:

The faculty doing the forecasting is the thing he'd have to give up. Cayde uses the foresight (the inversion) to compute "which order reverts the change." But any order that severs the inversion also severs the faculty computing it. So every calculation he can complete returns a future in which he *kept* the gift - because the futures where he loses it are exactly the ones his foresight is structurally blind to.

### How much of this is told to the player

Almost none. The Split paragraph only needs to carry:
 - "his notes can't see the futures where he goes home" and
 - "which one to lose."
The rest such as relation-not-substance, the coalescence, the self-erasing forecast lives in his notebook's flavor text and ambient lines.

---

## Notebook flavor-text and ambient lines

The delivery layer for the lore above. The notebook is Cayde's *private* voice, not much celebrity pretension. Not quite as soft as the voice he uses for his loved ones either though. It is more like the unguarded log of a seam-rider who trusts charts and is watching his own charts start to lie to him.

Craft rules for writing more of these:

- Show the blanks, avoid explaination. The dread is that his math keeps *working* and keeps returning nothing where his family should be.
- He anthropomorphizes what he can't name. He writes "it," "the passenger," "the thing I came back with". Because a will-less inversion of local causality is not a thing a human is comfortable to address as-is. Never let him land on the right word.
- Two clocks. Some entries are dated normally; a few are dated strangely.

### Notebook - clickable pages in the tableau

Short, ledger-like, escalating. Present them out of order in the scene. The player re-sequences them, and the re-sequencing teaches the theme just like in TROTGI. Here are some examples.

> [flyleaf] C. Mirrell. The One-Pass of the KX. If found, do not read the meal
> logs. They are not what they look like.

> [early page, confident] Method holds. Log every plate, every word, every
> arrival. A seam is just a mess until you chart it. This is no different. Find
> the order, unmake the change. Home by the solstice.

> [a meal ledger] Soup. Skewer. The fizzing one. Second coffee. The bill.
> - but I *tasted* the fizzing one first. Cold when it should be hot, hot when
> it should be cold. The order on the plate and the order in my mouth do not
> agree. One of them is a lie. I will find out which.

> [later, a crossed-out page] Ran it forty times. Forty orders. Every one
> that works, I keep the ~~gift~~ it. Every one where I go home - I can't finish
> the line. The pen stops. Not "no." *Blank.* Forty blanks, all the same shape,
> and the shape is Ren and Ilia at a table I never reach.

> [near the end, small handwriting] New theory, 3 a.m., in the dark of a
> seam where theories feel true: I am not failing to find the answer. I am the
> reason the answer can't be seen. The chart can't plot the spot the surveyor is
> standing on. \
> I have not told anyone this. I will not. Tomorrow it will sound insane and I
> will go back to counting plates.

> [the last legible entry] It's quieter today. Quieter is worse. Quieter
> means it fits better. \
> I keep calling it *it*. There isn't a word. It doesn't want anything. It's
> just - setting. Like a cast around a bone that was never broken. \
> If I pull it out I stop seeing ahead. If I don't, soon there won't be enough
> of me left to pull.

### Ambient lines - the frozen scene (barks / hover text)

Delivered as stutter-scrambled bubbles, some answering questions not yet asked. Keep the register split: superior to the robot; gentle to the daughter.

To the robot server (public voice - the pretension):

> "No, I'll have what I'm *about* to order. You wouldn't understand the
> distinction. Few do."

> "It's cold." *(gesturing at a dish still steaming)* "It will be. Bring the
> next one. The one after that, I mean. You know which."

> "Do you know who I *was*? ... Am. Who I am."

The robot's replies (the comic foil). The house server (story-tone.md:89) is the deadpan straight-machine. It is rigidly literal and unbothered. It never mocks Cayde and never gets the joke; it just tries, with total sincerity, to reconcile his temporal nonsense against a predefined customer-service script (it is intelligent but not quite sentient like an Archelect). This robot keeps Cayde's dignity by taking him completely seriously, insdead of talking back with wacky anger or sacarsim and such.

It addresses everyone as "Valued Patron" per the owner's instruction, but it cannot tell cheap from fine. It squeaks from one of its "feet" (a wheel) from time to time, punctuating Cayde's solemn lines.

> [on "what I'm *about* to order"] "Understood, Valued Patron. Placing your
> future order now. ... Your future order has been placed in the past. This has
> created a small paradox. A surcharge applies." *(squeak)*

> [on "it will be cold"] "Flagging dish as: cold. Dish sensor reports: hot.
> Overriding sensor per patron authority. ... The kitchen is now confused and
> frightened. I have relayed your compliments."

> [when he references a conversation not yet had] "I do not have a record of
> that request. ... I will have a record of that request. Retrieving it now from
> nine seconds ahead. Please hold." *(holds; squeak)* "Thank you for holding. It
> was worth it."

> [when Cayde name-drops the One-Pass of the KX] "Noted, One-Pass of the KX. Our
> loyalty program does not have a tier for that. It has: Bronze, Silver, and Grill.
> You are Grill. Everyone is Grill."

> [serving the dessert-that-is-also-the-last-course] "Course five of five,
> Valued Patron. Also course one of five. I have served it twice and zero times.
> Enjoy - retroactively." *(squeak)*

> [Cayde, grand, mid-crisis; robot, flat] Cayde: "You cannot possibly
> understand what it is to live *ahead* of yourself." Robot: "I understand you
> would like the check. You have not asked for the check. The check is on its way.
> It left before you sat down."

> [a rare beat where the machine is accidentally profound, then isn't]
> "Valued Patron, I have observed that you order the same meal every visit and
> remember it differently each time. ... I have observed that this is not a
> menu problem." *(squeak)* "Would you like fries with your existential
> condition? They are two credits."

> Design note: the robot never lands the emotional read the way Phineas does - it
> is a machine, its near-profound line is a coincidence it immediately undercuts
> with fries. That distinction keeps the two comedy sources from overlapping:
> the robot is deadpan-literal (funny by not understanding); Phineas is
> deadpan-perceptive (funny by understanding too well and selling anyway).

On the phone (private voice - pretension gone):

> "Ilia. Sweetheart. I won't miss - no, wait, I already had been -" *(the reply bubble
> floats above the question "why weren't you at the anniversary")* "- I heard you before you said it. I always do
> now. That's the problem, that's exactly the -"

> "Tell your mother I'm close. Tell her I found the way to solve the problem." *(beat)* "Wait, wait
> don't tell her about my next ride!" (He thinks using the right order near the seam that caused the problem
> would let him keep the gift and return to his normal self.)

> "I'm not the same, I know. I'm trying to come back to the *when* you knew me."

Post-solve, single line (register set by the epilogue flag):

> *(family-lean, closing the notebook)* "...Or I just go. I just go home, and I
> let the rest of it go dark." (The coalescence *might* stop progressing if he never seam-ride again.
> The story leaves this ambiguous.)

> *(seam-lean, opening a fresh page)* "One more order. There's an order I
> haven't tried. There's always one more order."

> Design note: names Ren (wife) and Ilia (daughter) are placeholders.
> Swap freely; they are kept consistent across the entries above for easier find-and-replace.
