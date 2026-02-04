# Reference: Primitives

`CryptoCore.Primitives` provides compact domain identifiers used across the system. The goals of these types are:

- Stable, comparable identifiers for trading and venue concepts.
- Allocation-free parsing and comparisons where feasible.
- Canonical (normalized) representation to minimize ambiguity in pipelines and caches.

## Type Tree

- Types
  - [Asset](Reference-Primitives-Types-Asset)
  - [Symbol](Reference-Primitives-Types-Symbol)
  - [Exchange](Reference-Primitives-Types-Exchange)
  - [Side](Reference-Primitives-Types-Side)

## System-Level Contracts

- **Normalization**: identifiers are normalized to upper-case ASCII where applicable.
- **Validation**: parsing APIs return `false` for invalid input (`Try*`) or throw `FormatException` (`Parse`/`From*`).
- **Comparability**: value semantics are defined explicitly (`IEquatable<T>`, `IComparable<T>`).

