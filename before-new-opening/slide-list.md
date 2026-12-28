# Slide list

57 slides: 29 for Person 1 and 28 for Person 2, plus 5 backups. The slides are in [presentation.html](presentation.html). Slides 4, 12, 16 and 48 are **live**: the class plays on them. The slides are mostly pictures. Everything the presenter needs for a slide is behind the small **i** button in its bottom-right corner (or press I): the sentence to land, what each click shows, what to say and stress, likely questions with answers, what is simplified, what to cut if late, the source pages and the bridge to the next slide. The same notes, with a timer, open in a second window with S. Use I to rehearse; during the talk use S on your own screen, because the I panel shows on the projector if you mirror. The older versions are [before-notes-button/](before-notes-button/presentation.html) (this deck before the notes button, with the shorter notes), [before-design-fixes/](before-design-fixes/presentation.html) (this deck before the projector and emphasis fixes), [before-proofs/](before-proofs/presentation.html) (the same talk without the proofs, with its own slide list and outline), [presentation-more-text.html](presentation-more-text.html) (more text on the slides) and [presentation-slides-only.html](presentation-slides-only.html) (no live slides, no introduction). Their slides have other numbers, so go by the title. The last two don't have the corrections made after the critique. What to say, likely questions and sources are in [talk-outline.md](talk-outline.md), under the same block numbers.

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
| ∎ | end of a proof |

## Three drawings that carry the talk

They come back throughout, so the class learns each picture once.

1. **Timeline:** one line per process, a bar for each operation, and a coin where a flip happens. Slides 4, 7, 9, 13, 15, 17, 18, 26, 34, 38, 39, 44, 46, 49, 55.
2. **Tree of futures:** one path that splits at the coin, with the order so far written at the fork. Slides 19, 20, 21, 30, 35.
3. **Paused processes:** k processes, each stopped after one step. Slides 47, 50, 51, 52, 53.

## Time checks

| Person 1 | You should be starting | Person 2 | You should be starting |
|---|---|---|---|
| 6 min | slide 7 | 2.5 min | slide 32 |
| 7 min | slide 8 | 10.5 min | slide 37 |
| 13.5 min | slide 12 | 17 min | slide 41 |
| 26.5 min | slide 19 | 25 min | slide 45 |
| 33 min | slide 22 | 42 min | slide 56 |
| 45 min | questions | 45 min | questions |

---

# Person 1: the strong adversary

## Block 1: introduction (6 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 1 | Linearizable Implementations Do Not Suffice for Randomized Distributed Computation | Authors, your names | 0.5 |
| 2 | Prove with atomic objects, run with real ones | The algorithm on atomic objects. Build: the swap to real objects; no new results can appear (✓) | 1 |
| 3 | Now let the algorithm flip coins | The same two boxes, each with a coin. Bad runs are rare. Build: the swap; still rare? | 1.5 |
| 4 | Every round is legal, so why do you never win? | **Live:** the class bets on a coin (H or T) and never wins. Build: both orders are legal, and the bookkeeper picks after the coin **[ours]** | 1.5 |
| 5 | Linearizability preserves what can happen, not how likely it is | Only this sentence | 0.75 |
| 6 | The plan: which objects keep the odds? | Four icons, one per click: linearizable, odds can change; strongly linearizable, odds stay the same; anything less strict, odds can change; weaker scheduler, odds can still change | 0.75 |

## Block 2: reminder (1 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 7 | Linearizable: some legal order explains every result | A register that starts at 1, `Write(2)` overlapping `Read`. Build: the order for result 1; the order for result 2 | 1 |

## Block 3: randomness and adversaries (5 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 8 | With coins, we judge by the worst scheduler | One program and schedule, a coin, results 0 and 2, average 1. Build: the adversary makes that average as bad as possible | 1 |
| 9 | Adversaries differ in when they see the coin | Where the eye sits on the timeline. Build, from weakest to strongest: oblivious, never; weak, one step later (after p's own step); strong, right away | 2.5 |
| 10 | In symbols: no adversary can peek | **Proof.** One rule for all three: if c and d agree on the first k flips, the runs are the same up to flip k+1. Build: what oblivious, weak and strong add to it | 1.5 |

## Block 4: what was known, what is new (1.5 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 11 | "Can it happen?" meets "how often?" | Two lines of earlier work: objects (1990, 1993) under "Can it happen?", adversaries (1987, 1988) under "How often?". Build: both lead into this paper, with its three additions | 1.5 |

## Block 5: two examples, register and snapshot (13 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 12 | You are the adversary: make p read a small value | **Live:** the class schedules w and p on an atomic register (W, P), then repeats the schedule 10,000 times (M) | 2 |
| 13 | Atomic register: you can't get below 1 | Build: the four places where the read can land, with the result under each: 1, 2, 2 (coin already seen), and 1 on average; then the proof in one line | 2 |
| 14 | The same register, built from bits | Three bits with value 1. Build: Write, set then clear; Read, up then down | 2 |
| 15 | The attack: pause the read halfway | See the build below | 2.5 |
| 16 | Average 1/2, and nobody looked at the coin | **Live:** the attack is loaded on the register built from bits. M repeats it 10,000 times and the average is about 0.50. Build: two bars, 1 and 1/2 | 1.5 |
| 17 | The classic snapshot has the same problem | The three processes as timelines. Build: an axis for the average sum, with weak at 0 and strong at −1 | 1 |
| 18 | Snapshot attack: the coin picks the scan | Timeline of the attack. Build: coin 1, r writes before the last collect, gives 2; coin −1, r writes after it, gives −6; the average −2 on the axis | 2 |

**Build for slide 15.** The three bits and p's value stay visible throughout.
1. Bits 0 1 0. p scans up and finds the first 1 at A[1]. Its value so far is 1.
2. p is paused. w does all of `Write(2)`. Bits 0 0 1.
3. The coin is flipped and the slide splits in two.
4. Left, c = 0: bits 1 0 1. Right, c = 2: bits 0 0 1.
5. p scans down and checks A[0]. Left returns **0**, right returns **1**.

## Block 6: strong linearizability (6.5 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 19 | What went wrong: the past was still open | Tree of futures for slide 15: Write(2) finished ✓, Read open, and the coin decides the order. Build: "before or after?" | 1.5 |
| 20 | Strong linearizability: the future only adds to the end | The definition in two lines, (L) and (P), beside a tree with the same locked f(G) in both futures | 2.5 |
| 21 | Our register fails the test | Tree of futures, with G: Write(2) finished ✓, Read open. Build: the order for c = 0; the order for c = 2; f(G) must contain Write(2), so it can't start both **[ours]** | 2.5 |

## Block 7: it is sufficient (12 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 22 | Strongly linearizable: the strong adversary gains nothing | Any strong adversary with locked objects. Build: the same results, for all coins, with atomic objects | 1.5 |
| 23 | The theorem, in symbols | **Proof.** "Same results" as a picture: one order explains both runs. Build: Theorem 4.6 with its quantifiers | 1 |
| 24 | Idea: run the atomic operations in f's order | A run with overlapping operations. Build: an arrow f to the same operations in a row; same results ✓ | 1 |
| 25 | Check: no peeking at future coins | Two rows of coins that agree on the first three. Build: A acts the same; from there on it may differ | 1.5 |
| 26 | The catch: f may place the flip too late | The run: a has finished, b and d are still running at the flip. Build: two legal orders; what comes second depends on the coin ✕; Lemma 4.8 moves the flips left ✓; only a is before the flip | 3 |
| 27 | So everything before the flip is the same | Two orders, for two coin results. Build: (P); the last operation is in; the flip is out; so f(G) is the same | 1.5 |
| 28 | The whole proof, in symbols | **Proof.** Slide 27 as four lines, each with its reason. Build: one line per click, then "A is strong ∎" | 2 |
| 29 | Strongly linearizable objects are safe against the strong adversary | Only this sentence. Leave this up during questions | 0.5 |

---

# Person 2: limits and the weak adversary

## Block 8: recap (2.5 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 30 | Recap: lock the past before the coin is flipped | Tree with a lock before the coin. Build: the strong adversary gains nothing | 1.5 |
| 31 | Two questions are left | A lock and a smaller lock: a weaker condition? Build: an eye and a smaller eye: a weaker adversary? | 1 |

## Block 9: it is necessary (8 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 32 | The other way: no gain means strongly linearizable runs | The slide 22 picture, for one strong adversary and plain linearizable objects. Build: then these runs are strongly linearizable | 2 |
| 33 | Build f from the matching atomic run | A run and its matching atomic order, with f(G) boxed. Build: G grows, and f(G) grows at the end | 2 |
| 34 | Proof: f(G) is a linearization of G | **Proof.** Three things to check. Build: the third one by contradiction, on a small timeline | 1.5 |
| 35 | It doesn't matter which future we pick | Tree with two futures. Build: the same f(G) boxed in both | 1.5 |
| 36 | The theorem looks at one algorithm at a time | A grid of algorithms, all broken ✕. Build: one algorithm with one adversary ✓ | 1 |

## Block 10: locality, and who passes the test (6.5 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 37 | Check objects one at a time, build them from parts | Three locked objects make a locked system. Build: swapping in a locked part keeps O locked | 1.5 |
| 38 | Rule of thumb: is the moment known when it happens? | A lock-based operation with its moment marked: always here ✓. Build: the register's read: here, or here? The coin decides ✕ | 2 |
| 39 | Proof: a moment known in time is enough | **Proof.** Three overlapping operations with their dots; f sorts by the dots. Build: (L); a cut G, and (P); strongly linearizable ∎ **[ours, from section 4.7]** | 1.5 |
| 40 | Some well-known implementations pass, others don't | Six small icons. Passes: code in a lock, fine-grained list, universal construction. Build: fails: bit register, Afek et al. snapshot, Herlihy–Wing queue | 1.5 |

## Block 11: the counter game, atomic case (8 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 41 | A new game: pick a random checkout line | People standing in √n lines, next to the four-line program. Build: p joins a line and gets x = 4 | 2 |
| 42 | The weak adversary wants a long line | Three pictures. Build: the score; the cap of K; the glued flip | 1.5 |
| 43 | Atomic counters: the score stays below a constant | The proof as an equation: K − 1 others. Build: divided by √n lines; the average; nothing changes in between; less than 1 + δ; the same proof as a formula | 3.5 |
| 44 | We used "atomic" in exactly one place | The coin glued to the whole `fetch&inc`. Build: the same operation cut into many steps | 1 |

## Block 12: the counter game, implemented case (17 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 45 | With implemented counters, the score grows like √n | From "< 1 + δ" to a large "Ω(√n)", with the conditions of the theorem as tags | 1 |
| 46 | Our example: a counter you could write yourself | The LL/SC loop and its timeline: a failed try, then one that works. Build: the lock, "strongly linearizable" **[ours]** | 1 |
| 47 | The attack: the first step gives the line away | See the build below **[ours]** | 2 |
| 48 | 10,000 processes: a score of 100 instead of 1.5 | **Live:** line chart, see the data below. L runs 200 new rounds per size **[ours]** | 1 |
| 49 | The weaker adversary had more to gain | A table of small timelines, atomic and implemented. The strong adversary gets about √n both times ✓. Build: the weak one goes from less than 1 + δ to about √n ✕ **[ours]** | 1 |
| 50 | Any counter: sort by the first step | What k is, and that p is random. Nine paused processes. Build: readers, lone writers, overwritten writers; one group has at least k/3 | 1.5 |
| 51 | Readers: nobody knows p was there | p, with no trace. Build: the others return 0 to k−2; p returns at least k−1 | 2.5 |
| 52 | Lone writers: nobody knows which one is p | Memory with p as A. Build: p as C, same memory; the values they return; the formula, average ≥ (g − 1)/2 | 2.5 |
| 53 | Overwritten writers: p's mark is already gone | p's mark crossed out by B. Build: the others never see p; p returns at least the group size minus 1 | 1 |
| 54 | Put together: about √n | Build: at least 1/3; Ω(k); k ≈ √n; so Ω(√n); the same as a formula | 2 |
| 55 | With read, write and LL/SC, no condition can save us | The coin glued to the whole operation: no gap. Build: glued to the first step only: always a gap; the statement for any condition C | 1.5 |

**Build for slide 47.**
1. p flips and does its LL. Its line is now known. Pause p.
2. Everyone else goes one at a time: a different line finishes, the same line is paused after one step.
3. The k−1 others in p's line finish `fetch&inc`. The counter is k−1.
4. p resumes, its SC fails, it retries and returns **k−1**.

**Data for slide 48.** From our simulation, with δ = 0.5.

| n | √n | Atomic, at most | This counter, average |
|---|---|---|---|
| 100 | 10 | 1.40 | 8.2 |
| 400 | 20 | 1.45 | 19.1 |
| 2,500 | 50 | 1.48 | 49.9 |
| 10,000 | 100 | 1.49 | 99.9 |

Put √n on the horizontal axis: one line climbs and the other stays flat.

## Block 13: wrap-up (3 min)

| # | Title | On the slide | Min |
|---|---|---|---|
| 56 | The whole paper in one table | Two rows, two columns, and one ✓. The bottom right ✕ is marked "read, write, LL/SC". Build: "needed" | 1.5 |
| 57 | Linearizability preserves what can happen, not how likely it is | Three short pieces of advice. Leave this up during questions | 1.5 |

---

# Backup slides

Show these only if someone asks.

| # | For the question | On the slide |
|---|---|---|
| B1 | "Does this happen with other objects?" | The program and two bars: at most 1/2 for atomic, 1 for the Herlihy–Wing queue (pp. 36-37) |
| B2 | "How do you prove Lemma 4.8?" | The three steps as rows of blocks (p. 11) |
| B3 | "How does a strong adversary get √n with atomic counters?" (slide 49) | It sees p's line, fills it, and p gets k − 1 **[ours]** |
| B4 | "Why is k close to √n?" | Three boxes: the average, one line far off, all lines fine (Claim 5.10, p. 31) |
| B5 | "Why is it enough to check each object?" (slide 37) | One run over two objects: each step adds to the end of one order, so also to the end of f (Theorem 4.9, pp. 13-15) |

# If you run late

| Person | Do this | Saves |
|---|---|---|
| 1 | Slide 12: play one round, then go on | about 1 min |
| 1 | Slide 18: skip the attack and say the result in one sentence | about 1.5 min |
| 1 | Slide 28: skip it; slide 27 is the same proof as a picture | 2 min |
| 1 | Slide 26: show the picture, and give the lemma in one sentence | about 2 min |
| 2 | Slide 34: do the first two checks, and say the third is a short contradiction | about 1 min |
| 2 | Slide 35: skip, and say it in one sentence on slide 33 | 1 min |
| 2 | Slide 39: say "sort by the dots, and later dots go to the end" | about 1 min |
| 2 | Slide 52: say "a symmetry argument gives half the group size" | about 2 min |

Never cut slides 15, 21, 43 or 47. The rest of the talk depends on them.
