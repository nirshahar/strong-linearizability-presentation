# Slide list

68 slides: 37 for Person 1 and 31 for Person 2, plus 9 backups. Nine of them only open a section. The slides are in [presentation.html](presentation.html). Slides 5, 14, 18 and 59 are **live**: the class plays on them. The slides are mostly pictures. Everything the presenter needs for a slide is behind the small **i** button in its bottom-right corner (or press I): the sentence to land, what each click shows, what to say and stress, likely questions with answers, what is simplified, what to cut if late, the source pages and the bridge to the next slide. The same notes, with a timer, open in a second window with S. Use I to rehearse; during the talk use S on your own screen, because the I panel shows on the projector if you mirror. The older versions are [before-new-opening/](before-new-opening/presentation.html) (this deck before the first half was reordered, with its own slide list and outline), [before-notes-button/](before-notes-button/presentation.html) (the same slides before the notes button, with the shorter notes), [before-design-fixes/](before-design-fixes/presentation.html) (this deck before the projector and emphasis fixes), [before-proofs/](before-proofs/presentation.html) (the same talk without the proofs, with its own slide list and outline), [presentation-more-text.html](presentation-more-text.html) (more text on the slides) and [presentation-slides-only.html](presentation-slides-only.html) (no live slides, no introduction). Their slides have other numbers, so go by the title. The last two don't have the corrections made after the critique. What to say, likely questions and sources are in [talk-outline.md](talk-outline.md), under the same section headings.

## Sections

The talk has nine numbered sections, listed on slide 3. Each section opens with its own slide: the number on a blue panel, one question, and a small copy of the map from slide 3. After that, the number and name are at the bottom left of every slide. The openers have 0 minutes in the plan: read the question out loud and click on. The menu button at the bottom left of every slide (or C) opens the contents: click a section to jump to its first slide.

| Section | Slides | | Section | Slides |
|---|---|---|---|---|
| 1 A rigged bet | 4-6 | | 6 Why it is enough | 30-37 |
| 2 The model | 7-11 | | 7 Why it is needed | 40-45 |
| 3 What an adversary can do | 12-19 | | 8 Who passes, who fails | 46-50 |
| 4 The snapshot attack | 20-23 | | 9 A case with no fix | 51-66 |
| 5 Strong linearizability | 24-29 | | | |

Without a number: the introduction (1-3), the recap (38-39) and the summary (67-68).

**How to read it**
- The **title** is the sentence the audience should remember from that slide.
- **Build** means the slide appears in steps, one click each.
- **[ours]** means it isn't in the paper.
- **Proof** means formal theory. What each proof simplifies is listed at the end of [talk-outline.md](talk-outline.md).

## Symbols

| Symbol | Meaning |
|---|---|
| Orange coin | a flip |
| Eye | the adversary; crossed out means it never sees the coin |
| Lock | the past is fixed: strongly linearizable |
| Pause sign | a paused process |
| Blue | process p, the atomic side, or an order that is already fixed |
| Grey | the other processes, and real (implemented) objects |
| c, d | two lists of coin results |
| A(c), H_c | the schedule for coins c, and the run that comes out |
| f(G) ⊑ f(H) | f(G) is a prefix of f(H) |
| (A′, M′) ≡ (A, M) | same results, for every list of coins |
| n, √n | the number of people, and the number of checkout lines |
| 1.5√n | the cap: the most people allowed inside (the paper's K, with δ = 0.5) |
| ∎ | end of a proof |

The second half (slides 38 to 68) uses only p, G, f, f(G), n and √n, plus names for things you can see: operations a, b, d and writers A to E. Everything else is in words: "the line" instead of k, "the group" instead of g, "score" instead of x. The letters are in [talk-outline.md](talk-outline.md) and on the backup slides.

**How the math is typeset.** Formulas are MathML, which the browser draws itself, in one math font (Noto Sans Math) stored inside `presentation.html`. No internet is needed.

## Three drawings that carry the talk

They come back throughout, so the class learns each picture once.

1. **Timeline:** one line per process, a bar for each operation, and a coin where a flip happens. Slides 5, 9, 15, 17, 19, 22, 23, 26, 27, 28, 29, 32, 33, 35, 36, 42, 43, 48, 49, 55, 57, 60, 66.
2. **Tree of futures:** one path that splits at the coin, with the order so far written at the fork. Slides 34, 35, 36, 38, 44. On 34 to 36 the question is always the same: where does it split?
3. **Paused processes:** everyone in p's line, each stopped after one step. Slides 58, 61, 62, 63, 64.

## Time checks

| Person 1 | You should be starting | Person 2 | You should be starting |
|---|---|---|---|
| 5.5 min | slide 7, section 2 | 2.5 min | slide 40, section 7 |
| 10.5 min | slide 12, section 3 | 10.5 min | slide 46, section 8 |
| 21.5 min | slide 19 | 17 min | slide 51, section 9 |
| 28.5 min | slide 24, section 5 | 25 min | slide 56 |
| 36 min | slide 30, section 6 | 42 min | slide 67 |
| 45 min | questions | 45 min | questions |

---

# Person 1: the strong adversary

## Introduction, and section 1: a rigged bet (5.5 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 1 | Linearizable Implementations Do Not Suffice for Randomized Distributed Computation | The authors, and both speakers with the half each one presents. A button jumps to slide 38, the start of Almog's half, and restarts the timer | 1 |
| 2 | Most papers build an object. This one shows a limit, and a fix | Most papers so far: an implementation, and a proof that it is linearizable. Build: this paper's impossibility ✕; its mitigation (lock) | 1.5 |
| 3 | Today: a rigged bet, a fix, and a case with no fix | The nine sections of the talk, under three pictures: the problem (coin), the fix (lock) and its limits (crossed-out lock). Build, five clicks: sections 1 to 4, one after another; the fix; sections 5 and 6, the first half; its limits; sections 7 to 9, the second half | 1 |
| 4 | A rigged bet | **Section 1 opens.** A blue panel with the number, the question "Every round is legal. Can the game still be rigged?", and a small copy of the map from slide 3 with 1 highlighted | 0 |
| 5 | Every round is legal, so why do you never win? | **Live:** the class bets on a coin (H or T) and never wins. The bookkeeper's book shows each round as two boxes in order: a wrong bet is written before the coin, a right one after it. Build: the bookkeeper sees the coin, and then picks the order; the chance to win is 0, not 1/2; what it stands for: the bet is an operation, the coin is a flip in the algorithm, the bookkeeper is the adversary **[ours]** | 1.5 |
| 6 | Linearizability preserves what can happen, not how likely it is | Only this sentence | 0.5 |

## Section 2: the model (5 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 7 | The model | **Section 2 opens.** A blue panel with the number, the question "Who decides what: the object, the algorithm, the adversary?", and a small copy of the map from slide 3 with 2 highlighted | 0 |
| 8 | The model: three things to keep apart | The object, base or implemented. Build: the algorithm on top of it, with processes and a coin; the adversary above, which decides who moves next | 1.5 |
| 9 | Linearizable: some legal order explains every result | A register that starts at 1, `Write(2)` overlapping `Read`. Build: the order for result 1; the order for result 2 | 1 |
| 10 | From judging the object to judging the algorithm | Until now: only the object, "is it linearizable?" ✓. Build: today, the whole stack, "can the scheduler attack the algorithm?" | 1 |
| 11 | The goal: the swap adds no new attacks | The algorithm on an atomic object, with the attacks our proof covers. Build: on a linearizable one, plus a new attack ✕; on a strongly linearizable one, no new attack ✓; an arrow back, "any attack here is also an attack here, so the swap gives the strong adversary no extra power" | 1.5 |

## Section 3: what an adversary can do, on a register (11 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 12 | What an adversary can do | **Section 3 opens.** A blue panel with the number, the question "How far can the order of steps move the average?", and a small copy of the map from slide 3 with 3 highlighted | 0 |
| 13 | With coins, we judge by the worst scheduler | One program and schedule, a coin, results 0 and 2, average 1. Build: the adversary makes that average as bad as possible | 1 |
| 14 | You are the adversary: make p read a small value | **Live:** the class schedules w and p on an atomic register (W, P), then repeats the schedule 10,000 times (M) | 2 |
| 15 | Atomic register: you can't get below 1 | Build: the four places where the read can land, with the result under each: 1, 2, 2 (coin already seen), and 1 on average; then the proof in one line | 2 |
| 16 | The same register, built from bits | Three bits with value 1. Build: Write, set then clear; Read, up then down | 2 |
| 17 | The attack: pause the read halfway | See the build below | 2.5 |
| 18 | Average 1/2, and nobody looked at the coin | **Live:** the attack is loaded on the register built from bits. M repeats it 10,000 times and the average is about 0.50. Build: two bars, 1 for the atomic register with the coin seen, 1/2 for the bits with the coin never seen | 1.5 |

**Build for slide 17.** The three bits and p's value stay visible throughout.
1. Bits 0 1 0. p scans up and finds the first 1 at A[1]. Its value so far is 1.
2. p is paused. w does all of `Write(2)`. Bits 0 0 1.
3. The coin is flipped and the slide splits in two.
4. Left, c = 0: bits 1 0 1. Right, c = 2: bits 0 0 1.
5. p scans down and checks A[0]. Left returns **0**, right returns **1**.

## Section 3, continued: the kinds of adversaries (2.5 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 19 | Adversaries differ in when they see the coin | Where the eye sits on the timeline. Strong: right away. Build: oblivious, never; weak, one step later, after p's own step; offline, in advance: the eye is before the coin | 2.5 |

## Section 4: the snapshot attack (4.5 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 20 | The snapshot attack | **Section 4 opens.** A blue panel with the number, the question "Does this also happen with an object you all know?", and a small copy of the map from slide 3 with 4 highlighted | 0 |
| 21 | The classic snapshot has the same problem | The three processes as timelines. Build: an axis for the average sum, with weak at 0 and strong at −1 | 1 |
| 22 | Reminder: a real scan can end in two ways | Collect: read the entries one by one. Build: a scan collects until two in a row match, and returns its own collect; an update scans first, then writes and saves that scan; so a scan can also end when r changed twice, and borrow the scan that r saved | 1.5 |
| 23 | Snapshot attack: the coin picks the scan | Timeline of the attack. Build: coin 1, r writes before the last collect, gives 2; coin −1, r writes after it, gives −6; the average −2 on the axis | 2 |

## Section 5: strong linearizability (7.5 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 24 | Strong linearizability | **Section 5 opens.** A blue panel with the number, the question "What went wrong, and which condition rules it out?", and a small copy of the map from slide 3 with 5 highlighted | 0 |
| 25 | Reminder: the register game went below 1 | The game from slides 14 to 18 in one panel: w writes 2, flips c (0 or 2) and writes c; p reads at any time; the adversary wants a small result. Build: the two averages, 1 for the atomic register and 1/2 for the one built from bits; the question "So what went wrong?" | 0.5 |
| 26 | What went wrong: the coin decides the order of the past | The attack on the register as one run on the timelines of p and w, stopped at the flip: solid is what already happened, dashed is what is still to come. Write(2) is already finished, p's Read is still running, Write(c) has not started. Build: c = 0, the only legal order as three boxes, 1st to 3rd, with the Read last; c = 2, the same with the Read first; frames on Write(2) in both orders, "Write(2) was finished, but the coin still decided its place: 1st or 2nd" | 1 |
| 27 | A history lists every invocation and response | A run as two timelines: p's Read overlaps w's Write(2) and Write(0). Build: **animated**, each start and end drops into a list, the history H; the moment each operation takes effect; **animated**, each invocation moves next to its response, the linearized history | 1.5 |
| 28 | Strong linearizability: the future only adds to the end | The run from slide 27, cut just before the flip: the prefix G in a frame. Build: **animated**, f linearizes G and locks it 🔒 (Read is still open: left out for now); **animated**, c = 0, the new events drop into the history H; **animated**, f linearizes H, and they are only added after f(G); the definition, (L) and (P) | 2 |
| 29 | Our register fails the test: no f(G) fits both coins | The same picture as slide 26, with the prefix G marked: f(G) is fixed now, before the flip, and must contain Write(2). Build: c = 0, f(G) in a frame at the start of the only legal order, it starts with Write(2); c = 2, f(G) starts with Read→1; ≠, and ✕ one f(G) can't start with both, so it is not strongly linearizable **[ours]** | 2.5 |

## Section 6: why it is enough (9 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 30 | Why it is enough | **Section 6 opens.** A blue panel with the number, the question "If an object passes the test, what do we get?", and a small copy of the map from slide 3 with 6 highlighted | 0 |
| 31 | Reminder: the goal is no new attacks | A short reminder: the picture from slide 11 with only the strongly linearizable and the atomic object, in the same places. Start with any strong adversary A′ on the strongly linearizable object. Build: we prove there is a strong adversary A on the atomic object, with the same results (Theorem 4.6); in a box, "**No extra power** for the strong adversary", with "No extra power" large and blue | 1 |
| 32 | Idea: replay the attack with atomic objects, in f's order | On top, the attack: A′ on the strongly linearizable object, with the run on the timelines of p and w: p's op 1 overlaps w's op 2, then w flips and does op 3. Build: a black bar "Apply f" across the slide, f picks one moment for each operation; **animated**, the operations go through the bar on dashed lines and come out in f's order, op 2, then op 1, then the flip and op 3; A runs that order on the atomic object; every operation returns the same ✓ | 1 |
| 33 | Reminder: adversaries differ in when they see the coin | Slide 19 repeated, everything at once, no clicks. The row "Strong" is highlighted, "A must be this one"; at "Offline", "A must not be this one". | 0.5 |
| 34 | Check: no peeking at future coins | On top, a reminder in one strip, as on slide 19: a strong adversary sees each flip right away, never a future one. Below it, A's runs for coin 0 and coin 1 as one track that splits. Build: it splits at the flip ✓; a second track, for the class to judge; it splits before the flip, so A peeked ✕ | 1.5 |
| 35 | The catch: f may place the flip too late | The run on the timelines of p, q and r. Build: **animated**, as on slide 27, each start and end drops into the history H, with the prefix G in a frame: a has finished, b and d have only started; f's two orders as a track; it splits before the flip ✕; **animated**, Lemma 4.8, both flips slide left and become one; now it splits at the flip ✓ | 3 |
| 36 | So everything before the flip is the same | The run of slide 32 as a history, with the prefix G in a frame and the flip outside it, and f's order for coin 0 and for coin 1, still hidden. Build: where does f(G) end? Before the last operation: too short ✕; after the flip: too long ✕; right at the flip, the same f(G) in both ✓; **animated**, the two orders close into one track that splits at the flip ∎ | 1.5 |
| 37 | A strongly linearizable object adds no power to the strong adversary | Only this sentence. Leave this up during questions | 0.5 |

---

# Person 2: limits and the weak adversary

## Recap (2.5 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 38 | Recap: lock the past before the coin is flipped | Tree with a lock before the coin. Build: the strong adversary gains nothing | 1.5 |
| 39 | Two questions are left | A lock and a smaller lock: a weaker condition? Build: an eye and a smaller eye: a weaker adversary? | 1 |

## Section 7: why it is needed (8 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 40 | Why it is needed | **Section 7 opens.** A blue panel with the number, the question "Could a weaker condition do the same job?", and a small copy of the map from slide 3 with 7 highlighted | 0 |
| 41 | The other way: no gain means strongly linearizable runs | The claim of slide 31 the other way round, as two boxes: one strong adversary with plain linearizable objects, matched by some strong adversary with atomic ones, the same results for all coins. Build: then these runs are strongly linearizable | 2 |
| 42 | Build f from the matching atomic run | The implemented run as three timelines. Build: **animated**, as on slide 27, each start and end drops into the history; the matching atomic run; a prefix G in a frame, where only a has finished, so f(G) is b, a, and the rest fades; a longer G, and f(G) grows at the end | 2 |
| 43 | Proof: f(G) is a linearization of G | **Proof.** Three things to check. Build: the third one by contradiction, on a small timeline with two operations, "last" and "new" | 1.5 |
| 44 | It doesn't matter which future we pick | Tree with two futures. Build: the same f(G) boxed in both | 1.5 |
| 45 | The theorem looks at one algorithm at a time | A grid of algorithms, all broken ✕. Build: one algorithm with one adversary ✓ | 1 |

## Section 8: who passes, who fails (6.5 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 46 | Who passes, who fails | **Section 8 opens.** A blue panel with the number, the question "Can we use this in practice?", and a small copy of the map from slide 3 with 8 highlighted | 0 |
| 47 | Check objects one at a time, build them from parts | Three locked objects make a locked system. Build: swapping in a locked part keeps the object locked | 1.5 |
| 48 | Rule of thumb: is the moment known when it happens? | A lock-based operation with its moment marked: always here ✓. Build: the register's read: here, or here? The coin decides ✕ | 2 |
| 49 | Proof: a moment known in time is enough | **Proof.** Three overlapping operations with their dots; f sorts by the dots. Build: it is a linearization ✓; a cut G, and later dots only go to the end ✓; strongly linearizable **[ours, from section 4.7]** | 1.5 |
| 50 | Some well-known implementations pass, others don't | Six small icons. Passes: code in a lock, fine-grained list, universal construction. Build: fails: bit register, Afek et al. snapshot, Herlihy–Wing queue | 1.5 |

## Section 9: a case with no fix, atomic counters (8 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 51 | A case with no fix | **Section 9 opens.** A blue panel with the number, the question "What if the adversary is weaker?", and a small copy of the map from slide 3 with 9 highlighted | 0 |
| 52 | A new game: pick a random checkout line | People standing in √n lines, next to the four-line program. Build: p joins a line and gets score 4 | 2 |
| 53 | The weak adversary wants a long line | Three pictures. Build: the score; the cap of 1.5√n; the glued flip | 1.5 |
| 54 | Atomic counters: the score stays below a constant | The proof as one equation: under 1.5√n others. Build: divided by √n lines; less than 1.5 on average, a constant; the glued flip, so nothing changes in between | 3.5 |
| 55 | We used "atomic" in exactly one place | The coin glued to the whole `fetch&inc`. Build: the same operation cut into many steps | 1 |

## Section 9, continued: implemented counters (17 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 56 | With implemented counters, the score grows like √n | From "< 1.5" to a large "√n", with the conditions of the theorem as tags | 1 |
| 57 | Our example: a counter you could write yourself | The LL/SC loop and its timeline: a failed try, then one that works. Build: the lock, "strongly linearizable" **[ours]** | 1 |
| 58 | The attack: the first step gives the line away | See the build below **[ours]** | 2 |
| 59 | 10,000 processes: a score of 100 instead of 1.5 | **Live:** line chart, see the data below. L runs 200 new rounds per size **[ours]** | 1 |
| 60 | The weaker adversary had more to gain | A table of small timelines, atomic and implemented. The strong adversary gets about √n both times ✓. Build: the weak one goes from less than 1.5 to about √n ✕ **[ours]** | 1 |
| 61 | Any counter: sort by the first step | Everyone in p's line took one step, and p is a random one of them. Nine paused processes. Build: readers, lone writers, overwritten writers; one group has at least a third of the line | 1.5 |
| 62 | Readers: nobody knows p was there | p, with no trace. Build: the four others return 0 to 3; p counts all of them, at least 4 | 2.5 |
| 63 | Lone writers: nobody knows which one is p | Memory with p as A. Build: p as C, same memory; the values the five writers return; their average is at least 2, half of the others | 2.5 |
| 64 | Overwritten writers: p's mark is already gone | p's mark, covered by someone else's. Build: the three others never see p; p counts the rest of its group, at least 3 | 1 |
| 65 | Put together: about √n | A product, one factor per click: 1/3 (p is in the biggest group) × 1/2 (p counts half of it) × 1/3 (the group is a third of the line) × √n (people in the line). Build: about √n/18, so it grows like √n | 2 |
| 66 | With read, write and LL/SC, no condition can save us | The coin glued to the whole operation: no gap. Build: glued to the first step only: always a gap; whatever condition we pick, such a counter still fails | 1.5 |

**Build for slide 58.**
1. p flips and does its LL. Its line is now known. Pause p.
2. Everyone else goes one at a time: a different line finishes, the same line is paused after one step.
3. The four others in p's line finish `fetch&inc`. The counter is 4.
4. p resumes, its SC fails, it retries and returns **4**: everyone else in its line.

**Data for slide 59.** From our simulation, with at most 1.5√n people inside (δ = 0.5).

| n | √n | Atomic, at most | This counter, average |
|---|---|---|---|
| 100 | 10 | 1.40 | 8.2 |
| 400 | 20 | 1.45 | 19.1 |
| 2,500 | 50 | 1.48 | 49.9 |
| 10,000 | 100 | 1.49 | 99.9 |

Put √n on the horizontal axis: one line climbs and the other stays flat.

## Summary (3 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 67 | The whole paper in one table | Two rows, two columns, and one ✓. The bottom right ✕ is marked "read, write, LL/SC". Build: "needed" | 1.5 |
| 68 | Linearizability preserves what can happen, not how likely it is | Three short pieces of advice. Leave this up during questions | 1.5 |

---

# Backup slides

Show these only if someone asks.

| # | For the question | On the slide |
|---|---|---|
| B1 | "Does this happen with other objects?" | The program and two bars: at most 1/2 for atomic, 1 for the Herlihy–Wing queue (pp. 36-37) |
| B2 | "How do you prove Lemma 4.8?" | The three steps as rows of blocks (p. 11) |
| B3 | "How does a strong adversary get √n with atomic counters?" (slide 60) | It sees p's line, fills it, and p gets about √n **[ours]** |
| B4 | "Why does a line have about √n people?" | Three boxes: the average, one line far off, all lines fine (Claim 5.10, p. 31) |
| B5 | "Why is it enough to check each object?" (slide 47) | One run over two objects: each step adds to the end of one order, so also to the end of f (Theorem 4.9, pp. 13-15) |
| B6 | "What was known before this paper?" (slide 2) | Two lines of earlier work: objects (1990, 1993) under "Can it happen?", adversaries (1987, 1988) under "How often?". Build: both lead into this paper, with its three additions |
| B7 | "Can you show the proof line by line?" (slide 36) | **Proof.** Slide 36 as four lines, each with its reason. Build: one line per click, then "A is strong ∎" |
| B8 | "What exactly may each adversary see?" (slide 19) | **Proof.** One rule for all three: if c and d agree on the first k flips, the runs are the same up to flip k+1. Build: what strong, oblivious and weak add to it |
| B9 | "What exactly does the theorem say?" (slide 31) | **Proof.** "Same results" as a picture: the implemented and the atomic run on the timelines of p and w, and one order explains both. Build: Theorem 4.6 with its quantifiers |

# If you run late

| Person | Do this | Saves |
|---|---|---|
| 1 | Slide 14: play one round, then go on | about 1 min |
| 1 | Slide 22: show all the clicks at once and say one sentence, "its own collect if two match, otherwise it borrows" | about 1 min |
| 1 | Slide 23: skip the attack and say the result in one sentence | about 1.5 min |
| 1 | Slide 25: skip it, and say "back to the register game" on slide 26 | 0.5 min |
| 1 | Slide 33: skip it, the strip on slide 34 says the same | 0.5 min |
| 1 | Slide 35: show the picture, and give the lemma in one sentence | about 2 min |
| 2 | Slide 43: do the first two checks, and say the third is a short contradiction | about 1 min |
| 2 | Slide 44: skip, and say it in one sentence on slide 42 | 1 min |
| 2 | Slide 49: say "sort by the dots, and later dots go to the end" | about 1 min |
| 2 | Slide 63: say "a symmetry argument gives half the group size" | about 2 min |

Never cut slides 17, 29, 54 or 58. The rest of the talk depends on them.
