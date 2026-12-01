# ikitaku2

ikitaku2: formal reasoning over scientific data as an algebraic path problem on a DAG over a noncommutative semiring. Edges carry an operator and a separate confidence channel; output is probable causes with calibrated confidences.

## Architecture

See **[SPEC.md](SPEC.md)** for the full architecture spec: the core model, edge types (plain / gated / sealed vault-cell / opaque-call), Taylor-mode jets, the confidence channel, concept-as-jet representation, the attention + ikitaku2 split, grounding theory (established vs. our novel burden), prior art, and open design questions.

## Related

- [sera5m/ikitaku](https://github.com/sera5m/ikitaku) — the original C++ reasoner (depends on toplethos-lang)
- [sera5m/ikitaku-engine](https://github.com/sera5m/ikitaku-engine) — formal reasoner, LLM-invocable under a narrow contract
- [sera5m/ikitaku-galaxy](https://github.com/sera5m/ikitaku-galaxy) — force-graph viewer for concept hierarchies
