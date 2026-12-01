# ikitaku / ikitaku2 — Autopsy

2026-12-01. Full diagnostic of the original ikitaku reasoner plus the formal mathematical frame that replaces it. Written so the notes are usable by the tree (the DAG over the noncommutative semiring).

Companion: [SPEC.md](SPEC.md). Original diagnostics live in [ikitaku/engine/MODE_AND_MEMORY.md](https://github.com/sera5m/ikitaku/blob/main/engine/MODE_AND_MEMORY.md) and [ikitaku/DISCOVERIES_2026-11-21.md](https://github.com/sera5m/ikitaku/blob/main/DISCOVERIES_2026-11-21.md).

---

## 0. One-line diagnosis

ikitaku was a budgeted hypothesizer whose memory was a position table, whose higher ranks treated procedures as if they were data, and which had no self, no mode switch, and no non-commutative composition algebra. ikitaku2 replaces the table with a DAG of typed operators over a noncommutative semiring, keeps confidence as a second independent algebra, and represents ideas as jets composed from unbreakable generators.

---

## 1. What the original actually was

- Rank ladder R0–R9 (surface → remainder).
- Work as F(x)+c (platonic verb + data + circumstance).
- Typed cells (HYPO, ASSOC, CLUSTER, CONCEPT, VERB, FAMILY, VALUE) with a shared header (kind, rank, conf, valence, pole, locked).
- Association by attribute overlap (Jaccard + cosine + a 64×64 affinity matrix).
- Explicitly “not a neural net.”
- Self-described as “half an organ” (prefrontal stack + thin hippocampal index). Later corrected to “frontoparietal task mode.”

It could score competing readings, run Hegel/Kant/bool16, gate through the ladder, and stop on irreducible remainder. It could not invent operators outside its candidate set, speak English, or act as a persistent self.

---

## 2. Memory autopsy (the first organ that failed)

`g_affinity` is a 64×64 matrix indexed by a hardcoded string list (`AFF_KEYS`). Lookup is by row number. Any name not in the 64 collapses to slot 7 (`unknown`). Hebb only mutates pairs already in the table and is capped at 64 updates.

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

Until this cut exists, WordNet, ConceptNet, or any synthetic data is unusable.

---

## 3. Mode and self autopsy

Ikitaku was never a whole brain and should not have been treated as “the prefrontal lobe with extra features.”

| Network | Core | Role | Status in ikitaku |
|---|---|---|---|
| Frontoparietal control (FPN) | dlPFC + inferior parietal | task set, rule, bias onto others | the thing Iki should have been |
| Default mode (DMN) | medial PFC, PCC, angular, hippocampus | episode, self-simulation, unsolved gaps | stub (diary text) |
| Salience (SN) | anterior insula, dACC | “this matters”; flips DMN ↔ task | residual number on a hypo |
| Dorsal attention (DAN) | IPS, FEF | where to look | missing |

XOR is required: task gain and default gain cannot both drive at full strength. Boredom that only fidgets is a missing salience→DMN route.

There is no self. Typical substrates (DMN for narrative/episode, cortical midline for self-reference, global workspace for the momentary “I am deciding”) are absent. `diary/self_changes` is a log, not a queryable graph that can answer “what changed when I switched strategy X.” Hence 100 % of self-directed behavior is missing.

---

## 4. Rank ladder and procedure autopsy

R5 is the verb (platonic operator). R6–R9 are increasingly control and meta. Treating a procedure as data is a meta-operator move; the rank gates assumed the higher layers were still “data-like” bags. That was dubious.

The real mathematical defect is non-commutativity:
- `cycle + add` ≠ `add + cycle`
- order is meaning

Leibniz’s characteristica universalis used mostly commutative algebraic operations (conjunction-as-multiplication etc.) and therefore could not express ordered composition. Modern Leibniz algebras (non-associative, non-skew-symmetric generalizations of Lie algebras in which left or right multiplication is a derivation) are closer to what is required. The original Lie/Hegel machinery was nearer the right algebra than the commutative rank stack.

---

## 5. Missing ordinary toolkit

- Working-memory ops that survive the call
- Tonic inhibit-all + release-one selector
- Valence that multiplies a link instead of living in a side table
- Eligibility traces and a third-factor (modulator) gate on Hebb
- Real episode index (pointers into the net + timestamp, not prose)
- Sensors that deliver already-separated feature codes

These are the unglamorous pieces that make a mode network actually switch and a self actually persist.

---

## 6. The replacement mathematics (ikitaku2)

The core is an algebraic path problem on a DAG over a noncommutative semiring. Every edge carries an operator and a separate confidence. Output is probable causes with calibrated confidences.

### 6.1 Core equation

A query (source s, target t) is answered by

```
y = ⨁_{p ∈ P(s → t)} ⨂_{e ∈ p} Wₑ ,    Wₑ = (∂ₑ, cₑ)          (1)
```

- `⨂` = ordered composition along a path (non-commutative)
- `⨁` = aggregation across paths
- `∂` = local operator / derivative
- `c` = confidence

The derivative channel is Bauer’s path-sum:

```
D(i → j) = Σ_{P : i → j}  ∂ₑₙ ∘ … ∘ ∂ₑ₂ ∘ ∂ₑ₁          (2)
```

Order is tied to real data operations, so it carries meaning. This is the general algebraic path problem (shortest path and transitive closure are other instances) lifted to an operator semiring.

### 6.2 Nodes, edges, paths

- **Node** — data state + jet (truncated Taylor series of coefficients).
- **Edge** — typed operator carrying `(∂, c)`. Four kinds:
  - Plain: always fires, differentiated through.
  - Gated: fires only if condition holds; otherwise the path is the additive identity.
  - Sealed (vault cell): returns stored result; ∂ channel uses a declared local pattern (sin → cos), not the hidden bytes.
  - Opaque-call: external lookup; ∂ channel is identity; only confidence + reference travel.
- **Path** — ordered walk; contribution is the ordered product of its edge operators.
- **Query** — (source, target); answer is aggregated jet + confidence.

### 6.3 Taylor-mode jets

Each node holds a truncated series

```
x(t) = x₀ + x₁ t + x₂ t² + … + xₖ tᵏ
```

The k-th coefficient is the k-th derivative / k!. One forward pass yields every derivative up to the truncation order. Composition of jets does the Faà di Bruno bookkeeping implicitly. This keeps curvature and composition geometry that pure first-order gradient descent throws away.

### 6.4 Confidence channel (orthogonal algebra)

```
cₚ = ∏_{e ∈ p} cₑ ,     c(y) = 1 − ∏_p (1 − cₚ)     (noisy-OR)     (3)
```

Or max (conservative, no independence assumption). Strengths multiply along a path; they do not sum. An edge can carry a large operator of low confidence or a tiny operator of high confidence. Collapsing the two into one scalar (the usual attention score) loses both.

### 6.5 Ideas as free algebra of jets

Generators = unbreakable attributes and verbs (not nouns).  
Composition = the single operation that builds every expressible idea.  
A noun is a stable recurring subgraph of relation edges, named for compression.  
The generating set is the central open design choice: too small and some ideas are inexpressible; too large and the unbreakable guarantee collapses.

### 6.6 Attention + ikitaku2

Attention is the perception half (scrape, rank, surface candidates).  
ikitaku2 is the cognition half (compose the candidates into caused structure with calibrated confidence).  
Sense, then reason.

---

## 7. How the new frame answers the old failures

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

---

## 8. What is established vs what we still have to prove

Established (do not claim):
- Algebraic path problems, Bauer path-sum, reverse-mode AD, Taylor-mode jets, Faà di Bruno, free algebras, noisy-OR / max aggregation.

Novel burden (must be shown by benchmark):
- Orthogonal confidence channel that stays calibrated.
- Learning / plasticity over typed operator edges rather than scalar weights.
- Choice of generating set that is both expressive and unbreakable.
- Mode switching and a persistent self as gain / subgraph operations on the same DAG.
- That the whole thing is cheaper or more reliable than pure scaling on the tasks we care about.

---

## 9. Immediate next cuts

1. Id + edge store (the memory cut). Everything else reads through it.
2. Point hypos / parents at ids.
3. Implement the four edge kinds and the two channels (`⨂` / `⨁` for operators, product / max-or-noisy-OR for confidence).
4. Jet representation on nodes.
5. Mode gain as a mask or bias over the same graph; salience as the mutex.
6. Calibration harness so that a reported 80 % is right ~80 % of the time.

Do not add more verbs until the generating set is deliberately chosen. Do not collapse the two channels into one scalar.

---

## 10. Sources of the diagnosis

- User prompt 2026-11-21 (exact text preserved in ikitaku/DISCOVERIES_2026-11-21.md).
- MODE_AND_MEMORY.md (2026-09-23).
- BRAIN_MAP.md (older half-organ map).
- SPEC.md (ikitaku2 architecture).
- Conversations that produced the observations on self, modes, non-commutativity, and Leibniz algebras.

This document is the single place that puts the corpse on the table and writes the equations the tree is supposed to obey.
