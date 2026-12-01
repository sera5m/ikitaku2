# ROATE vs New Ithkuil — why we are not continuing ROATE

Date: 2026-12-01

## What ROATE was supposed to do

ROATE (Reduced Ontological Ambiguity Technical English) was an intermediate representation intended to sit between raw English (or internal verbal thought) and a reasoner / small classifier. Core requirements:

- Closed inventory of atoms and operators (spatial/role markers drawn from Japanese particles, state-change Δ, aggregation Σ, etc.).
- Mandatory expansion or rejection of light verbs and collapsed prepositions so that English surface forms could not silently carry hidden argument structure.
- Evidential / claim-status suffixes (Cyrillic tags or equivalent) so residual entropy was marked rather than invisible.
- Locked alias table: common English phrases expand to a unique base composition; new aliases require human lock.
- Explicit lossy derive/anti-derive step (strip context toward atomic verb, or wrap circumstance).
- Target: lower-entropy tagged form that a miniature classifier or ikitaku-style ladder could consume without recovering structure from co-occurrence statistics.

ROATE was scoped as a hybrid overlay (math symbols + small set of Japanese-style particles + suffixes) that could stay close to English stems. It was never a full independent language.

## Why we are not continuing it

New Ithkuil (https://www.ithkuil.net/) already implements the same intent with a finished, documented morphology:

- Dense, regular morphology that forces case roles, configuration, perspective, affiliation, essence, and evidentiality to be overt.
- Example density: root `-kš-` (felid/cat) + stem/basic spec + default grammar + case → `akšala` for "a cat" as subject/experiencer. Zero residual ambiguity on the categories that are marked.
- Existing toolkits that expose the grammar as structured data (JSON, gloss, compose functions, MCP) so an LLM or classifier does not invent morphology.

The remaining cost for both systems is the same: choosing which categories actually apply to a given thought before the serial channel times out. Once those choices exist, Ithkuil emission is deterministic via the existing composers. Inventing a parallel inventory (ROATE) no longer pays for itself.

ROATE atoms may be more freely composable in some cases (no full morphological slot system). That advantage is real but smaller than the cost of maintaining a second closed inventory and its alias table. If a specific composition is missing from Ithkuil, the cheaper move is to extend the root or affix inventory (or use an adjunct) rather than restart the language.

## Pipeline under evaluation

Stage 0 — English → concepts (via Plato’s Key / Platonic Representation Hypothesis style extraction of weight-space concept groupings).

Then:
1. Ithkuil expansion of the extracted concepts to force remaining ambiguity to be marked or rejected.
2. Translation of the Ithkuil form into ikitaku memetic space (layered F(x)+c bags, non-commutative composition, etc.).

Goal: treat LLM weight groupings as synthetic training data that can be turned into structured concepts for the reasoner.

### Feasibility

- Plato’s Key (Hazy Research, 2026-11-25) shows that factual recall keys can be extracted from early-to-middle layers, rotated, and transferred across models with median ~41 % accuracy on shared facts. Representations are partially interchangeable after a simple linear map. This supports the existence of extractable concept-like structures, but the experiments are limited to factual recall, require overlapping knowledge, and do not cover multi-hop reasoning or open-ended generation.
- Ithkuil expansion is feasible with existing tools (`@zsnout/ithkuil`, christian-oudard compose, ithkapp category picker). The mapping from an extracted concept cluster to a specific set of Ithkuil categories is the open problem; it is the same category-choice problem already identified for human dumps.
- Translation from structured Ithkuil (JSON/gloss) into ikitaku bags is a straightforward projection once the Ithkuil categories are known. No new language invention required.

Overall: the pipeline is feasible as a research prototype for factual and lightly structured concepts. It is not yet a general solution for arbitrary thought. Success rate will be gated by (a) how cleanly concepts can be extracted from weights and (b) how often the category choices for Ithkuil can be made automatically or with light human review.

### Counterexamples that improve the methodology

1. **Non-overlapping knowledge.** If the donor and recipient models do not share the fact, the rotation map fails. Countermeasure: restrict extraction to concepts that appear in a held-out overlap set, or fall back to surface generation + Ithkuil parsing.
2. **Dark memories and non-factual structure.** Only a fraction of latent knowledge is recoverable as keys. Multi-hop or procedural knowledge may not live in the same early-layer key format. Countermeasure: test the pipeline on a set of known multi-hop questions and measure where extraction fails; treat those as cases that must stay in surface English longer.
3. **Category under-determination.** An extracted concept cluster may be compatible with multiple Ithkuil configurations (e.g., different cases or perspectives). Automatic expansion will either guess or reject. Countermeasure: emit a small set of candidate expansions ranked by a simple prior, and require an explicit residual tag when uniqueness fails.
4. **Loss of non-commutative structure.** Ithkuil morphology is largely slot-based. Some ikitaku compositions (ordered operator application, cycle vs anti-cycle) may not have a direct single-word encoding. Countermeasure: allow multi-word Ithkuil phrases or adjuncts for those cases, and record the order explicitly in the ikitaku projection.
5. **Synthetic data contamination.** Using LLM weights as training data risks reinforcing the model’s own biases and hallucinations. Countermeasure: only accept expansions that can be independently verified against a small gold set or that carry a low-confidence evidential.

### Suggested improvements

- Start with a closed test set of factual and simple relational concepts that both Plato’s Key extraction and Ithkuil can handle. Measure end-to-end uniqueness and residual rate before scaling.
- Use the structured composer APIs rather than free-text generation for the Ithkuil step. Constrain the LLM skill to output category choices, not raw Ithkuil strings.
- Keep an explicit reject/unknown path. If category choice is under-determined, emit the surface concept plus an evidential of "unresolved" rather than forcing a form.
- For missing roots, prefer adding a small number of domain-specific roots or using existing affixes over forking the entire morphology. Document any extensions in the same notes directory.
- Log every automatic expansion (source key, chosen categories, resulting form, confidence) so the residual entropy can be measured rather than assumed.

## Status

ROATE is parked. New Ithkuil + existing toolkits is the current intermediate. The pipeline above is a candidate for turning LLM representations into ikitaku-consumable structure; it has not been implemented.
