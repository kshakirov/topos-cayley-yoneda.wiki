# Category Theory — Geometry of Computation

We investigate category theory as a mathematical language for representation and computation. Cayley and Yoneda are two experiments within that broader research program.

**Working interpretation.** A category describes possible transformations. A program selects connections, and a machine realizes them over time.

**Method.** Start with small, verifiable constructions and introduce abstractions when they are needed. Machine representations can differ from mathematical structures as long as completed computations preserve the intended semantics.

| Research track | Current state |
|---|---|
| [Symbolic category theory / Wolfram](https://github.com/kshakirov/topos-cayley-yoneda/tree/dev/src) | Symbolic morphisms, composition, Cayley and Yoneda. |
| [Spatial automaton / OCaml](https://github.com/kshakirov/topos-cayley-yoneda/tree/dev/experiments/categorical-automaton) | Byte arena, product and addressable morphisms. APPLY is in progress. [Issue #3](https://github.com/kshakirov/topos-cayley-yoneda/issues/3) |
| [Graph machine / assembly](https://github.com/kshakirov/topos-cayley-yoneda/tree/dev/category-graph-machine) | Initial experiment with direct jumps and memory cells. |

## Next experiment

Verify simple composition, starting at 5, adding 1 to reach 6, and doubling to reach 12. Then resume the product experiment `(5, 3) → ADD → 8`.

The longer-term goal is to test whether unfold/fold can express non-tail recursion without a separate call stack in the experimental machine.

[Engineering decisions in the repository](https://github.com/kshakirov/topos-cayley-yoneda/tree/dev/docs/adr) · [Issues](https://github.com/kshakirov/topos-cayley-yoneda/issues) · [Source](https://github.com/kshakirov/topos-cayley-yoneda/tree/dev)
