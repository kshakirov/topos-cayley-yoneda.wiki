# Research

We study how categorical composition can be realized operationally. A category as a space of possible transformations and a program as a selection of those transformations is a working interpretation. Addresses and execution order belong to the machine representation.

First verify composition on three objects, then return to product projections and ADD. Unfold/fold and non-tail recursion without a separate machine call stack remain research goals.

## Étude II — Product as a morphism domain

Planned experiment: `(5, 3) → ADD → 8`. Register an outgoing ADD arrow on the product and link it to a result object. The ADD handler obtains both operands through the product projections. The acceptance criterion is that the same APPLY executes arrows from simple objects and products without arity-specific dispatch. [Checklist in issue #3](https://github.com/kshakirov/topos-cayley-yoneda/issues/3)

## History

Symbolic rewriting in Wolfram introduced morphisms as expressions. Cayley and Yoneda explore representation through actions and relations. The assembly experiment models consecutive arrows with direct jumps and memory cells A/B/C. Its expected final value is 110 by inspection of the source.

[Русский](Research-RU)
