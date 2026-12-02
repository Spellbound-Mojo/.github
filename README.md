# Spellbound Mojo

Spellbound Mojo is a collection of open-source libraries in [Mojo](https://www.modular.com/mojo) aimed at building a computer algebra system (CAS) grounded in exact arithmetic and formal verification.

The stack is organized into independent layers: functional programming and concurrency primitives, arbitrary-precision arithmetic, polynomial algebra with checkable certificates, SMT solver bindings, and a higher-order logic (HOL) kernel. Each layer is developed and released as a standalone package, both to keep boundaries between components explicit and so individual libraries can be used outside the CAS.

## Packages

### Functional programming

- **[fp_mojo](https://github.com/Spellbound-Mojo/fp_mojo)** ([docs](https://spellbound-mojo.github.io/fp_mojo/)): Functional programming library and structured asynchronous runtime for Mojo, providing pipelines, lazy iterators, algebraic data types with compile-time exhaustive pattern matching, monadic error handling, and cancelable fibers.

### Exact arithmetic and computer algebra

- **[apn_mojo](https://github.com/Spellbound-Mojo/apn_mojo)** ([docs](https://spellbound-mojo.github.io/apn_mojo/)): Pure-Mojo arbitrary-precision arithmetic and multidimensional arrays: exact integers and rationals, correctly rounded real and complex floating-point numbers, and interval arithmetic, without runtime dependencies on GMP, MPFR, MPC, or Python.
- **[poly_mojo](https://github.com/Spellbound-Mojo/poly_mojo)** ([docs](https://spellbound-mojo.github.io/poly_mojo/)): Exact and validated polynomial algebra built on `apn_mojo`: dense and sparse arithmetic, factorization, Gröbner bases, exact real and complex algebraic roots, cylindrical algebraic decomposition (CAD), and independently checkable certificates.

### Formal reasoning and SMT

- **[judgment](https://github.com/Spellbound-Mojo/judgment)** ([docs](https://spellbound-mojo.github.io/judgment/)): Higher-order logic (HOL) theorem prover for Mojo and Python built around a small checking kernel, supporting HOL polymorphism, out-of-core proof storage, extended-complex scalar reasoning, and OpenTheory v6 proof exchange.
- **[z3_mojo](https://github.com/Spellbound-Mojo/z3_mojo)** ([docs](https://spellbound-mojo.github.io/z3_mojo/)): In-process Mojo bindings for Z3 (`libz3`), providing both a port of the Python Z3 API and a direct 1-to-1 handle layer, with exact integer and rational conversions via `apn_mojo`.
- **[cvc5_mojo](https://github.com/Spellbound-Mojo/cvc5_mojo)** ([docs](https://spellbound-mojo.github.io/cvc5_mojo/)): Mojo bindings for the cvc5 SMT solver mirroring cvc5's Python API, with `apn_mojo` integration for exact arithmetic.
- **[isabelle_bridge](https://github.com/Spellbound-Mojo/isabelle_bridge)** ([docs](https://spellbound-mojo.github.io/isabelle_bridge/)): Isabelle/Scala and Isabelle/ML component for exporting Isabelle/HOL theories and recorded proofs to OpenTheory v6 articles, and replaying OpenTheory articles through Isabelle's kernel.
- **[metitarski_mojo](https://github.com/Spellbound-Mojo/metitarski_mojo)** *(in progress)*: Mojo port of MetiTarski, an automatic theorem prover for inequalities over real-valued special functions.

## Architecture

- `apn_mojo` serves as the exact numeric layer underneath `poly_mojo`, `z3_mojo`, and `cvc5_mojo`.
- `isabelle_bridge` connects Isabelle/HOL and `judgment` via OpenTheory v6, allowing theories and proofs to move in both directions.
- `poly_mojo`, the SMT bindings, and `judgment` supply the algebraic algorithms, decision procedures, and kernel-checked derivations for the planned CAS, with `metitarski_mojo` extending automated reasoning to real-valued special functions.

## Installation and licensing

Most Mojo packages are distributed via the [modular-community](https://prefix.dev/channels/modular-community) Pixi channel; `judgment` is also published on PyPI as `judgment-prover`. Because Mojo and these libraries evolve quickly, refer to each repository's README for supported compiler versions and installation instructions.

All packages are released under the Apache 2.0 license (several with LLVM exceptions). Bug reports, questions, and pull requests are welcome in the respective repositories.
