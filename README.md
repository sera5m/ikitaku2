# ikitaku2

ikitaku2: formal reasoning over scientific data as an algebraic path problem on a DAG over a noncommutative semiring. Edges carry an operator and a separate confidence channel; output is probable causes with calibrated confidences.

## Architecture

See **[SPEC.md](SPEC.md)** for the full architecture spec: the core model, edge types (plain / gated / sealed vault-cell / opaque-call), Taylor-mode jets, the confidence channel, concept-as-jet representation, the attention + ikitaku2 split, grounding theory (established vs. our novel burden), prior art, and open design questions.

See **[AUTOPSY.md](AUTOPSY.md)** for the diagnostic of the prior reasoner and the mathematical frame that replaces it.

## Notes and agent instructions

- **[notes/PAPERS.md](notes/PAPERS.md)** — useful papers (Platonic Representation Hypothesis, Plato’s Key, string diagrams/operads, ISA-NET alternative primitives, etc.).
- **[notes/DIAGRAMMATIC_MECHANISM.md](notes/DIAGRAMMATIC_MECHANISM.md)** — diagrammatic language (edges = data-carrying wires, corners = active operations, path-dependent evaluation) and related conversational residue.
- **[agents.readme.md](agents.readme.md)** — instructions for agents: read the notes first, and update them (and the changelog) whenever design material changes.

## Dependencies

ikitaku2 requires [toplethos](https://github.com/sera5m/toplethos-lang), its language. The language repo is included as the `toplethos-lang` submodule.

```bash
git clone --recurse-submodules https://github.com/sera5m/ikitaku2
```

For an existing clone:

```bash
git submodule update --init
```

## Related

- [sera5m/toplethos-lang](https://github.com/sera5m/toplethos-lang) — toplethos, the language ikitaku2 requires
- [sera5m/ikitaku](https://github.com/sera5m/ikitaku) — the original C++ reasoner (depends on toplethos-lang)
- [sera5m/ikitaku-engine](https://github.com/sera5m/ikitaku-engine) — formal reasoner, LLM-invocable under a narrow contract
- [sera5m/ikitaku-galaxy](https://github.com/sera5m/ikitaku-galaxy) — force-graph viewer for concept hierarchies
