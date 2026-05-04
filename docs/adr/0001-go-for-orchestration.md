# ADR 001: Go for the Orchestration Layer

## Status
Accepted

## Context
Sprint Runner needs a language for the CLI shell, mode management, Claude API integration (HTTP + SSE streaming), subprocess management, terminal UI, and file I/O. This is the largest surface area of the project — the orchestration that ties everything together.

## Decision
Go for all orchestration code: CLI framework, mode manager, API client, context packager, prompt template engine, terminal UI.

## Rationale

- **Single binary distribution.** `go build` produces one statically linked binary. No runtime, no interpreter, no dependency installation for the end user. This matters because Sprint Runner is a developer tool that needs to Just Work on any machine with a terminal.
- **Concurrency model fits the workload.** The CLI needs to stream SSE responses from the API while accepting user input (approval prompts, quiz answers). Go's goroutines and channels handle this naturally without callback spaghetti or explicit thread management.
- **Standard library covers the requirements.** HTTP client, JSON handling, file I/O, process spawning, and basic terminal I/O are all in Go's standard library. The orchestration layer has few or no external dependencies.
- **Fast development velocity.** The orchestration layer is the largest surface area and the least novel — mode switching, prompt assembly, and API plumbing are not where the interesting engineering problems live. Go's fast compilation and straightforward idioms mean this layer ships quickly, leaving more learning time for the Rust trust boundary.
- **Fast compilation.** Sub-second rebuilds during development. This matters for a tool you're iterating on daily.

## Alternatives Considered

**Rust for everything.** Would unify the language stack but slow development velocity significantly on the orchestration layer, which doesn't benefit from Rust's ownership model. CLI plumbing in Rust is more ceremony for the same result. The learning curve is better spent on the pieces where Rust's guarantees matter (ADR-002).

**Python.** Nicole's strongest language, but distribution is painful (venv, pip, version management) and the type system doesn't help catch integration bugs between components. Also, using Python for a tool that orchestrates Python projects creates confusing environment interactions.

**TypeScript/Node.** Good SSE handling, but adds a Node runtime dependency. Single-binary distribution requires bundling (pkg, bun compile) which adds fragility.

## Consequences
- **Positive:** Fast development of the largest project surface. Single binary ships to any platform.
- **Positive:** Go's learning curve is gentle enough that the orchestration layer doesn't bottleneck the project.
- **Negative:** Two-language build (Go + Rust) is more complex than one. Mitigated by subprocess interface (see architecture.md §6) — no CGo/FFI complexity unless performance demands it.
- **Negative:** Go's error handling verbosity. Accepted as the cost of explicit control flow.
