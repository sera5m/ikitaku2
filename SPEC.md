# ikitaku2 — Architecture Spec

> Living architecture spec for ikitaku2: formal reasoning over scientific data, built as an algebraic path problem on a DAG over a noncommutative semiring, where every edge carries an operator and a separate confidence. Output: probable causes with calibrated confidences. Each claim is marked as established or as our burden to prove.

Canonical working copy (editable Page): https://cursor.com/canvas/store-b3942873-62e9-428d-a3a9-eba8ebaf3937/c9e01115-17b6-4513-bfe2-13debd9d3c1f

## Contents
- [Overview and thesis](#overview-and-thesis)
- [Core model](#core-model)
- [Nodes, edges, paths](#nodes-edges-paths)
- [Edge types](#edge-types)
- [Higher-order: Taylor-mode jets](#higher-order-taylor-mode-jets)
- [Confidence channel](#confidence-channel)
- [Representing ideas](#representing-ideas)
- [Attention + ikitaku2: two halves](#attention--ikitaku2-two-halves)
- [Why it wasn't done before](#why-it-wasnt-done-before)
- [topelethos primitives to build](#topelethos-primitives-to-build)
- [Training ikitaku](#training-ikitaku)
- [Grounding theory](#grounding-theory)
- [Prior art and the gap](#prior-art-and-the-gap)
- [Open design questions](#open-design-questions)

## Overview and thesis

ikitaku2's core is an algebraic path problem on a DAG over a noncommutative semiring: multiply along a path (operator composition, order matters), aggregate across paths. Automatic differentiation is the calculus instance of it, and confidence rides alongside as a second, independent algebra.

The product goal is formal reasoning in LLM-style systems: detect underlying patterns in scientific data and output probable causes, each with a calibrated confidence. The stance is that this is a graph-traversal and function-composition problem, not a high-dimensional optimization problem.

- Edges are typed operators, not scalars, so the derivative structure survives instead of collapsing to one number.
- Strength and confidence are separate channels with separate algebras. This is the main novel move.
- Ideas are represented as jets (layered derivatives) composed from unbreakable primitives, not as vectors, programs, or latent axes.
- Attention is the perception half and ikitaku2 is the cognition half: sense, then reason.
- Status marking throughout: established math is cited and not claimed; the novel burden is stated plainly and must be proven by benchmark.

## Core model

The graph is a directed acyclic graph. A query is answered by walking every path between a source and a target, composing edge operators in order along each path, and aggregating across paths. In one line:

```
y = ⨁_{p ∈ P(s → t)} ⨂_{e ∈ p} Wₑ ,    Wₑ = (∂ₑ, cₑ)          (1)
```

Each edge weight `W` is a pair: `∂` is the local operator (the derivative or transform) and `c` is its confidence. `⨂` is composition along a path and `⨁` is aggregation across paths. The two channels use the same traversal but different `⨂`/`⨁` rules (see [Confidence channel](#confidence-channel)).

```
   ┌───────────┐     ∂/c    ┌─────────┐
   │  State B  │◄──────────│ State A │
   │  op+conf  │──────────►│(source) │
   └─────┬─────┘     ∂/c    └────┬────┘
         │ ∂/c                   │ ∂/c
         ▼                       ▼
   ┌───────────┐           ┌─────────┐
   │ Result D  │◄──────────│ State C │
   │ (target)  │    ∂/c    │ op+conf │
   └───────────┘           └─────────┘
```

Two paths run A→B→D and A→C→D. Each edge carries a local operator `∂` and a confidence `c`. The answer at D combines both paths, once for the derivative channel and once for the confidence channel.

The derivative channel is Bauer's path-sum: the derivative between two nodes is the sum, over every connecting path, of the ordered composition of edge derivatives along it. This is the general algebraic path problem (shortest path and transitive closure are other instances) generalized to an operator semiring.

```
D(i → j) = Σ_{P : i → j}  ∂ₑₙ ∘ … ∘ ∂ₑ₂ ∘ ∂ₑ₁          (2)
```

Because the operators are noncommutative, the composition is strictly ordered along the path. Order is tied to real data operations, so it carries meaning.

## Nodes, edges, paths

- **Node** — A data state: a value plus its derivative/coefficient state (a jet, i.e. a truncated Taylor series, for higher orders). A scientific quantity, an intermediate, or a result.
- **Edge** — A typed operator, not a number. A specific transform from one data state to the next, carrying a local derivative and a confidence. Operators do not commute, because each is a real data operation. Edges come in several kinds (next section).
- **Path** — An ordered walk of edges. Its contribution is the ordered product (composition) of its edge operators. Traversing it is evaluating the composed function and its derivative.
- **Graph** — The whole composition as a DAG, with a defined traversal order (forward sweep, reverse sweep, or an elimination order).
- **Query** — A (source, target) pair. The answer is the aggregated derivative state and confidence at the target.

## Edge types

There are four kinds of edge. All of them compose under `⨂` in a path; they differ in when they fire and in what they put in each channel.

| Edge type | Fires when | ∂ channel | Confidence channel |
|---|---|---|---|
| Plain operator | Always on its path | Real local operator, differentiated through | Own confidence c |
| Gated | Only if its condition holds | As plain, if fired; path skipped entirely otherwise | As plain, if fired |
| Sealed (vault cell) | On trigger, returns stored result | Declared local pattern (e.g. sin → cos), not the stored bytes | Own confidence c |
| Opaque-call | On call to external function or lookup | Identity / no-op | Confidence + a reference only |

### Plain operator edge
A differentiable transform carrying the pair `(∂, c)`. This is the default edge and the only kind that is differentiated through directly.

### Gated edge
Fires only on a condition. If the gate is closed the path is skipped entirely: it is not computed, not modified, and contributes nothing. This covers the cases where you must not compute the other path, or must not trigger an edge. A skipped path contributes the additive identity in both channels, so skipping is consistent with the semiring rather than a special case.

### Sealed edge (vault cell)
A vault cell is computation you have chosen to seal, not computation that cannot be done. A sine table is computable, but you treat it as a vault cell when you want it to act as an opaque transform-by-pattern: fixed cost, no differentiation through the stored bytes, no re-derivation on trigger. On trigger it returns the stored result, and the ∂ channel uses the declared local pattern ("this is sin, its derivative is cos") rather than differentiating the blob.

> **Hidden data, exposed contract.** A sealed cell must publish its interface: which transform it represents and its local derivative behavior, while hiding its contents. Without a published pattern the cell cannot be composed correctly, so the pattern must be known, at least locally, to use it.

A vault cell may hold millions of mostly-static bytes, or expose a foreign function, much as the cerebellum exposes functions to the frontal lobe. Those cases do not fit the `(∂, c)` edge type, which is why sealing is a separate edge kind.

### Opaque-call edge
An external call or lookup that is not a differentiable operator. It still participates in composition (`⨂`), but in the ∂ channel it is an identity/no-op, and it carries only a confidence and a reference to what it calls. This keeps Taylor-mode from trying to differentiate a static blob. The difference from a sealed edge: a sealed edge declares a derivative pattern; an opaque-call edge declares none and passes the derivative state through unchanged.

## Higher-order: Taylor-mode jets

For higher derivatives each node holds a truncated Taylor series, a short list of coefficients, instead of one value. Each edge operator pushes the series through its transform. The kth coefficient is the kth derivative divided by k!, so one forward pass yields every derivative up to the truncation order.

```
x(t) = x₀ + x₁ t + x₂ t² + … + xₖ tᵏ
```

This truncated series is a jet: the value plus the stack of derivatives at a point, equivalently the class of functions that agree there up to order k. Composition is feeding one function's output series into the next as its input series. That does the Faà di Bruno bookkeeping implicitly, one coefficient at a time, and it collapses the boundary and L'Hôpital casework into "is the coefficient present." A removable hole like `sin(x)/x` becomes a clean coefficient list with no division by zero.

Jets are what separates this from gradient descent. Gradient descent needs only first-order behavior at a point, one Jacobian and one step direction; it never represents the shape of the function. A jet keeps curvature and composition behavior, the local geometry. The cost is more per edge; the benefit is that nothing is thrown away.

Etymology: Charles Ehresmann coined "jet" around 1951 by analogy to a jet of fluid, a point plus the spray of its derivatives. His naming rationale is reported secondhand in the literature rather than quoted from him.

## Confidence channel

Confidence is not a coefficient. It is a separate probabilistic channel on the same graph, with its own semiring. Strengths multiply along a path and aggregate across paths with max or noisy-OR, never plain sum.

```
cₚ = ∏_{e ∈ p} cₑ ,     c(y) = 1 − ∏_p (1 − cₚ)     (noisy-OR)     (3)
```

| Aspect | Derivative channel | Confidence channel |
|---|---|---|
| Value type | Operator / coefficient list | Weight in [0, 1] |
| Along a path | Compose operators (chain rule) | Multiply strengths |
| Across paths | Sum (path-sum) | max or noisy-OR, not plain sum |
| Lives on | Node + edge | Edge metadata |

The channels are orthogonal. An edge can carry a large operator you are unsure of, or a tiny operator you are certain of. A scalar weight, and an attention score (also just a scalar), collapses "how much does this edge transform the signal" and "how sure are we" into one number and loses both. Keeping them separate is the honest representation.

> **Noisy-OR assumes independent paths.** Paths in a DAG share edges, so noisy-OR over-counts agreeing evidence. Max is the conservative choice. Which aggregator is right is an empirical question to settle during calibration, not a given.

## Representing ideas

The carrier of a concept is the jet, not a vector, a program, or a latent axis. Concepts are built from unbreakable primitives, and everything above them is composition.

### Unbreakable functions and the free algebra
The kth layer of a jet is itself an operator, a function, and verbs are functions. So the system composes functions out of unbreakable functions. That is a free algebra: a fixed set of irreducible generators and one operation (compose) that builds every expressible idea. Nothing is a weight tuned into meaning; meaning is which primitives were composed and in what order.

### Nouns are bundles of relations
Nouns are not primitives. A noun is a reference, and it is always described by attributes rather than by the object. "What is water?" gets "blue, wet, a fluid", and "fluid" is itself described by more adjectives and verbs. Objects are abstractions over the atoms below them and their relations to the things around them.

- **Generators** — Unbreakable attributes and verbs (adjectives and relations), not nouns.
- **Object** — A stable, recurring subgraph worth naming for compression. Example: water = a node whose identity is its incident relations (is-fluid, is-wet, transmits-blue, flows-under-gravity).
- **Name** — A handle on a subgraph, not a thing. Strip the edges and only a label is left.
- **Stopping rule** — Compose down only to a level where the subgraph is stable enough to reuse. The atom floor is never required.

This is what embeddings reach for with "the company a word keeps". The difference here is that the company is a typed set of relation edges, each with an operator and a confidence, rather than a fuzzy vector neighborhood.

### The hard design question: the generating set
The expressive power of the system lives in the choice of generators. Too few and some ideas are not expressible. Too many and the primitives become redundant and the unbreakable guarantee is lost. This is the central open design problem (see [Open design questions](#open-design-questions)).

## Attention + ikitaku2: two halves

Attention is a strong relevance filter and should be used as one. It is the perception half. ikitaku2 is the cognition half. They are not rivals; each is half of the question.

```
Raw scientific data ──► Attention (scrape, rank, surface)
      ──► Candidate patterns ──► Jet-graph (compose, with confidence)
      ──► Probable causes + confidences
```

| | Attention (perception) | ikitaku2 (cognition) |
|---|---|---|
| Job | Find what is relevant in raw data | Compose patterns into caused, confident structure |
| Strength | Scraping and ranking at scale | Traceable composition, calibrated output |
| Weakness | Scalar scores; no operators or confidence | Needs a front end to supply candidate patterns |

Attention finds the signal; the jet-graph composes the causes. The full loop is sense, then reason.

## Why it wasn't done before

Path-dependence, not refutation. Nothing here shows the approach is wrong; it was more expensive to make learnable and to run, in an era that rewarded the cheap-to-scale shape.

1. Attention won the benchmarks, so funding, hardware, tooling, and talent poured into scaling points plus attention. Structured approaches (VSA, neurosymbolic) were starved of resources, not disproven.
2. Scalars are differentiable end to end. Backprop needs a smooth landscape, and tunable scalar weights give exactly that. Typed operators, discrete composition, and a confidence algebra break clean differentiability, so how to learn them has to be invented.
3. Hardware. A trillion scalars is one large matrix multiply, which GPUs are built for. A sparse graph of typed operators with per-edge logic is irregular and cache-hostile.

What has changed in 2026: pure scaling is hitting walls in interpretability, hallucination, causal reasoning, and cost. Those are exactly where explicit structure plus calibrated confidence has an opening. The bet is that the pendulum swings back toward structure; it is a bet, not a result.

## topelethos primitives to build

The language rework should abstract the traversal away so the user writes the science, not the bookkeeping. The missing primitives:

1. **Node / data-state type** — Holds a value and its jet: the derivative/coefficient state, a truncated series for higher orders.
2. **Operator-edge type with four variants** — Plain, gated, sealed (vault cell with published interface), and opaque-call, all first-class, each carrying `(∂, confidence)` or the reduced form its kind allows.
3. **Path accumulator** — Runs the path-sum over the noncommutative derivative semiring, plus the parallel confidence aggregation, on forward or reverse sweeps.
4. **Built-in traversal functions** — Library functions that hide the graph walk and composition, so a user composes data operations and gets derivatives and confidence out.
5. **Sealed-cell interface declaration** — A way to declare a sealed cell's published interface: the transform it represents and its local derivative pattern, while the contents stay hidden.

Illustrative sketch of the declaration idea. This is **not** topelethos syntax, only the shape of the contract:

```
sealed sine_table
  contents:   <hidden, millions of static bytes>
  transform:  x -> sin(x)
  derivative: d/dx = cos(x)      # declared pattern, used by the ∂ channel
  confidence: 0.99               # reliability of the stored result
  cost:       fixed

gated refine_step
  when:       residual > tol     # closed gate = path not computed at all
```

> **Commercial make-or-break:** the confidence number must be calibrated. When it says 80%, it should be right about 80% of the time. If it is vibes, a domain expert catches it in one demo. Prioritize calibration and verifiability over raw reasoning cleverness.

## Training ikitaku

> **Placeholder — to be written.** Section stub. Sera to fill in: the training approach, including the deluge-harness work used before and our own training techniques.

Reference dropped here for later: **Plato's Key** (Hazy Research, Nov 2026) — a closed-form rotation and single global scale let one LLM use another's hidden-state representations without gradient descent, as functional evidence for the Platonic Representation Hypothesis (a shared, lower-dimensional geometry across models). Relevant to how ikitaku may reuse or port learned representations.

- Plato's Key — Hazy Research (2026): https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key

## Grounding theory

The skeleton is established math. What is new is a small, sharp surface on top of it. The two lists below are kept apart on purpose.

### Established (do not claim as new)

| Source | What it establishes | Caveat |
|---|---|---|
| Rote 1990, *Path Problems in Graphs* | §6.2 computes partial differentiation as a path problem via the chain rule, tied to vertex elimination and the algebraic path problem | Closest classical statement of the reframing |
| Bauer 1974 | Path-sum formula over a computation DAG | His actual subject is rounding error; the derivative-theory attribution is retrofitted |
| Griewank 2012 | *Who Invented the Reverse Mode?* Clear statement of Bauer's formula; naive expansion is exponential | History paper |
| Griewank & Walther 2008 | *Evaluating Derivatives*: Jacobians by vertex, edge, and face elimination; forward and reverse as extreme orders | Monograph |
| Naumann 2008 | Optimal Jacobian accumulation is NP-complete | Elimination-order cost applies to our traversal |
| Faà di Bruno; Johnson 2002 | Higher-order chain rule, and its modern treatment | |
| Griewank, Utke, Walther 2000; Bettencourt, Johnson, Duvenaud 2019 | Taylor-mode AD; shipped as `jax.experimental.jet` | |
| Betancourt 2018; Saunders 1989 | Jets as layered derivatives, as geometry; the formal form of full geometry versus a point | Naive nesting of first-order AD hides the operators |
| Du et al., ACL 2023 | Gradients are the (+, ×) case of Bauer's path-sum; swapping semirings gives other path statistics | Runs ONE semiring at a time. Does not establish an orthogonal confidence channel |
| Elliott 2018; Wang et al. 2019 | AD as metaprogramming / staged program transformation | Supports the metaprogramming-for-math reading |

Links:
- Rote, *Path Problems in Graphs* (1990): https://page.mi.fu-berlin.de/rote/Papers/pdf/Path+problems+in+graphs.pdf
- Griewank, *Who Invented the Reverse Mode?* (2012): https://ems.press/content/book-chapter-files/27379
- Naumann, *Optimal Jacobian accumulation is NP-complete* (2008): https://www.tau.ac.il/~stoledo/CSC07/naumann.pdf
- Johnson, *The Curious History of Faà di Bruno's Formula* (2002): https://dornsife.usc.edu/sergey-lototsky/wp-content/uploads/sites/211/2023/06/SetPartitionsdiBruno.pdf
- Bettencourt, Johnson, Duvenaud, *Taylor-Mode AD in JAX* (2019): https://mlanthology.org/neuripsw/2019/bettencourt2019neuripsw-taylormode/
- Betancourt, *A Geometric Theory of Higher-Order AD* (2018): https://arxiv.org/abs/1812.11592
- Du et al., *Generalizing Backpropagation for Gradient-Based Interpretability* (ACL 2023): https://aclanthology.org/2023.acl-long.669/
- Elliott, *The simple essence of automatic differentiation* (2018): https://conal.net/papers/essence-of-ad/
- Wang et al., *Shift/Reset the Penultimate Backpropagator* (2019): https://arxiv.org/abs/1803.10228

### Our novel burden (what we must prove)

None of these is claimed by the literature above. Each is a design move to justify, calibrate, and benchmark.

1. The two-channel edge: an operator plus an orthogonal confidence with its own semiring, run on the same graph. Du et al. is one algebra at a time.
2. "Probable causes with calibrated confidences" as an output. No paper claims jet propagation yields this.
3. The jet as the semantic carrier of an idea. The field uses jets only to compute derivatives.
4. Beating gradient descent for scientific reasoning. Gradient descent is not a rival theory of composition; it is a different use of first-order data (minimize a scalar loss). "Weights only establish points" is a fair geometric statement, but it is a bet to prove with benchmarks, not a proven knock.

## Prior art and the gap

The usual carrier of a concept is one of three things. ikitaku2 proposes a fourth.

| Carrier | Examples | Composition | Confidence |
|---|---|---|---|
| Vector | Embeddings; VSA, tensor-product, HRR, hyperdimensional computing (Smolensky 1990, Plate 1995, Kanerva 2009) | Bind / bundle | Implicit in similarity |
| Program | DreamCoder (Ellis et al. 2021); Bayesian program learning (Lake, Salakhutdinov, Tenenbaum 2015) | Program composition | Posterior over programs |
| Latent axis | Disentangled representations, β-VAE | Axis arithmetic | None native |
| **Jet (ikitaku2)** | Layered derivatives as sets and layers on a DAG | Noncommutative path-sum | Own algebra, orthogonal channel |

Fodor and Pylyshyn (1988) made the original argument that plain weight networks lack compositional structure. The complaint is 38 years old; this spec revives it, it does not originate it.

### Closest technical precedents
- Koenderink & van Doorn 1987: the N-jet (intensity plus all spatial derivatives) as the stored representation of an image neighborhood, with receptive fields resembling V1. The strongest precedent, but of a signal, not an abstract idea.
- Pan et al. 2021 (Taylor video features) and Arapin et al. 2026 (Action Jets) store jet coefficients as features, for dynamics rather than concepts.
- Lake et al. 2015 and Ellis et al. 2021 are the nearest in spirit for layers of reusable ideas with confidence, but the object is a program.

> **Verdict.** The conjunction (concept-as-jet, DAG path-sum, separate confidence channel) is genuinely open. The individual pieces are not. The defensible novelty is the worked conjunction, not the slogan "jets instead of points", which has been muttered informally elsewhere.

### Honest caveats
- "Express any meme near-perfectly" is a hope, not a theorem. Nobody has it: VSAs hit capacity and noise limits, program search is intractable.
- A k-jet truncates and is local by construction. It expresses a concept well near a point and worse as you extrapolate.
- A global idea needs many jets stitched across a manifold (which is the DAG again), or an argument that the ideas are locally analytic enough.
- Expressivity must be argued and tested, not assumed.

## Open design questions

Running list for iteration. Each is unresolved.

1. **Generating set** — which unbreakable attributes and verbs, and how to detect redundancy or missing coverage.
2. **Truncation and locality** — how to choose jet order k per concept, and how to stitch jets across a manifold.
3. **Learning** — how typed operators, gates, and the confidence algebra are learned, since scalar backprop no longer applies cleanly.
4. **Elimination order** — traversal cost is NP-complete in general (Naumann 2008); which heuristics and graph shapes keep it tractable.
5. **Confidence aggregation** — max versus noisy-OR given shared edges, and how calibration is measured and enforced.
6. **Sealed-cell trust** — how a published derivative pattern is verified against the stored contents, since the ∂ channel believes the declaration.
7. **Attention interface** — what the perception half hands the graph (candidate patterns, initial confidences) and how they are typed.
