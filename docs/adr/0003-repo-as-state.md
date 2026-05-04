# ADR 003: The Project Repository Is the Sprint State

## Status
Accepted

## Context
Sprint Runner needs to track where you are in a project's development — which sprint is current, what's been completed, what decisions have been made, what's planned next. This state could live in a Sprint Runner database, a dotfile directory, or the project's own documentation.

## Decision
The project repository's own docs are the sprint state. Sprint Runner reads and writes the same markdown files that a human would maintain manually:

- `docs/remaining-sprints.md` — what's next
- `docs/completed-sprints.md` — what's done
- `docs/adr/` — decisions
- `docs/architecture.md` — system design
- `README.md` — project overview
- Git tags (`sprint-N`) — phase boundaries

Sprint Runner maintains no shadow state. The one exception is the learning database (`~/.sprint-runner/learning.db`), which is personal learning state, not project state.

## Rationale

- **Human-readable.** A developer can open any doc and understand the project's state without running Sprint Runner. The state is prose, not a binary database.
- **Git-tracked.** Every state change is a commit. The audit trail is free. Branching and merging work as expected.
- **GitHub-renderable.** The docs render beautifully on GitHub. A recruiter or collaborator sees formatted markdown, not raw data.
- **Tool-independent.** If Sprint Runner is abandoned, the docs remain useful. There's no migration path, no export step, no lock-in.
- **Proven.** This is exactly how 30+ sprints were run manually across FindMyHygienist and GridStream. The doc structure works.

## Alternatives Considered

**SQLite database in `.sprint-runner/`.** Queryable, structured, fast. But it creates a shadow state that diverges from the docs, requires a viewer to inspect, doesn't render on GitHub, and means the project's documentation is always stale relative to the "real" state in the database. The docs would become second-class artifacts.

**JSON/TOML state files.** Machine-readable but not human-readable at the level these docs need to be. A sprint plan in TOML is painful to write, painful to review, and doesn't render in a GitHub browser tab.

**Hybrid (docs + database).** Risks the two getting out of sync. Sprint Runner's simplicity is partly that there's one source of truth: the files in the repo.

## Consequences
- **Positive:** Zero lock-in. No migration. The repo works with or without Sprint Runner.
- **Positive:** Free backup via git push. Free collaboration via git branch.
- **Positive:** Any project that follows the doc convention can use Sprint Runner — no project-specific database schema or initialization.
- **Negative:** Sprint Runner must parse markdown to determine state (e.g., which sprint is current). This is fragile if the markdown format varies significantly between projects. Mitigated: the doc format is standardized and the parser is forgiving.
- **Negative:** No structured queries. You can't `SELECT * FROM sprints WHERE status = 'completed'`. Accepted: the use case doesn't require queries — it requires reading the next sprint from a document.
