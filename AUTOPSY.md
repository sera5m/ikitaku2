# ikitaku / ikitaku2 — Comprehensive Autopsy

2026-12-01. Full diagnostic of the original ikitaku reasoner, every failure mode that was discovered, and the formal mathematical frame that replaces it. Written so the notes are usable by the tree (the DAG over the noncommutative semiring). This is the single document that puts the corpse on the table and writes the equations the tree is supposed to obey.

Companion: [SPEC.md](SPEC.md). Original diagnostics live in [ikitaku/engine/MODE_AND_MEMORY.md](https://github.com/sera5m/ikitaku/blob/main/engine/MODE_AND_MEMORY.md) and [ikitaku/DISCOVERIES_2026-11-21.md](https://github.com/sera5m/ikitaku/blob/main/DISCOVERIES_2026-11-21.md).

---

## 0. One-line diagnosis

ikitaku was a budgeted hypothesizer whose memory was a position table, whose higher ranks treated procedures as if they were data, and which had no self, no mode switch, and no non-commutative composition algebra. ikitaku2 replaces the table with a DAG of typed operators over a noncommutative semiring, keeps confidence as a second independent algebra, and represents ideas as jets composed from unbreakable generators.

---

## 1. Exact discoveries that forced the autopsy (2026-11-21 user prompt)

```
thank god i noticed. so we've made several important discoveries recently then

let's take a step back and see if there's more than this going on here....

-we're missing several smaller and less interesting human cognitive tools for logic, and 100% of self directed behavior. it's not a self. what is the self?
-it's dubious to use r-layers above 5. proceedure isn't data, but some advantages are found in treating proceedures like data or meta-operators . this will have to be looked into , as it's something to check
-our memory neurons are awful due to being poor design initially
-ikitaku should be split into frontal lobe and frontoparietal task mode, and the human default mode/active mode/etc focus networks need to be anylized and implemented
-leibniz's characteristica universalis did not go far enough in the math, due to libenz not understanding the non comunicative nature of the operations involved. odd. worth looking into what libenz was doing
-we can use wordnet and other research projects to find and locate synthetic training data
-synthetic training data may not be useful until we replicate something that can even store memory
```

### Observations recorded at the time

- No single “self” organ; typically DMN (medial PFC, PCC, angular, hippocampus) for episode/self-simulation + midline for self-reference + global workspace for momentary decision. Ikitaku has only a text-log diary/self_changes, no queryable self-model or self-directed goals.
- Modes already named in MODE_AND_MEMORY.md (FPN task mode for Iki, DMN replay/self, SN residual/surprise switch, DAN attention). XOR task/default gain required; not implemented.
- R-layers > R5 are dubious as control/meta. Procedure-as-data is a meta-op. Non-commutative composition (cycle+add ≠ add+cycle) is the real issue—Lie/Hegel closer than commutative ranks.
- Leibniz’s characteristica used mostly commutative algebraic ops; missed non-commutative ordered composition. Modern Leibniz algebras are non-associative, non-skew generalizations of Lie algebras (left/right multiplication is a derivation).
- Memory is a position-table (64×64 AFF_KEYS, unknown → slot 7). An id+edge store (src/dst/weight/kind/eligibility) is the prerequisite for WordNet/ConceptNet seeding or any synthetic data.
- Missing ordinary toolkit (WM ops, inhibition, valence×edge, eligibility, tonic-brake selector).
- Cleanest next cut: id+edge semantic net first.

---

## 2. What the original actually was

- Rank ladder R0–R9 (surface → remainder).
- Work as F(x)+c (platonic verb + data + circumstance).
- Typed cells (HYPO, ASSOC, CLUSTER, CONCEPT, VERB, FAMILY, VALUE) with a shared header (kind, rank, conf, valence, pole, locked).
- Association by attribute overlap (Jaccard + cosine + a 64×64 affinity matrix).
- Explicitly “not a neural net.”
- Self-described as “half an organ” (prefrontal stack + thin hippocampal index). Later corrected to “frontoparietal task mode.”

It could score competing readings, run Hegel/Kant/bool16, gate through the ladder, and stop on irreducible remainder. It could not invent operators outside its candidate set, speak English, or act as a persistent self.

---

## 3. Memory autopsy (the first organ that failed)

`g_affinity` is a 64×64 matrix indexed by a hardcoded string list (`AFF_KEYS` in `ikitaku_assoc.inc.cpp`). Lookup is by row number. Any name not in the 64 collapses to slot 7 (`unknown`). Hebb only mutates pairs already in the table and is capped at 64 updates (`IKITAKU_AFF_HEBB_CAP`).

The embedding is the same mistake: 32 hand-assigned axes (repeat is dimension 6, map is 11), not a code that travels with the concept.

| Store | Reality | Failure mode |
|---|---|---|
| `g_affinity[64][64]` | dense co-occurrence of fixed vocab | position, not edge |
| 32-d hand embedding | fixed axes (repeat=6, map=11) | does not travel with the concept |
| session hypos[32] | `parent_a`/`parent_b` are array indices | synthesis breaks on shift |
| r3.slab | real graph with uint32 ids, ≤8 links | affinity never queries it |
| diary | timestamped text | cannot answer “who points here” |
| learned.cat / values.cat | notebooks | not the live store |

Consequence: rename a form, insert a row, or learn a name outside the list and the link is lost or glued to the old index. “Near” means near in the table.

Target already stated in MODE_AND_MEMORY:
- Every form, episode, act is an id.
- A link is `(src, dst, weight, kind, eligibility)`.
- Lookup is “start at these ids and spread.”
- Unknown allocates a new id.
- Hypos point at ids, not array indices.
- Hebb writes only when a modulator bit is set; eligibility lets a later error still change the edge.

Until this cut exists, WordNet, ConceptNet, or any synthetic data is unusable. The 64 keys become seed nodes, not the address space.

---

## 4. Mode and self autopsy

Ikitaku was never a whole brain and should not have been treated as “the prefrontal lobe with extra features.”

| Network | Core | Role | Status in ikitaku |
|---|---|---|---|
| Frontoparietal control (FPN) | dlPFC + inferior parietal | task set, rule, bias onto others | the thing Iki should have been |
| Default mode (DMN) | medial PFC, PCC, angular, hippocampus | episode, self-simulation, unsolved gaps | stub (diary text) |
| Salience (SN) | anterior insula, dACC | “this matters”; flips DMN ↔ task | residual number on a hypo |
| Dorsal attention (DAN) | IPS, FEF | where to look | missing |

A mode does not sense, remember, or move. It writes a temporary gain onto those systems so only task-relevant channels drive the act. Electrically that is biased competition: same cells, different gain on the task-relevant subset.

XOR is required: task gain and default gain cannot both drive at full strength. Both modes may read the others. Boredom that only fidgets is a missing salience→DMN route, not a missing prefrontal feature. Iki during a goal and Iki during replay are the same graph at different gains.

There is no self. Typical substrates (DMN for narrative/episode, cortical midline for self-reference, global workspace for the momentary “I am deciding”) are absent. `diary/self_changes` is a log, not a queryable graph that can answer “what changed when I switched strategy X.” Hence 100 % of self-directed behavior is missing.

### What task-mode keeps and what it drops

Keeps: current task set (goal, constraints, which verbs are legal), working-memory slots for that set only, bias lines onto other organs, halt when the same loop does not drop residual.

Does not keep: sensing (R0 watch / world bus), episode store (diary), the association fabric, valence, the action brake, timed loops (cerebellum / Toplethos).

---

## 5. Rank ladder and procedure autopsy

R5 is the verb (platonic operator). R6–R9 are increasingly control and meta. Treating a procedure as data is a meta-operator move; the rank gates assumed the higher layers were still “data-like” bags. That was dubious.

The real mathematical defect is non-commutativity:
- `cycle + add` ≠ `add + cycle`
- order is meaning

Leibniz’s characteristica universalis used mostly commutative algebraic operations (conjunction-as-multiplication etc.) and therefore could not express ordered composition. Modern Leibniz algebras (non-associative, non-skew-symmetric generalizations of Lie algebras in which left or right multiplication is a derivation) are closer to what is required. The original Lie/Hegel machinery was nearer the right algebra than the commutative rank stack.

---

## 6. Missing ordinary toolkit

- Working-memory ops that survive the call
- Tonic inhibit-all + release-one selector
- Valence that multiplies a link instead of living in a side table
- Eligibility traces and a third-factor (modulator) gate on Hebb
- Real episode index (pointers into the net + timestamp, not prose)
- Sensors that deliver already-separated feature codes
- Mode switch (salience as the mutex)
- Plasticity that is gated, not ungated Hebb

These are the unglamorous pieces that make a mode network actually switch and a self actually persist.

---

## 7. The replacement mathematics (ikitaku2) — for the tree

The core is an algebraic path problem on a DAG over a noncommutative semiring. Every edge carries an operator and a separate confidence. Output is probable causes with calibrated confidences. This section is written so the tree can read the equations directly.

### 7.1 Semiring and the algebraic path problem

A semiring is a set S with two operations ⊕ (additive) and ⊗ (multiplicative) such that:
- (S, ⊕) is a commutative monoid with identity 0
- (S, ⊗) is a monoid with identity 1
- ⊗ distributes over ⊕ on both sides
- 0 is an annihilator for ⊗

The algebraic path problem asks, given a directed graph with edge weights in a semiring, for the ⊕-sum of the ⊗-weights of all paths from s to t:

```
d(s, t) = ⊕_{p ∈ P(s→t)} w(p)     where     w(p) = ⊗_{e ∈ p} w(e)
```

When ⊗ is noncommutative, order is preserved: the product is strictly left-to-right along the path. This is exactly what is required for operator composition. Shortest path is the (min, +) semiring; transitive closure is the (OR, AND) Boolean semiring; the derivative channel of ikitaku2 is the noncommutative operator semiring whose ⊗ is function composition.

### 7.2 Core equation (the thing the tree computes)

A query (source s, target t) is answered by

```
y = ⊕_{p ∈ P(s → t)} ⊗_{e ∈ p} Wₑ ,    Wₑ = (∂ₑ, cₑ)          (1)
```

- ⊗ = ordered composition along a path (non-commutative)
- ⊕ = aggregation across paths
- ∂ = local operator / derivative
- c = confidence

The two channels share the same traversal but use different ⊗/⊕ rules.

### 7.3 Derivative channel = Bauer path-sum

```
D(i → j) = Σ_{P : i → j}  ∂ₑₙ ∘ … ∘ ∂ₑ₂ ∘ ∂ₑ₁          (2)
```

Because the operators are noncommutative, the composition is strictly ordered along the path. Order is tied to real data operations, so it carries meaning. This is the general algebraic path problem lifted to an operator semiring. Bauer (1974) gave the path-sum formula over a computation DAG; Griewank later stated it clearly in the reverse-mode literature. Rote (1990) already noted that partial differentiation is a path problem via the chain rule.

### 7.4 Nodes, edges, paths (what the tree stores)

- **Node** — data state + jet (truncated Taylor series of coefficients). A scientific quantity, an intermediate, or a result.
- **Edge** — typed operator carrying `(∂, c)`. Four kinds:
  - Plain: always fires, differentiated through.
  - Gated: fires only if condition holds; otherwise the path contributes the additive identity (path is not computed).
  - Sealed (vault cell): returns stored result; ∂ channel uses a declared local pattern (sin → cos), not the hidden bytes. Must publish its interface.
  - Opaque-call: external lookup; ∂ channel is identity; only confidence + reference travel.
- **Path** — ordered walk; contribution is the ordered product of its edge operators.
- **Query** — (source, target); answer is aggregated jet + confidence.

Gated edges that are closed contribute the additive identity so that skipping is consistent with the semiring rather than a special case.

### 7.5 Taylor-mode jets

Each node holds a truncated series

```
x(t) = x₀ + x₁ t + x₂ t² + … + xₖ tᵏ
```

The k-th coefficient is the k-th derivative / k!. One forward pass yields every derivative up to the truncation order. Composition of jets does the Faà di Bruno bookkeeping implicitly, one coefficient at a time:

```
(f ∘ g)^{(k)} is obtained by feeding the jet of g into the jet of f
```

This collapses boundary and L’Hôpital casework into “is the coefficient present.” A removable hole like `sin(x)/x` becomes a clean coefficient list. Jets keep curvature and composition geometry that pure first-order gradient descent throws away. The cost is more per edge; the benefit is that nothing is thrown away.

Etymology: Charles Ehresmann coined “jet” around 1951 by analogy to a jet of fluid, a point plus the spray of its derivatives.

### 7.6 Confidence channel (orthogonal algebra)

```
cₚ = ∏_{e ∈ p} cₑ ,     c(y) = 1 − ∏_p (1 − cₚ)     (noisy-OR)     (3)
```

Or max (conservative, no independence assumption). Strengths multiply along a path; they do not sum. An edge can carry a large operator of low confidence or a tiny operator of high confidence. Collapsing the two into one scalar (the usual attention score) loses both.

> **Noisy-OR assumes independent paths.** Paths in a DAG share edges, so noisy-OR over-counts agreeing evidence. Max is the conservative choice. Which aggregator is right is an empirical question to settle during calibration.

### 7.7 Ideas as free algebra of jets

Generators = unbreakable attributes and verbs (not nouns).
Composition = the single operation that builds every expressible idea.
A noun is a stable recurring subgraph of relation edges, named for compression.
The generating set is the central open design choice: too small and some ideas are inexpressible; too large and the unbreakable guarantee collapses.

This is what embeddings reach for with “the company a word keeps.” The difference is that the company is a typed set of relation edges, each with an operator and a confidence, rather than a fuzzy vector neighborhood.

### 7.8 Attention + ikitaku2

Attention is the perception half (scrape, rank, surface candidates).
ikitaku2 is the cognition half (compose the candidates into caused structure with calibrated confidence).
Sense, then reason.

---

## 8. How the new frame answers the old failures

| Old failure | ikitaku2 answer |
|---|---|
| Memory is position table | Content-addressed DAG; links are first-class edges with ids |
| Procedure treated as data | Operators are non-commutative; order is the composition |
| No mode switch / no self | Modes become different gain patterns / different subgraphs over the same operators; self is a persistent subgraph that can be biased or replayed |
| Valence in a side table | Confidence (and later valence) is an orthogonal channel that multiplies / modulates the operator |
| Hypos point at array indices | Nodes and edges are stable ids; parents are edge targets |
| Unknown collapses to slot 7 | New generator or new node is allocated |
| No eligibility / third factor | Modulator and eligibility become edge metadata that gate writes |
| Leibniz stopped at commutative ops | Explicit noncommutative semiring + free algebra of composition |
| Rank layers > R5 dubious | Control and meta are gain patterns and path-selection, not higher data ranks |
| No working memory that survives | Jets and edge eligibility persist; task mode holds only the current rule |

---

## 9. What is established vs what we still have to prove

Established (do not claim as new):
- Algebraic path problems on semirings (Rote, Fink, Griffin, etc.)
- Bauer path-sum formula for derivatives on a computation DAG
- Reverse-mode and Taylor-mode automatic differentiation
- Faà di Bruno formula for higher-order chain rule
- Jets as truncated Taylor series (Ehresmann, modern AD literature)
- Free algebras generated by a set under a single operation
- Noisy-OR and max aggregation for independent / conservative evidence

Novel burden (must be shown by benchmark):
- Orthogonal confidence channel that stays calibrated (when it says 80 % it is right ~80 % of the time).
- Learning / plasticity over typed operator edges rather than scalar weights.
- Choice of generating set that is both expressive and unbreakable.
- Mode switching and a persistent self as gain / subgraph operations on the same DAG.
- That the whole thing is cheaper or more reliable than pure scaling on the tasks we care about.

---

## 10. Immediate next cuts (order matters)

1. Id + edge store (the memory cut). Everything else reads through it. Seed with today’s AFF_KEYS; unknown allocates a new id.
2. Point hypos / parents at ids. Stop using array indices.
3. Implement the four edge kinds and the two channels (⊗ / ⊕ for operators, product / max-or-noisy-OR for confidence).
4. Jet representation on nodes (truncated series).
5. Mode gain as a mask or bias over the same graph; salience as the mutex.
6. Eligibility on the edge. Modulator bit required to commit weight.
7. Calibration harness so that a reported 80 % is right ~80 % of the time.

Do not add more verbs until the generating set is deliberately chosen. Do not collapse the two channels into one scalar. Do not treat procedures as data-like ranks above R5.

---

## 11. Sources of the diagnosis

- User prompt 2026-11-21 (exact text preserved in ikitaku/DISCOVERIES_2026-11-21.md and above).
- MODE_AND_MEMORY.md (2026-09-23).
- BRAIN_MAP.md (older half-organ map).
- SPEC.md (ikitaku2 architecture).
- Conversations that produced the observations on self, modes, non-commutativity, and Leibniz algebras.
- Algebraic path problem literature (Rote 1990, Bauer 1974, Griewank, Griffin, Fink).
- Taylor-mode AD literature (Griewank & Walther, Bettencourt et al., JAX jet).

This document is the single place that puts the corpse on the table and writes the equations the tree is supposed to obey.
