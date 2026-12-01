# Useful Papers and References

Collected for ikitaku2. Prefer primary sources. Update this file when new relevant work is discussed.

## Platonic / shared representations

- **The Platonic Representation Hypothesis** (Huh, Cheung, Wang, Isola, 2024). arXiv:2405.07987. Neural nets trained on different data/modalities converge on shared statistical models of reality. Compatible with a small set of stable generators that higher diagrams are built from.
- **Plato’s Key** (Hazy Research / Cheng et al., Nov 2025). https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key. Functional evidence: a rotation + global scale lets one LLM use another’s hidden states for factual recall. Supports the idea that base concepts can be transplanted once they stabilize.

## Diagrammatic / operadic / non-commutative composition

- String diagrams (Penrose, Joyal & Street, etc.). Wires = data-carrying edges; boxes = active operations. Composition is wiring. Order and topology matter. Standard graphical language for monoidal categories and non-commutative composition.
- Operads (May, and non-symmetric variants). Collections of operations of various arities with composition rules. Wiring diagrams are a concrete presentation. Non-symmetric operads keep input order strict — matches non-commutative operator composition.
- Algebraic path problems on semirings (Rote 1990, Bauer 1974 path-sum, Griewank reverse-mode literature). Already central to ikitaku2; the diagrammatic view is the graphical counterpart.

## Alternative primitives / hardware-aware function sets

- **ISA-NET / M4 TinyStories and Wikipedia compression** (David Noel Ng, 2026). https://dnhkng.github.io/posts/m4-tinystories/ and https://dnhkng.github.io/posts/isa-net-compression/. Hybrid models built from native ARM ops (FCMGE thresholds, EOR/BSL/EXT logic, CNT popcount, SDOT INT8 dots). Small models that stay in L2, near-cmix compression at far lower memory/speed cost, competitive TinyStories bpb. Empirical evidence that other function sets (logic + popcount + hardware dots) can be effective and cheaper when co-designed with the ISA. Training via straight-through estimators.
- **FP64 Is All You Want, INT8 Is All You Need…** (Mazumder, Calotoiu, Hoefler, arXiv:2609.37693). Ozaki scheme II emulation of high-precision GEMM via low-precision units; combinatorial minimization of GEMM count. Performance engineering for conventional matmul, not a new neuron. Useful as a reference for efficient linear algebra on current hardware.
- **GradIEEEnt half decent** (Tom Murphy VII, SIGBOVIK 2023). http://tom7.org/grad/murphy2023grad.pdf. Humorous existence proof that IEEE-754 rounding error lets repeated “linear” operations implement usable nonlinear transfer functions. Shows the textbook “linear + explicit nonlinearity” ideal is not what machines compute.

## Other

- Behavioral modernity / language timelines (various archaeological and genomic papers). Anatomically modern humans ~300 ka; language capacity by ~135 ka; cumulative culture earlier; large-scale society only after agriculture ~12 ka. Context for why reverse-engineering abstract thought from the “residue” is partial.

Last updated: 2026-12-01
