# Talk outline: Linearizable Implementations Do Not Suffice for Randomized Distributed Computation

Golab, Higham, Woelfel (arXiv 1103.4690v2). Two speakers, 50 minutes each: 45 of content, 5 of questions.

**Audience:** BSc and MSc students at the last session of the seminar. They already know linearizability, snapshots, consensus, LL/SC and compare-and-swap.

**Message of the whole talk:** linearizability preserves *what can happen*, but not *how likely it is*.

**Format:** slides, with four live ones (5, 14, 18 and 59) where the class plays the adversary. Each of the nine sections opens with a short slide with its number and one question. Read the question out loud and click on. The proofs stay ordinary slides: first a picture, then the same thing in symbols.

**Marks used below**
- **[ours]**: not in the paper; an example or shortcut added for the talk.
- **Cut first**: what to drop if you are running late.
- **Page numbers** are the ones printed on the page. Your PDF viewer shows one more (printed p. 8 is PDF page 9).

## Overview

| Section | Person 1: the strong adversary | Min | Section | Person 2: limits and the weak adversary | Min |
|---|---|---|---|---|---|
| 1 | Introduction, and a rigged bet | 5.5 | | Recap | 2.5 |
| 2 | The model: object, algorithm, adversary | 5 | 7 | Why it is needed | 8 |
| 3 | What an adversary can do: the register | 11 | 8 | Who passes, who fails | 6.5 |
| 3 | The kinds of adversaries | 2.5 | 9 | A case with no fix: atomic counters | 8 |
| 4 | The snapshot attack | 4.5 | 9 | A case with no fix: implemented counters | 17 |
| 5 | Strong linearizability | 7.5 | | Summary | 3 |
| 6 | Why it is enough | 9 | | | |
| | Questions | 5 | | Questions | 5 |

---

# Person 1: the strong adversary

## Introduction, and section 1: a rigged bet (5.5 min)

**Goal:** everyone knows what kind of paper this is, what the talk covers, and why randomness is a problem, before any definition.

**Introduce both speakers (1 min, slide 1)** and the split: first half up to the theorem that fixes the problem, second half the limits of that fix.

**Compare with the other papers of the seminar (1.5 min, slide 2).** Most of them had one shape: an implementation, and a proof that it is linearizable. This one goes the other way: an impossibility result (linearizable is not enough with randomness), plus the mitigation (strong linearizability).

**Likely questions:**
- *Is there an actual lower bound?* Yes, in the second half: Ω(√n) for a weak adversary, compared to a constant with atomic counters (Theorem 5.3).
- *Was this the first paper to notice the problem?* It presents strong linearizability as a new condition and cites nobody who noticed the problem earlier, but it never says outright that it was first. Say exactly that. Backup slide B6 shows the earlier work: linearizability (Herlihy and Wing, 1990) and snapshots (1993) on one side, adversary models (Chor, Israeli and Li, 1987; Abrahamson, 1988) on the other.

**Contents (1 min, slide 3).** The slide lists the nine sections of the talk in three parts: the problem, the fix, its limits. First half: a rigged bet, the model, what an adversary can do, the snapshot attack (the problem), then strong linearizability and why it is enough (the fix). Second half: why it is needed, who passes and who fails, and a case with no fix (its limits). Each part comes in two clicks, first the picture and then its sections. It is only a map, so click quickly and don't explain the words yet.

**The first example, live [ours] (1.5 min, slide 5):** the class bets on a coin while it is in the air. If they're wrong, the bookkeeper counts the bet as *before* the flip, and they lose. If they're right, the bookkeeper counts it as *after* the flip: too late, no bet. They never win.
- The bet is an operation in progress. It overlaps the flip, so both orders are legal.
- The bookkeeper is the scheduler, so the adversary. The last click puts these names on the slide: the bet is an operation, the coin is a flip in the algorithm, the bookkeeper is the adversary.
- Linearizability checks that each round is legal. It doesn't check that the order was fixed before the flip.
- The chance to win is 1/2 in a fair game, and 0 here.

**Then say the message (0.5 min, slide 6):** linearizability preserves what can happen, not how likely it is.

## Section 2: the model (5 min)

**Goal:** the audience keeps three things apart, and knows which one is under attack. Source: section 3, pp. 5-6.

| # | Part | What it is |
|---|---|---|
| 1 | **Object** | The data structure. A **base** object is given, and here its operations take one step. An **implemented** object is code built from other objects, so one operation takes many steps |
| 2 | **Algorithm** | Processes that use the object, and flip coins |
| 3 | **Adversary** | The scheduler of the algorithm: it decides who moves next. With an implemented object, it can stop a process in the middle of an operation |

In the paper, operations on base objects may or may not be atomic. In this talk they always are.

**Reminder of linearizability (1 min, slide 9).** A register starting at 1, with `Write(2)` and an overlapping `Read`. The read may return 1 or 2, and both are legal. The same situation returns in section 3. The linearization point is the instant where an operation takes effect, and the rest of the talk is about *when* those points get decided.

**One word to settle:** "atomic" in this paper means the operation happens in one instant. Some textbooks use it for "linearizable"; this paper does not (footnote, p. 1).

**The distinction to land (1 min, slide 10).** Until now the seminar judged the *object*: is it linearizable? Today that answer is yes, and we judge the *algorithm* that runs on it: can the scheduler attack it through the object?

**The goal of the first half (1.5 min, slide 11).** Same algorithm, same adversary, and we swap the object. We want the adversary to gain nothing by the swap: any attack on the implementation is also an attack on the atomic version. Then the implementation adds no power to the adversary, and the proof done with atomic objects still holds.

| Object | Attacks |
|---|---|
| Atomic | the ones our proof covers |
| Linearizable | the same, plus a new one, for some algorithms |
| Strongly linearizable | no new attack by a strong adversary |

**The line to land:** strongly linearizable does not mean "no attacks". It means "no *new* attacks".

**Careful:** the last row is about the strong adversary only. With a weaker scheduler it can still fail, and that is the second half.

## Section 3: what an adversary can do, on a register (11 min)

**Goal:** the audience plays the adversary, and sees the probabilities change with their own eyes. Source: p. 4.

**First, how we judge (1 min, slide 13).** With coin flips, one schedule no longer gives one result. We ask for the expected result under the *worst* scheduler.

**The program.** R starts at 1. The adversary wants p to read a *small* value. **Live:** on slide 14 the class schedules the steps on the atomic register and tries to get below 1.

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

The best the adversary can do is **1**, even though it sees the coin.

**Proof (last click on slide 15).** The adversary must decide before the flip whether the read comes before `Write(2)`. If it does, p reads 1. If it doesn't, p reads 2 whenever c = 2, and at least 0 whenever c = 0. So the average is at least ½ · 2 + ½ · 0 = 1. ∎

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

The expected value is **1/2**, not 1. **Live:** slide 18 repeats this schedule 10,000 times with new coins.

**The line to land:** the schedule was fixed in advance and nobody looked at the coin, and still the average fell below what an adversary that sees the coin can get on the atomic register. Only the object changed, and it is linearizable.

**Likely questions:**
- *Is this register really linearizable?* Yes. Returning 1 means the read counts as before `Write(2)`; returning 0 means it counts as after `Write(0)`. Both are legal.
- *`Write(0)` is shorter than `Write(2)`; how is the schedule the same?* Reserve enough turns for the longer one. A finished process does nothing with its extra turns. [ours]

## Section 3, continued: the kinds of adversaries (2.5 min)

**Goal:** the audience can tell the three adversaries apart. Source: section 3, pp. 6-7.

| Adversary | What it can do | The class has seen it |
|---|---|---|
| **Strong** | Sees each flip immediately, and can then let anyone move | in the game on slide 14 |
| **Oblivious** | Fixes the whole schedule in advance and never sees a coin | in the attack on slide 17 |
| **Weak** | The flip and that process's *own* next step on a shared object are glued together. Only then can it choose who moves | next, on the snapshot |
| **Offline** | Knows every flip in advance. We only name it, and don't use it | not at all |

**Why this order:** strong is the obvious one and oblivious is the other extreme, and the class has just met both. Weak is easier to place once both ends are known, and the snapshot uses it right away. None of these three can see future flips. The one that can is called **offline** in the paper (p. 7). It comes last, and slide 34 checks that our adversary isn't secretly one.

**The line to land:** the oblivious adversary on the bit register (1/2) beat the strong one on the atomic register (1). Weakening the adversary does not rescue us.

**Likely question:** *Is linearizability enough against an oblivious adversary?* No. The register example breaks with exactly that adversary (p. 4).

**In symbols (backup slide B8, only if someone asks).** c is the list of coin results, A(c) the schedule, H_c the run that comes out. Source: p. 7.

> If c and d agree on the first k flips, then H_c and H_d are the same up to flip k+1.

This holds for all three. Strong adds nothing. Oblivious adds: A(c) is the same for every c. Weak adds: after a flip by p, the next step is p's. Both big proofs use only this rule about the adversary, and slide 34 shows it as a picture.

**Plant this for Person 2:** "glued to the next *step*". When the object is implemented, a step is not the whole operation.

## Section 4: the snapshot attack (4.5 min)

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

**Reminder of the real snapshot (1.5 min, slide 22).** The object is an array with one register per process.
- **Collect:** read all the entries, one by one.
- **Scan, first ending:** collect again and again until two collects in a row match, and return that collect. If others keep writing, this may never happen.
- **Update:** so an update first does a scan of its own, and then writes the new value together with that scan.
- **Scan, second ending:** some process changed twice. Return the scan it saved (a borrowed scan). Its second update started after p's scan did, so the saved scan is recent enough.

**What the adversary uses:** the time of one write by r decides which of the two endings p gets.

**The attack (2 min, slide 23).** r's second update has finished its embedded scan (sum 2) but not its write. p has done one collect before all this, and does its second after q is done.
- c = 1: r writes before p's third collect. p has seen r change twice and borrows r's saved scan: 2.
- c = −1: r stays paused. p's last two collects match, so it returns 2 − 8 = −6.

**Cut first:** the attack; say the three numbers instead (saves about 1.5 minutes).

## Section 5: strong linearizability (7.5 min)

**Goal:** the definition feels like the obvious fix. Source: Definition 4.1, p. 8.

**Reminder (0.5 min, slide 25).** The snapshot came in between, so recall the register game first: the program of w and p, and the two averages, 1 with the atomic register and 1/2 with the one built from bits. The program is the same, so what went wrong?

**What went wrong (1 min, slide 26).** The same thing in both examples. The slide draws the attack on the register as one run, stops it at the flip, and shows the order for each coin. You say the snapshot. At the flip, one operation had finished, and p's operation was *still running*. p's operation had started first, so it overlaps the finished one and may go before or after it. The coin decided which, so it decided the place of an operation that was already over:

| | Finished | Still running | p's operation comes after | p's operation comes before |
|---|---|---|---|---|
| Register | `Write(2)` | `Read` | c = 0, returns 0 | c = 2, returns 1 |
| Snapshot | `update(6)` | `scan` | c = −1, sum −6 | c = 1, sum 2 |

The fix is that **once an order is fixed, the future may only add to its end.**

**Histories (1.5 min, slide 27).** To write the fix down, we need one word. A **history** H is the list of all **invocations** (an operation starts) and **responses** (it returns), in the order they happened. The example is the attack on the register with c = 0. Source: section 3, p. 5.

| | The list |
|---|---|
| History H | inv Read, inv Write(2), resp Write(2), inv Write(0), resp Write(0), resp Read: 0 |
| Linearized | inv Write(2), resp Write(2), inv Write(0), resp Write(0), inv Read, resp Read: 0 |

To linearize, give each operation one moment inside its interval where it takes effect, and gather its invocation and response there. The slide shows this as an animation: only the read's invocation moves past other operations. It may do that because it overlaps both writes. Operations that don't overlap keep their order.

**Careful:** in the paper a history also has the steps inside the operations, and the coin flips. The slide leaves them out.

**Prefix and lock (slide 28).** Stop the same run just before the flip. What we have so far is a prefix G of the history. Ask f to linearize G now, before anybody knows the coin, and lock the answer.

| | Order |
|---|---|
| Locked before the flip, f(G) | Write(2) |
| Added after the flip (c = 0) | Write(0), Read → 0 |

The coin may choose what is added. It can't change what is already there. The slide shows only c = 0. Say in words that c = 2 must keep the same f(G). Slide 29 shows both coins, and there our register fails.

**Definition (simplified).** A set of histories is strongly linearizable if there is a function f, defined on all the histories and all their prefixes, such that:
- **(L)** f(H) is a linearization of H;
- **(P)** if G is a prefix of H, then f(G) is a prefix of f(H).

**Linearizability judges one history at a time. Strong linearizability judges the whole tree of possible futures.**

**On the slide:** one future, c = 0, added after the locked f(G). Both futures, c = 0 and c = 2, come back on slide 29, one under the other.

**The register fails [ours, from the paper's example].** Let G be the run up to the flip. `Write(2)` is complete and the read is pending.
- If c = 0, the read returned 0, so the order is `Write(2)`, `Write(0)`, `Read`. It starts with **Write(2)**.
- If c = 2, the read returned 1, so the order is `Read`, `Write(2)`, `Write(2)`. It starts with **Read**.
- f(G) must contain the completed `Write(2)` and be a prefix of both orders. For c = 0 it would have to be `Write(2)`, for c = 2 it would have to be `Read`, `Write(2)`. There is only one f(G), fixed before the flip, so that is impossible. The slide frames both candidates.

**Likely question:** *May f(G) include an unfinished operation?* Yes. But once included, its position and its response are locked.

## Section 6: why it is enough (9 min)

**Goal:** one real proof, at a pace BSc students can follow. Source: Theorem 4.6, p. 10; proof pp. 15-16.

**Theorem (1 min, slide 31).** The slide is only a short reminder of slide 11, told in the direction of the proof: start with any strong adversary on the strongly linearizable object, and prove there is one on the atomic object with the same results. Stress what this implies: **the strongly linearizable object adds no power to the strong adversary.** In full: replace atomic objects by strongly linearizable ones. Then for every strong adversary A′ on the new program there is a strong adversary A on the atomic program with equivalent results, for every sequence of coin flips.

**In words:** any attack with the strongly linearizable objects is also an attack with the atomic ones. So the implementation adds no power to the strong adversary. This is the goal from slide 11.

**Careful:** it is not the same schedule step by step. A′ can stop inside an operation, and an atomic operation has no inside. A is a translation of A′ with the same results, and building it is the proof.

**In symbols (backup slide B9, only if someone asks).** (A′, M′) ≡ (A, M) means: for every c, one sequential order explains both runs (Definition 3.1, p. 7). If M′ is M with strongly linearizable objects swapped in, then

> for every strong A′ there is a strong A with (A′, M′) ≡ (A, M).

Read it as a game: you bring A′, I answer with A. A may depend on A′, but it must be strong too.

**Proof, step 1: replay the attack (1 min).** Take the history H_c that A′ produces on coins c. Let A run the atomic operations in the order f(H_c). The results match, because f(H_c) is a linearization of H_c. Slide 32 shows this without the symbols: f picks one moment for each operation, and A runs them in that order.

**Step 2: what is left to check (2 min).** A must be a strong adversary too. Slide 33 repeats slide 19 (0.5 min): a strong adversary sees each flip right away, but never a future one. The strip on top of slide 34 keeps that in view. So A must not cheat by using future coins. If c and d agree on the first k flips, A must behave the same up to flip k+1. On slide 34 this is a picture: draw A's run for coin 0 and for coin 1 as one track. It may split at the flip ✓, but not before it ✕.

**Step 3: the catch (3 min).** f may place the *flip itself* too late (example on pp. 10-11). Draw the run first: operation a has finished, and b and d are still running when the coin is flipped. (In the paper they belong to r, p and q.) The slide shows it like slide 27, as a history: inv b, inv d, inv a, resp a, **flip**, resp b, resp d. Before the flip, only a has both its invocation and its response.

| Coin | Order given by f |
|---|---|
| 0 | a, b, d, **flip** |
| 1 | a, **flip**, d, b |

Property (P) holds, but the track splits right after a, before the flip: the bad picture from slide 34. A would need to know the coin before flipping it. **Lemma 4.8:** we can always move each flip to the earliest legal place. Then, whenever an operation comes immediately before a flip in the order, it had really finished before that flip. State this and skip the proof. On slide 35 the two flips slide left until they meet right after a: past b and d, which were still running, but not past a, which had finished. Now the track splits at the flip.

**Step 4: finish (1.5 min) [condensed from the paper].** Show it as a picture on slide 36. Backup slide B7 has the same proof line by line. Let G be the run up to just before flip k+1. It is the same for c and d. The slide draws the run as a history again, with G in a frame, and asks one question: where does f(G) end? Before the last operation is too short, after the flip is too long, so it ends right at the flip. Then the two orders close into one track.
- By (P), f(G) is a prefix of both orders.
- By the lemma, the operation immediately before the flip had finished, so it is in f(G).
- The flip has not started, so it is not in f(G).
- So f(G) is exactly what comes before the flip, in both orders. A behaves the same up to the flip. ∎ So the attack of A′ also works with atomic objects, and the swap added nothing.

**Note:** for several objects at once this uses locality. Say "Person 2 will show we can check objects one at a time".

**Cut first:** show the catch as a single picture and state the lemma in one sentence (saves about 2 minutes).

**Handover line:** "So the swap adds nothing, and the condition is enough. Is it more than we need? And what if the adversary is weaker?"

---

# Person 2: limits and the weak adversary

## Recap (2.5 min)

**Say:** Linearizable objects can change probabilities. Strong linearizability means the past is locked. With it, a strong adversary gains nothing. Two questions remain:
1. Could a weaker condition do the same job?
2. Does it also protect against weaker adversaries?

**Draw:** a branching tree: one locked past, two futures.

## Section 7: why it is needed (8 min)

**Goal:** answer question 1 with "no, in general". Source: Theorem 4.3, pp. 9-10.

**Theorem.** If a strong adversary on the implemented program can be matched by a strong adversary on the atomic program, then the set of histories it produces is strongly linearizable.

**Say it carefully:** the conclusion is about the *runs* of one algorithm with one adversary, not about the whole object. Even with the bit register, an adversary that lets p's read run alone gains nothing, and the object still isn't strongly linearizable.

**Proof idea.** We have to build f. For coins c, let L_c be the matching atomic history. For a prefix G of H_c:

> f(G) = the shortest prefix of L_c that contains every operation completed in G.

Slides 42 to 44 say this without the symbols: "history" for H_c and "atomic run" for L_c. Slide 42 writes the history as invocations and responses, as on slide 27, so the class can see what has finished in G: an operation with both its boxes.

1. **f(G) is a linearization of G** (slide 43; Claim 4.4, p. 9). It has everything that finished in G, by definition. It keeps the real-time order, because L_c does. And everything in it has started in G: suppose some y has not. f(G) is the *shortest* prefix, so it ends with some z that finished in G. Then z finished before y started, so L_c must have z before y. Contradiction.
2. **Prefixes are preserved.** A longer G has more completed operations, so it gives a longer prefix of the same L_c.
3. **It does not depend on which future we pick.** Suppose G fits both coins c and d, which first differ at flip k+1. That flip has not responded in G, so nothing in f(G) comes after it. Before that flip, L_c and L_d agree, because the atomic adversary is strong.

**Likely question:** *So every implementation that isn't strongly linearizable breaks some algorithm?* Be careful. The theorem is about the histories of one algorithm with one adversary. A particular algorithm can still be fine with a merely linearizable object.

**Cut first:** show the formula for f and point 2, and only mention points 1 and 3.

## Section 8: who passes, who fails (6.5 min)

**Goal:** the condition is usable in practice. Sources: Theorem 4.9 (p. 13), Theorem 4.13 (p. 18), section 4.7 (pp. 19-20).

**Two facts, without proof** (backup slide B5 has the idea for the first one):
- **Local:** check each object on its own, and the whole system is fine.
- **Composable:** build objects from strongly linearizable parts, and the result is strongly linearizable.

**Rule of thumb:** it passes if, when a step executes, you already know whether it is the operation's linearization point. A fixed line of code is the simplest case.

**Proof (1.5 min, slide 49) [ours, from section 4.7].** Let f(H) be the operations of H, sorted by the moment they take effect.
- **(L)** These moments are linearization points, so f(H) is a linearization of H.
- **(P)** Cut the run at G. Every moment before the cut is already known, and later ones are sorted behind them. So f(G) is a prefix of f(H). ∎

This covers code in a lock, and the LL/SC counter in section 9.

| Passes | Fails |
|---|---|
| Any sequential code inside a lock | Vidyasankar's register (section 3) |
| Herlihy's universal construction | The snapshot of Afek et al. |
| Fine-grained locked lists | The Herlihy-Wing queue |

**Say "implementation", not "object".** The snapshot of Afek et al. fails, but the universal construction gives a wait-free snapshot that passes.

**Why it matters:** with compare-and-swap in hardware, *every* object has a strongly linearizable implementation.

**Avoid:** the paper also lists LazyList as passing. Its `contains` method has no fixed linearization point, so a sharp listener may challenge that. Use FineList if you need a name. [ours]

**Cut first:** the proof on slide 49 (say "sort by the dots, and later dots go to the end"), then composability.

## Section 9: a case with no fix, atomic counters (8 min)

**Letters here, words on the slides.** The slides fix δ = 0.5, as our simulation does, so K, δ and the formulas with them don't appear there:

| Here and in the paper | On the slides |
|---|---|
| x | the score: the people ahead of p |
| K = (1+δ)√n, for any δ > 0 | at most 1.5√n people inside |
| less than 1+δ | less than 1.5 |
| k, the number of processes in p's line | "the line"; five people on slides 58 and 62 |
| g, the size of the group | "the group" |
| Ω(√n) | grows like √n |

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

**As a formula.** Let b_j be the number on counter j just before p flips. Then E[x] ≤ Σ b_j · 1/√n ≤ (K−1)/√n < 1+δ. This is not on slide 54, only here.

**Pause on step 4:** it is the only place we used "atomic", and it is what breaks next.

## Section 9, continued: implemented counters (17 min)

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

**Explain the surprise right away (1 min, slide 60).** Person 1 said a strongly linearizable object adds no power to the *strong* adversary. That still holds, because it gains nothing *compared to atomic counters*. The adversary here is weak:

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
- **Putting it together (2 min).** Slide 65 shows it as a product: ⅓ · ½ · ⅓ · √n, about √n/18. Say what each factor is. The 18 is only a constant, and not from the paper. Skip the Chernoff bound and the exact expectation.

### 12c. What it means (1.5 min)

If counters are built from read, write and LL/SC, no correctness condition can save us. *Any* condition that some natural LL/SC counter satisfies is met by a counter that still fails.

**Intuition:** it is the gap from slide 60, now for every natural counter of this kind.

**Likely questions:**
- *Can LL/SC even build such counters?* Yes, even wait-free ones (pp. 23-24). That is what makes the result surprising: the counters exist, but none of them is safe.
- *What if the hardware has fetch&inc?* Then that counter is atomic and the problem disappears. The theorem only covers read, write and LL/SC.
- *Does randomizing the counter's own code help?* No. The theorem covers randomized implementations too.
- *The sketch says p gets k, not k−1?* `fetch&inc` returns the previous value, so it is k−1. The Ω(√n) is unchanged.

**Cut first:** the lone-writers argument; just say "a symmetry argument gives half the group size" (saves about 2 minutes).

## Summary (3 min)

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
- **One picture:** the branching tree, introduced in section 6 and reused in the recap and in section 7.
- **Two promises:** Person 1 mentions locality (section 6), and Person 2 delivers it (section 8). Person 1 says "glued to the next step" (section 3), and Person 2 uses it (section 9).

# What the proofs simplify

Nothing on the slides is false, but the proofs take shortcuts. This is what a sharp question could aim at.

| Slide | Shortcut | The full story |
|---|---|---|
| 36, B7 | All objects are treated as one | Allowed by locality (slide 47). If nothing comes before the flip, line 3 on B7 isn't needed |
| 43 | We don't check that the results are right | They are: f(G) is the start of a legal sequential run. If nothing has finished in G, f(G) is empty |
| 49 | One moment per operation, on one of its own steps | There are more general cases, such as one step that decides for several operations (section 4.7) |
| 54 | One fixed situation just before p's flip | Average over all of them. Rounds above the cap score 0, so they only lower the average |
| 53 to 66 | δ is fixed at 0.5, so the cap is 1.5√n and the atomic bound is 1.5 | The theorems hold for every δ > 0 |
| 65 | "At least about" instead of ≥, and half the group instead of (g − 1)/2 | Sometimes the line is too long and breaks the cap, and the round scores 0. The chance of that goes to 0 as n grows (section 5.2) |
| B5 | Two objects, finite runs | The paper covers any number of objects, and infinite runs (pp. 13-15) |
| B8 | Runs agree "up to flip k+1" | In the paper this includes starting that flip, but not its result (p. 7) |
| B9 | All objects are swapped at once | The paper lets you swap only some. It compares the runs after removing the steps inside the operations |

# Left out on purpose

Observation 4.2, the proofs of Lemma 4.8 and Theorems 4.9 and 4.13, timed executions (section 4.6), the compare-and-swap proof (section 4.7.1), the exact expectation calculation (section 5.2) and most of the appendix examples. Lemma 4.8, Theorem 4.9 and the Herlihy-Wing queue have backup slides.
