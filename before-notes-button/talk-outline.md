# Talk outline: Linearizable Implementations Do Not Suffice for Randomized Distributed Computation

Golab, Higham, Woelfel (arXiv 1103.4690v2). Two speakers, 50 minutes each: 45 of content, 5 of questions.

**Audience:** BSc and MSc students at the last session of the seminar. They already know linearizability, snapshots, consensus, LL/SC and compare-and-swap.

**Message of the whole talk:** linearizability preserves *what can happen*, but not *how likely it is*.

**Format:** slides, with four live ones (4, 12, 16 and 48) where the class plays the adversary. The proofs stay ordinary slides: first a picture, then the same thing in symbols.

**Marks used below**
- **[ours]**: not in the paper; an example or shortcut added for the talk.
- **Cut first**: what to drop if you are running late.
- **Page numbers** are the ones printed on the page. Your PDF viewer shows one more (printed p. 8 is PDF page 9).

## Overview

| # | Person 1: the strong adversary | Min | # | Person 2: limits and the weak adversary | Min |
|---|---|---|---|---|---|
| 1 | Introduction: the question, the bet, the message | 6 | 8 | Recap | 2.5 |
| 2 | Reminder: linearizability (one slide) | 1 | 9 | Strong linearizability is necessary | 8 |
| 3 | Randomness and adversaries | 5 | 10 | Locality, and who passes the test | 6.5 |
| 4 | What was known, what is new (one slide) | 1.5 | 11 | The counter game, atomic case | 8 |
| 5 | Two examples: register and snapshot | 13 | 12 | The counter game, implemented case | 17 |
| 6 | Strong linearizability | 6.5 | 13 | Wrap-up | 3 |
| 7 | It is sufficient | 12 | | | |
| | Questions | 5 | | Questions | 5 |

---

# Person 1: the strong adversary

## 1. Introduction (6 min)

**Goal:** everyone knows what question the paper asks, and its answer, before any definition.

**Ease in with something they know.** We prove an algorithm correct with atomic objects, then run it with real, implemented ones. Linearizability makes that swap safe: every result of the real program was already possible in the atomic one.

**Change one thing.** Now the algorithm flips coins. Its promise is about probability: "fast on average", not "never a bad run". Is the swap still safe? Let the class guess.

**Play it live [ours]:** the class bets on a coin while it is in the air. If they're wrong, the bookkeeper counts the bet as *before* the flip, and they lose. If they're right, the bookkeeper counts it as *after* the flip: too late, no bet. They never win.
- The bet is an operation in progress. It overlaps the flip, so both orders are legal.
- The bookkeeper is the scheduler.
- Linearizability checks that each round is legal. It doesn't check that the order was fixed before the flip.

**Then say the message**, and give the plan as one question: which swaps keep the odds?
1. Swap atomic objects for **linearizable** ones: the odds can change.
2. Swap them for **strongly linearizable** ones: the odds stay the same.
3. Use **anything less strict**: in general, the odds can still change.
4. Change the opponent instead: with a **weaker scheduler**, the odds can still change, even with strongly linearizable objects. For counters built from read, write and LL/SC, no condition fixes it.

Person 1 covers the first two, Person 2 the last two.

## 2. Reminder: linearizability (1 min, one slide)

**Goal:** wake up one idea, not teach it. The audience knows linearizability well.

**Show:** a register starting at 1, with `Write(2)` and an overlapping `Read`. The read may return 1 or 2, and both are legal. The same situation returns in block 5.

**Say:** the linearization point is the instant where an operation takes effect. The rest of the talk is about *when* those points get decided.

**One word to settle:** "atomic" in this paper means the operation happens in one instant. Some textbooks use it for "linearizable"; this paper does not (footnote, p. 1).

## 3. Randomness and adversaries (5 min)

**Goal:** the audience can tell the three adversaries apart.

**Say:** With coin flips, one schedule no longer gives one result. We ask for the expected result under the *worst* scheduler.

| Adversary | What it can do |
|---|---|
| **Oblivious** | Fixes the whole schedule in advance and never sees a coin |
| **Weak** | The flip and that process's *own* next step on a shared object are glued together. Only then can it choose who moves |
| **Strong** | Sees each flip immediately, and can then let anyone move |

Go from the weakest to the strongest. None of these can see future flips.

**Likely question:** *Is linearizability enough against an oblivious adversary?* No. It is the weakest of the three, but the register example in block 5 breaks with exactly that adversary (p. 4).

**Draw:** three short timelines, with a blindfold, glue, or a gap after the coin.

**In symbols (1.5 min, slide 10).** c is the list of coin results, A(c) the schedule, H_c the run that comes out. Source: p. 7.

> If c and d agree on the first k flips, then H_c and H_d are the same up to flip k+1.

This holds for all three. Oblivious adds: A(c) is the same for every c. Weak adds: after a flip by p, the next step is p's. Strong adds nothing. Both big proofs use only this rule about the adversary.

**Plant this for Person 2:** "glued to the next *step*". When the object is implemented, a step is not the whole operation.

## 4. What was known, what is new (1.5 min, one slide)

**Goal:** show the gap this paper fills, just before the example that proves the gap is real. By now the class knows all the words on the slide.

**The slide:**

| Question | Already explored |
|---|---|
| **Can it happen?** | **Linearizability** (Herlihy and Wing, 1990): implemented objects give only results that atomic ones could give. And many linearizable objects: registers, snapshots, queues |
| **How often?** | **Adversary models** for randomized algorithms (Chor, Israeli and Li, 1987; Abrahamson, 1988) |

This paper puts the two together: *how often, with implemented objects?* It adds three things:
1. Linearizability is not enough once processes flip coins: the *probabilities* can change.
2. A stronger condition, **strong linearizability**, keeps a strong adversary from gaining anything.
3. For weak adversaries no condition does the same, if the objects are built from read, write and LL/SC.

**Say:** one line of work asked "*can* this result happen?", the other asked "*how often*?" This paper asks how often, with real objects.

**Likely question:** *Was this the first paper to notice the problem?* It presents strong linearizability as a new condition and cites nobody who noticed the problem earlier, but it never says outright that it was first. Say exactly that.

## 5. Two examples: register and snapshot (13 min)

### 5a. The register (10 min)

**Goal:** the audience sees the probabilities change with their own eyes. Source: p. 4.

**The program.** R starts at 1. The adversary wants p to read a *small* value. **Live:** on slide 12 the class schedules the steps on the atomic register and tries to get below 1.

```
w:  R.Write(2);  c := random {0, 2};  R.Write(c)
p:  R.Read()
```

**Atomic R.** The read lands in one of four places:

| Read happens | Returns |
|---|---|
| before both writes | 1 |
| after `Write(2)`, before the flip | 2 |
| after the flip, before `Write(c)` | 2, even though the coin is already known |
| after both | 0 or 2, so 1 on average |

The best the adversary can do is **1**, even if it is strong.

**Proof (last click on slide 13).** The adversary must decide before the flip whether the read comes before `Write(2)`. If it does, p reads 1. If it doesn't, p reads 2 whenever c = 2, and at least 0 whenever c = 0. So the average is at least ½ · 2 + ½ · 0 = 1. ∎

**Implemented R** (Vidyasankar's construction, from bits A[0], A[1], A[2]). The value is the index of the first 1.
- `Write(v)`: set A[v] to 1, then clear the bits below it, going down.
- `Read`: scan up to the first 1, then scan back down. If a lower bit is now 1, take that one.

**Run it step by step:**

| Step | A[0] A[1] A[2] | p's candidate |
|---|---|---|
| Start, value 1 | 0 1 0 | none |
| p scans up: sees A[0]=0, A[1]=1, then pauses | 0 1 0 | 1 |
| w does all of `Write(2)` | 0 0 1 | 1 |
| w flips c | 0 0 1 | 1 |
| if c = 0: w does `Write(0)` | **1** 0 1 | 1 |
| if c = 2: w does `Write(2)` | 0 0 1 | 1 |
| p scans down and checks A[0] | | c = 0 gives **0**, c = 2 gives **1** |

The expected value is **1/2**, not 1. **Live:** slide 16 repeats this schedule 10,000 times with new coins.

**The line to land:** the order was the same for both coin results. Even an *oblivious* adversary beats the best *strong* adversary on the atomic register. Weakening the adversary does not rescue us.

**Likely questions:**
- *Is this register really linearizable?* Yes. Returning 1 means the read counts as before `Write(2)`; returning 0 means it counts as after `Write(0)`. Both are legal.
- *`Write(0)` is shorter than `Write(2)`; how is the schedule the same?* Reserve enough turns for the longer one. A finished process does nothing with its extra turns. [ours]

### 5b. The wait-free snapshot (3 min)

**Goal:** show that an object they all know has the same problem. Source: pp. 2-4.

```
p:  scan()
r:  update(2);  update(0)
q:  update(6);  c := random {−1, 1};  update(8·c)
```

All entries start at 0, and the adversary wants a small sum in p's scan.

| Snapshot | Adversary | Expected sum |
|---|---|---|
| Atomic | weak | 0 |
| Atomic | strong | −1 |
| Afek et al. | weak | **−2** |

**The attack.** r's second update has finished its embedded scan (sum 2) but not its write. p has done one collect before all this, and does its second after q is done.
- c = 1: r writes before p's third collect. p has seen r move twice and borrows r's old scan: 2.
- c = −1: r stays paused. p's last two collects match, so it returns 2 − 8 = −6.

**Cut first:** the attack; say the three numbers instead (saves about 1.5 minutes).

## 6. Strong linearizability (6.5 min)

**Goal:** the definition feels like the obvious fix. Source: Definition 4.1, p. 8.

**Say:** What went wrong? After the flip, the read's place in the order was *still open*. The fix is that **once an order is fixed, the future may only add to its end.**

**Definition (simplified).** A set of histories is strongly linearizable if there is a function f, defined on all the histories and all their prefixes, such that:
- **(L)** f(H) is a linearization of H;
- **(P)** if G is a prefix of H, then f(G) is a prefix of f(H).

**Linearizability judges one history at a time. Strong linearizability judges the whole tree of possible futures.**

**Draw:** a tree that branches at the coin, with f(G) written at the fork.

**The register fails [ours, from the paper's example].** Let G be the run up to the flip. `Write(2)` is complete and the read is pending.
- If c = 0, the read returned 0, so the order is `Write(2)`, `Write(0)`, `Read`. It starts with **Write(2)**.
- If c = 2, the read returned 1, so the order is `Read`, `Write(2)`, `Write(2)`. It starts with **Read**.
- f(G) must contain the completed `Write(2)` and be a prefix of both orders. That is impossible.

**Likely question:** *May f(G) include an unfinished operation?* Yes. But once included, its position and its response are locked.

## 7. It is sufficient (12 min)

**Goal:** one real proof, at a pace BSc students can follow. Source: Theorem 4.6, p. 10; proof pp. 15-16.

**Theorem.** Replace atomic objects by strongly linearizable ones. Then for every strong adversary A′ on the new program there is a strong adversary A on the atomic program with equivalent results, for every sequence of coin flips.

**In words:** the strong adversary gains nothing.

**In symbols (1 min, slide 23).** (A′, M′) ≡ (A, M) means: for every c, one sequential order explains both runs (Definition 3.1, p. 7). If M′ is M with strongly linearizable objects swapped in, then

> for every strong A′ there is a strong A with (A′, M′) ≡ (A, M).

Read it as a game: you bring A′, I answer with A. A may depend on A′, but it must be strong too.

**Proof, step 1: the natural idea (1 min).** Take the history H_c that A′ produces on coins c. Let A run the atomic operations in the order f(H_c). The results match, because f(H_c) is a linearization of H_c.

**Step 2: what is left to check (1.5 min).** A must not cheat by using future coins. If c and d agree on the first k flips, A must behave the same up to flip k+1.

**Step 3: the catch (3 min).** f may place the *flip itself* too late (example on pp. 10-11). Draw the run first: operation a has finished, and b and d are still running when the coin is flipped. (In the paper they belong to r, p and q.)

| Coin | Order given by f |
|---|---|
| 0 | a, b, d, **flip** |
| 1 | a, **flip**, d, b |

Property (P) holds, but A would need to know the coin before flipping it. **Lemma 4.8:** we can always move each flip to the earliest legal place. Then, whenever an operation comes immediately before a flip in the order, it had really finished before that flip. State this and skip the proof.

**Step 4: finish (3.5 min) [condensed from the paper].** Show it as a picture on slide 27, then line by line on slide 28. Let G be the run up to just before flip k+1. It is the same for c and d.
- By (P), f(G) is a prefix of both orders.
- By the lemma, the operation immediately before the flip had finished, so it is in f(G).
- The flip has not started, so it is not in f(G).
- So f(G) is exactly what comes before the flip, in both orders. A behaves the same up to the flip. ∎

**Note:** for several objects at once this uses locality. Say "Person 2 will show we can check objects one at a time".

**Cut first:** slide 28, because slide 27 is the same proof as a picture (saves 2 minutes). Then show the catch as a single picture and state the lemma in one sentence (saves about 2 minutes).

**Handover line:** "So the condition is enough. Is it more than we need? And what if the adversary is weaker?"

---

# Person 2: limits and the weak adversary

## 8. Recap (2.5 min)

**Say:** Linearizable objects can change probabilities. Strong linearizability means the past is locked. With it, a strong adversary gains nothing. Two questions remain:
1. Could a weaker condition do the same job?
2. Does it also protect against weaker adversaries?

**Draw:** the same branching tree as block 6.

## 9. Strong linearizability is necessary (8 min)

**Goal:** answer question 1 with "no, in general". Source: Theorem 4.3, pp. 9-10.

**Theorem.** If a strong adversary on the implemented program can be matched by a strong adversary on the atomic program, then the set of histories it produces is strongly linearizable.

**Say it carefully:** the conclusion is about the *runs* of one algorithm with one adversary, not about the whole object. Even with the bit register, an adversary that lets p's read run alone gains nothing, and the object still isn't strongly linearizable.

**Proof idea.** We have to build f. For coins c, let L_c be the matching atomic history. For a prefix G of H_c:

> f(G) = the shortest prefix of L_c that contains every operation completed in G.

1. **f(G) is a linearization of G** (slide 34; Claim 4.4, p. 9). It has everything that finished in G, by definition. It keeps the real-time order, because L_c does. And everything in it has started in G: suppose some y has not. f(G) is the *shortest* prefix, so it ends with some z that finished in G. Then z finished before y started, so L_c must have z before y. Contradiction.
2. **Prefixes are preserved.** A longer G has more completed operations, so it gives a longer prefix of the same L_c.
3. **It does not depend on which future we pick.** Suppose G fits both coins c and d, which first differ at flip k+1. That flip has not responded in G, so nothing in f(G) comes after it. Before that flip, L_c and L_d agree, because the atomic adversary is strong.

**Likely question:** *So every implementation that isn't strongly linearizable breaks some algorithm?* Be careful. The theorem is about the histories of one algorithm with one adversary. A particular algorithm can still be fine with a merely linearizable object.

**Cut first:** show the formula for f and point 2, and only mention points 1 and 3.

## 10. Locality, and who passes the test (6.5 min)

**Goal:** the condition is usable in practice. Sources: Theorem 4.9 (p. 13), Theorem 4.13 (p. 18), section 4.7 (pp. 19-20).

**Two facts, without proof** (backup slide B5 has the idea for the first one):
- **Local:** check each object on its own, and the whole system is fine.
- **Composable:** build objects from strongly linearizable parts, and the result is strongly linearizable.

**Rule of thumb:** it passes if, when a step executes, you already know whether it is the operation's linearization point. A fixed line of code is the simplest case.

**Proof (1.5 min, slide 39) [ours, from section 4.7].** Let f(H) be the operations of H, sorted by the moment they take effect.
- **(L)** These moments are linearization points, so f(H) is a linearization of H.
- **(P)** Cut the run at G. Every moment before the cut is already known, and later ones are sorted behind them. So f(G) is a prefix of f(H). ∎

This covers code in a lock, and the LL/SC counter in block 12.

| Passes | Fails |
|---|---|
| Any sequential code inside a lock | Vidyasankar's register (block 5a) |
| Herlihy's universal construction | The snapshot of Afek et al. |
| Fine-grained locked lists | The Herlihy-Wing queue |

**Say "implementation", not "object".** The snapshot of Afek et al. fails, but the universal construction gives a wait-free snapshot that passes.

**Why it matters:** with compare-and-swap in hardware, *every* object has a strongly linearizable implementation.

**Avoid:** the paper also lists LazyList as passing. Its `contains` method has no fixed linearization point, so a sharp listener may challenge that. Use FineList if you need a name. [ours]

**Cut first:** the proof on slide 39 (say "sort by the dots, and later dots go to the end"), then composability.

## 11. The counter game, atomic case (8 min)

**Goal:** set up the game and prove the easy half in full. Sources: Figure 4 (p. 24), Theorem 5.2 (p. 25).

**The program.** n processes share √n counters:

```
i := random counter out of √n
x := F[i].fetch&inc()      // returns the value before the increment
F[i].fetch&dec()
return x
```

**Picture it as** checkout lines: pick a random line, and x is how many people are already there.

**The adversary** is weak and wants some process to see a *large* x. Rule: if more than K = (1+δ)√n processes are active at the same time, the score is 0. Without this cap the adversary could simply crowd everyone in.

**Theorem 5.2 (atomic counters).** The expected score is at most (K−1)/√n, which is less than 1+δ. That is constant.

**Proof.**
1. Look at the moment just before p flips. At most K−1 *other* processes are active.
2. Each adds at most 1 to some counter, so all counters together sum to at most K−1.
3. p picks one of √n counters at random, so the expected value there is at most (K−1)/√n.
4. The adversary is weak, so the flip is glued to p's next step. That step is the whole `fetch&inc`, and nobody can get in between. ∎

**As a formula.** Let b_j be the number on counter j just before p flips. Then E[x] ≤ Σ b_j · 1/√n ≤ (K−1)/√n < 1+δ.

**Pause on step 4:** it is the only place we used "atomic", and it is what breaks next.

## 12. The counter game, implemented case (17 min)

**Goal:** main theorem 2. Give the concrete example first, then the general argument. Sources: Theorem 5.3 (p. 26), sketch on pp. 24-25, full proof on pp. 26-31.

**Theorem 5.3.** Build the counters from read, write and load-linked/store-conditional (LL/SC), in any natural way that guarantees progress. Then some weak adversary gets an expected score of Ω(√n).

"Natural" means each counter uses its own memory.

### 12a. One concrete counter (6 min) [ours]

```
repeat  v := LL(C)  until  SC(C, v+1) succeeds
return v
```

LL reads C. SC writes only if nobody has written C since your LL.

1. p flips and takes one step, its LL. The coin and that step are glued, but the step **reveals p's counter**, and p is only halfway through. Pause p.
2. Run every other process, one at a time. If it picked a different counter, let it finish completely. If it picked p's counter, pause it after its first step.
3. Now k processes, including p, are paused on the same counter. Let all of them except p finish their `fetch&inc`. The counter is k−1.
4. Resume p. Its SC fails, it retries, and it returns **k−1**.

k is about √n, and at most k+1 processes were ever active at once, so the cap is respected.

**Our simulation of this counter:**

| n | Counters | Cap K | Atomic, at most | This counter |
|---|---|---|---|---|
| 100 | 10 | 15 | 1.4 | about 8 |
| 10,000 | 100 | 150 | 1.5 | about 100 |

**The line to land:** this counter *is* strongly linearizable, because a successful SC is its linearization point. It still fails. So strong linearizability does not help against weak adversaries.

**Explain the surprise right away (1 min, slide 49).** Person 1 said strongly linearizable objects are safe. They are, against the strong adversary, because it gains nothing *compared to atomic counters*:

| Adversary | Atomic counters | Implemented counters | Gain |
|---|---|---|---|
| Strong | about √n: it pauses p right after the flip | about √n | nothing new |
| Weak | less than 1+δ: the flip is glued to the whole `fetch&inc` | about √n | a new gap |

Implementing the counter hands the weak adversary the pause that the strong one always had.

**Likely question:** *Why does the score grow 12 times from n = 100 to 10,000, and not 10?* For n = 100 the line is sometimes too long, the cap K is broken, and that round scores 0. Without the cap the average would be 9.9 instead of 8.2.

### 12b. Any counter (9.5 min)

**Say what k is:** the number of processes in p's line, p included. p went first, and the analysis picks p at random among them. (Big K is the cap.)

**Draw:** k processes, each paused after one step, in three groups. Use these names, because the paper's V and W change meaning between the sketch and the full proof.

| Group | First step | If p is in this group | p returns at least |
|---|---|---|---|
| **Readers** | Not a successful write | p left no trace. Let the other k−1 finish, then run p | k−1 |
| **Lone writers** | Writes where nobody else in the group did | Symmetry (below) | about half the group size, on average |
| **Overwritten writers** | Writes where another group member also did | p went first, so its mark was overwritten. Let all the other writers finish; none of them saw p. Then run p | group size − 1 |

**Put it together:** pick p at random among the k. One group has at least k/3 members, so p is in it with probability at least 1/3, and then p returns about k in order of magnitude. As a formula, for the worst case (lone writers): E[x] ≳ ⅓ · ½(k/3 − 1) = Ω(k). Since k is close to √n with high probability, this is Ω(√n).

**How deep to go:**
- **Readers: argue fully (3 min).** Nobody can tell p started. The others get 0, 1, …, k−2, so p gets at least k−1.
- **Lone writers: the symmetry idea (3 min).** Each wrote to a different place, so memory looks the same whichever of them went first. Run them all in a fixed order. They get different values, and p is equally likely to be any of them, so for g writers p gets at least (0 + 1 + … + (g−1))/g = (g−1)/2 on average.
- **Overwritten writers: one or two sentences (1 min).**
- **Putting it together (2 min).** Show the one-line formula. Skip the Chernoff bound and the exact expectation.

### 12c. What it means (1.5 min)

If counters are built from read, write and LL/SC, no correctness condition can save us. *Any* condition that some natural LL/SC counter satisfies is met by a counter that still fails.

**Intuition:** it is the gap from slide 49, now for every natural counter of this kind.

**Likely questions:**
- *Can LL/SC even build such counters?* Yes, even wait-free ones (pp. 23-24). That is what makes the result surprising: the counters exist, but none of them is safe.
- *What if the hardware has fetch&inc?* Then that counter is atomic and the problem disappears. The theorem only covers read, write and LL/SC.
- *Does randomizing the counter's own code help?* No. The theorem covers randomized implementations too.
- *The sketch says p gets k, not k−1?* `fetch&inc` returns the previous value, so it is k−1. The Ω(√n) is unchanged.

**Cut first:** the lone-writers argument; just say "a symmetry argument gives half the group size" (saves about 2 minutes).

## 13. Wrap-up (3 min)

| | Strong adversary | Weak adversary |
|---|---|---|
| Linearizable | Not safe | Not safe |
| Strongly linearizable | **Safe**, and necessary in general | Not safe (counters from read, write, LL/SC) |

**Advice to take home:**
1. "It's linearizable" is not enough if your algorithm flips coins.
2. Design randomized algorithms for the strong adversary. They are then easy to fix.
3. Prefer implementations with a fixed linearization point.

**Last line:** linearizability preserves what can happen, not how likely it is.

---

# Agree on together

- **One vocabulary:** "atomic" means instantaneous, "implemented" means many steps, and "locked" means fixed by strong linearizability.
- **One picture:** the branching tree, introduced in block 6 and reused in blocks 8 and 9.
- **Two promises:** Person 1 mentions locality (block 7), and Person 2 delivers it (block 10). Person 1 says "glued to the next step" (block 3), and Person 2 uses it (blocks 11 and 12).

# What the proofs simplify

Nothing on the slides is false, but the proofs take shortcuts. This is what a sharp question could aim at.

| Slide | Shortcut | The full story |
|---|---|---|
| 10 | Runs agree "up to flip k+1" | In the paper this includes starting that flip, but not its result (p. 7) |
| 23 | All objects are swapped at once | The paper lets you swap only some. It compares the runs after removing the steps inside the operations |
| 28 | All objects are treated as one | Allowed by locality (slide 37). If nothing comes before the flip, line 3 isn't needed |
| 34 | We don't check that the results are right | They are: f(G) is the start of a legal sequential run. If nothing has finished in G, f(G) is empty |
| 39 | One moment per operation, on one of its own steps | There are more general cases, such as one step that decides for several operations (section 4.7) |
| 43 | One fixed situation just before p's flip | Average over all of them. Rounds above the cap score 0, so they only lower the average |
| 54 | ≳ instead of ≥ | Sometimes the line is too long and breaks the cap, and the round scores 0. The chance of that goes to 0 as n grows (section 5.2) |
| B5 | Two objects, finite runs | The paper covers any number of objects, and infinite runs (pp. 13-15) |

# Left out on purpose

Observation 4.2, the proofs of Lemma 4.8 and Theorems 4.9 and 4.13, timed executions (section 4.6), the compare-and-swap proof (section 4.7.1), the exact expectation calculation (section 5.2) and most of the appendix examples. Lemma 4.8, Theorem 4.9 and the Herlihy-Wing queue have backup slides.
