# ADR 002: Rust for the Trust Boundary

## Status
Accepted

## Context
Sprint Runner's sprint runner mode produces structured output: file paths, `git add` lists, shell commands, install instructions. This output originates from an LLM and will be executed against a real repository. The gap between "Claude suggested this" and "the filesystem changed" must be explicitly validated.

## Decision
Rust for the trust boundary: commit plan parsing, path validation, command allowlisting, review gate state machine, and learning database writes. Three crates: `plan-parser`, `review-gate`, `learn-store`.

## Rationale

- **LLM output is untrusted input.** This is the core argument. A hallucinated file path in a `git add` list, a directory traversal in a suggested path, or an unexpected shell command in a commit plan are real risks. Rust's type system lets us define `ValidatedPath` and `ValidatedCommand` as newtypes that *cannot be constructed* without passing validation. A malformed path is a compile-time-prevented category of error, not a runtime check someone might forget.
- **The review gate is a state machine.** "You cannot reach the Commit state without passing through Quiz" is exactly the kind of invariant Rust enums enforce at the type level. An illegal state transition is a compiler error, not a logic bug discovered in production.
- **The surface is small and correct.** The trust boundary is maybe 2,000–3,000 lines of Rust across three crates. This is the right size for learning — focused enough to be completable, complex enough to exercise real Rust (ownership, lifetimes in the parser, error handling patterns).
- **SQLite FFI is well-supported.** `rusqlite` is mature and battle-tested for the learning store.

## Alternatives Considered

**Go for everything, validate in Go.** Go can validate paths and parse text. But Go's type system can't prevent constructing an unvalidated path — there's no newtype pattern, just `string` everywhere. The validation would be a function call that the developer must remember to make, not a type that enforces it. For a trust boundary, enforcement should be structural.

**Python.** Same string-typing problem as Go, plus Nicole already uses Python for the projects Sprint Runner operates on. Mixing the tool's runtime with the project's runtime creates environment confusion.

**Formal verification (TLA+, Alloy) for the state machine.** Interesting but overkill for a state machine with ~7 states. Rust enums get 90% of the benefit with 1% of the effort.

## Consequences
- **Positive:** The trust boundary is provably correct at the type level. Unvalidated LLM output cannot reach the filesystem.
- **Positive:** The review gate state machine rejects illegal transitions at compile time.
- **Positive:** Rust's learning curve is focused on a small, well-defined surface where the language's strengths are directly exercised.
- **Negative:** Two-language build complexity. Mitigated: Rust crates compile to standalone binaries invoked via subprocess from Go. No CGo, no FFI, no shared memory — just stdin/stdout.
- **Negative:** Rust's learning curve means Sprint 2 (plan parser) will be slower than the equivalent Go implementation. Accepted: the point is to learn Rust, and the plan parser is an excellent vehicle — small scope, clear requirements, real data for testing.
