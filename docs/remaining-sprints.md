# Sprint Runner — Execution Roadmap

This document is the **planning surface** for sprint-by-sprint execution. Each sprint is scoped to fit within a single focused work session and produces a coherent artifact. Read this document, the relevant ADRs, and the current repo state before generating a sprint commit plan.

**Cut-off discipline.** Every sprint ends with the project in a defensible state. If you stop after Sprint N, the artifact is usable on its own terms.

**Sequencing logic.** Sprint 1 builds the Go CLI skeleton because every subsequent sprint needs mode switching and prompt loading to function. Sprint 2 builds the Rust plan parser because the sprint runner mode's output must be validated before it can be acted on. Sprint 3 adds the Claude API integration that connects modes to the model. Sprint 4 adds the review gate — the piece that makes Sprint Runner a learning tool, not just an orchestrator. Sprint 5 completes the full loop with doc review. Sprint 6 adds the async study mode. Each step is a natural prerequisite for the next.

**Language learning note.** This project is intentionally a vehicle for learning Rust and Go. The sprint scoping reflects that — Rust sprints are smaller in scope because the language is new. Go sprints are slightly larger because productivity ramps faster. Both languages are used for architecturally defensible reasons (see ADR-001, ADR-002), but the sprint sizing acknowledges the learning curve.

---

## Sprint 1: Go CLI Skeleton + Mode Switching

**Goal:** The CLI boots, knows about modes, loads prompt templates, and presents a terminal interface. No Claude integration — this sprint is pure Go scaffolding and the UX foundation.

### Concepts Exercised
- Go project layout (`cmd/`, `internal/`)
- Go CLI framework (Cobra or raw `os.Args` — decide in sprint)
- Go terminal interaction (buffered I/O, ANSI escape codes or a TUI library)
- Go file I/O for template loading
- Makefile-driven Go build

### Tasks

**1.1 — Project scaffolding**
- `go.mod` with module path
- `cmd/sprint-runner/main.go` entrypoint
- `Makefile` with targets: `build`, `test`, `lint`, `run`, `help`
- `.gitignore` for Go + Rust artifacts

**1.2 — Mode manager** (`internal/modes/`)
- Mode enum: Discovery, SprintRunner, Review, DocReview, Study
- Mode switching via CLI subcommands or interactive menu
- Mode status display (which mode, which project, which sprint)
- Validation that mode transitions follow the phase graph

**1.3 — Prompt template loader** (`internal/prompt/`)
- Load `.txt` templates from `prompts/` directory
- Placeholder binding: `{{sprint_number}}`, `{{sprint_scope}}`, `{{branch}}`, `{{cleanup_pattern}}`
- Template validation: all placeholders must be bound before use

**1.4 — Initial prompt templates** (`prompts/`)
- `discovery.txt` — project architect prompt
- `sprint-runner.txt` — builder prompt with structured commit plan format
- `review.txt` — commit gate prompt with quiz instructions
- `doc-review.txt` — documentation assessment prompt
- `replan.txt` — sprint plan review prompt
- Port from `prompts.txt` (the existing manual workflow), adapted for template variables

**1.5 — Context packager stub** (`internal/context/`)
- `git archive` wrapper for repo zipping
- Doc extractor: find and read `docs/*.md` from a project directory
- `git grep` wrapper for cleanup markers
- Stub implementations that print what they *would* package — wired up for real in Sprint 3

**1.6 — Terminal UI foundation** (`internal/ui/`)
- Streaming text display (for future SSE output)
- Approval prompt: "Proceed? [y/n]"
- Mode status bar
- Basic color/formatting for readability

### Definition of Done
- `sprint-runner discovery` enters discovery mode and displays the loaded prompt template with placeholders highlighted
- `sprint-runner run --project /path/to/repo --sprint 3` loads the sprint runner template, binds the sprint number, and displays the assembled prompt
- `sprint-runner modes` shows available modes and the current phase graph
- Mode transitions that violate the graph are rejected with a clear message
- `make build` produces a single binary
- `make test` passes

### Scope / Anti-scope
- **In:** CLI framework, mode switching, prompt templates, context packager stubs, terminal UI basics.
- **Out:** Claude API calls, Rust crates, actual repo operations, review gates, learning database.

### Cut-off Value
Stopping here yields a CLI that manages workflow phases and assembles prompts. The human would still paste prompts into claude.ai manually, but the template binding and context assembly are automated.

---

## Sprint 2: Rust Commit Plan Parser

**Goal:** Build the Rust crate that parses Claude's structured commit plan output into validated, typed structs. This is the trust boundary — the piece that stands between "Claude said this" and "the filesystem changes."

### Concepts Exercised
- Rust project setup (Cargo workspace, crate structure)
- Rust enums and pattern matching for parse states
- Rust error handling (`Result`, `thiserror` or `anyhow`)
- Rust string parsing (nom, or hand-rolled recursive descent)
- Rust testing patterns
- Go ↔ Rust interface (subprocess initially, decide FFI in ADR-005)

### Tasks

**2.1 — Cargo workspace setup** (`crates/`)
- `Cargo.toml` workspace root at project root
- `crates/plan-parser/` crate with `lib.rs` and `main.rs` (library + CLI for testing)
- Dependencies: `serde`, `serde_json` (for structured output), `thiserror`

**2.2 — Type definitions** (`crates/plan-parser/src/types.rs`)
- `CommitPlan`, `FileEntry`, `Commit`, `CommitStep`, `TestExpectation`, `SmokeTest`, `Issues`
- `ValidatedPath`: newtype that rejects traversal (`..`), null bytes, and absolute paths outside the project
- `ValidatedCommand`: newtype that parses shell commands against an allowlist
- `FileStatus` enum: `New`, `Modified`

**2.3 — Parser** (`crates/plan-parser/src/parser.rs`)
- Parse the sprint plan text format (as produced by the existing prompt template) into `CommitPlan`
- Handle: file review section, commit plan section (numbered commits with checklist steps), dependency section, test section, smoke test section, issues section
- Handle `RNU` (Read and Understand) as a first-class step type for new files
- Graceful error messages: "Expected a file path at line 42, got: ..." — not panics

**2.4 — Validation layer** (`crates/plan-parser/src/validate.rs`)
- Path validation: no traversal, no null bytes, optionally check disk existence
- Command validation: allowlist of safe prefixes (`git`, `pytest`, `npm`, `uv`, `pip`, `cd`, `make`)
- Cross-reference: files mentioned in commits exist in the file review section
- Commit ordering: dependency commits before dependent commits (Commit 0 before Commit 1)

**2.5 — Test suite**
- Unit tests against real sprint plan files (use OHP and GridStream sprint plans as test fixtures)
- Golden tests: parse → serialize → compare against expected output
- Fuzzing targets for the path and command validators
- Error case tests: malformed plans, hallucinated paths, traversal attempts

**2.6 — Go integration**
- `plan-parser` binary reads a sprint plan from stdin, writes validated JSON to stdout
- Go wrapper in `internal/` that shells out to the binary and deserializes the result
- Error propagation: Rust parse errors surface as structured Go errors

### Definition of Done
- `echo "<sprint plan text>" | plan-parser` outputs validated JSON
- Real sprint plan files from OHP (Sprint 1–15) and GridStream (Sprint 0–1) parse successfully
- A sprint plan with `../../etc/passwd` in a file path is rejected
- A sprint plan with `rm -rf /` in a command is rejected
- `cargo test` passes with >90% coverage on the parser
- Go can invoke the parser and deserialize the result

### Scope / Anti-scope
- **In:** Plan parser, path validation, command validation, Go integration via subprocess.
- **Out:** Review gate engine, learning database, Claude API, CLI UX for plan presentation.

### Cut-off Value
Stopping here yields a validated plan parser that can be used standalone — pipe any sprint plan through it and get structured, validated output. The trust boundary exists even without the rest of the tool.

---

## Sprint 3: Claude API Integration

**Goal:** Connect the Go CLI to the Anthropic Messages API. Modes send assembled prompts and receive streaming responses. Sprint Runner mode produces structured commit plans that flow through the Rust parser.

### Concepts Exercised
- Go HTTP client for SSE (Server-Sent Events) streaming
- Go concurrency (goroutines for streaming + user input)
- Anthropic Messages API (model selection, system prompts, conversation history)
- Go configuration management (API keys, model preferences)

### Tasks

**3.1 — API client** (`internal/api/`)
- Anthropic Messages API client in Go
- SSE streaming: parse `event: message_start`, `content_block_delta`, `message_stop`
- Conversation history management: append user/assistant turns for multi-turn within a mode
- Model verification: confirm the response is from the expected model
- Error handling: rate limits, context window exceeded, network failures

**3.2 — Configuration** (`~/.sprint-runner/config.toml`)
- API key storage
- Default model selection
- Project-specific overrides

**3.3 — Wire modes to API**
- Discovery mode: send assembled prompt, stream response, display in terminal
- Sprint Runner mode: send prompt with repo context, stream response, detect structured plan output, pipe through Rust parser
- Review mode: send per-commit context, stream response (quiz integration comes in Sprint 4)
- Doc Review mode: send fresh-context prompt, stream response

**3.4 — Context packaging (real implementation)**
- Replace Sprint 1 stubs with real implementations
- `git archive` for repo packaging
- Doc extraction reads actual files
- `git grep` runs against the real repo
- Assembled context respects token budget (warn if approaching limit)

**3.5 — Structured output extraction**
- Detect when Claude's streaming response contains a structured commit plan
- Extract the plan text from the response
- Pipe through the Rust plan parser
- Present the validated plan in the terminal with executable commands

### Definition of Done
- `sprint-runner run --project /path/to/repo --sprint 1` sends the assembled prompt to Claude, streams the response, extracts the commit plan, validates it through Rust, and presents it with executable `git` commands
- `sprint-runner discovery --project /path/to/repo` has a working multi-turn conversation with Claude
- API errors (rate limit, auth failure) surface clearly in the terminal
- Model mismatch (requested Opus, got Sonnet) warns the user
- Config file stores API key; `sprint-runner config` sets it up

### Scope / Anti-scope
- **In:** API client, SSE streaming, conversation management, config, real context packaging, structured output extraction.
- **Out:** Review gate quiz interaction, learning database, study mode, automated command execution.

### Cut-off Value
Stopping here yields a working AI-assisted sprint tool — the human can enter modes, have conversations with Claude, and get validated commit plans. The review gate is manual (the human enforces their own review discipline) but the orchestration and output formatting are automated.

---

## Sprint 4: Review Gate Engine

**Goal:** Build the Rust review gate state machine and wire it into the CLI. Per-commit comprehension checks before code lands. Learning synthesis to SQLite before the gate advances.

### Concepts Exercised
- Rust state machines with enums
- Rust SQLite integration (`rusqlite` or `diesel`)
- Go ↔ Rust data flow for interactive state (gate state lives in Rust, UI lives in Go)
- Interactive CLI patterns: quiz display → user input → evaluation → feedback loop

### Tasks

**4.1 — Review gate state machine** (`crates/review-gate/`)
- State enum: `Presented`, `QuizPending`, `Evaluating`, `Passed`, `NeedsRevision`, `ManualApprove`, `PlanRevised`
- Transition functions that enforce the state graph (can't go from `Presented` to `Passed` without passing through quiz)
- Serializable state so Go can track it across interactions

**4.2 — Learning store** (`crates/learn-store/`)
- SQLite database creation and schema migration
- `LearningEntry` struct and write operations
- Must complete before gate advances past a commit — hard dependency

**4.3 — Review mode CLI integration**
- Per-commit loop: present diff → quiz → evaluate → synthesize learning → advance
- Handle multi-turn review discussion within a commit
- Handle commit plan growth (new commits added during review)
- Handle context split: if review gets long, human can start a new chat while preserving commit plan state

**4.4 — Quiz interaction**
- Claude generates a comprehension question about the commit
- Human types their analysis in the terminal
- Claude evaluates the answer
- Gate advances on pass; provides feedback and loops on revision
- Difficulty mode flag (off/easy/medium/hard) — MVP implements one mode, plumbs the flag for later

### Definition of Done
- Reviewing a commit presents the diff and poses a comprehension question
- Typing a wrong answer loops back with feedback
- Typing a correct answer synthesizes learning to SQLite and advances the gate
- `sqlite3 ~/.sprint-runner/learning.db "SELECT * FROM learning_entries"` shows captured concepts
- The commit plan can grow during review (human adds a commit) and the gate adapts
- `--review-difficulty off` skips the quiz and just requires manual approval

### Scope / Anti-scope
- **In:** Review gate state machine, learning store, quiz interaction, commit plan growth during review.
- **Out:** Study mode, doc review mode completion, spaced repetition, difficulty tuning.

### Cut-off Value
Stopping here yields the core value proposition: AI-assisted building with enforced comprehension gates and automatic learning capture. The review loop is where the human actually learns, and this sprint makes that loop structural rather than aspirational.

---

## Sprint 5: Doc Review + Replan Mode

**Goal:** Complete the full sprint loop. After sprint code lands and tests pass, a fresh-context doc assessment and sprint replanning phase closes the iteration.

### Tasks

**5.1 — Fresh context enforcement**
- Doc review mode always starts a new conversation (no history from sprint runner or review)
- CLI packages a fresh repo zip (equivalent of the manual clean-clone-and-zip step)

**5.2 — Two-prompt flow**
- First prompt: doc assessment — compare docs to actual code, surface staleness
- Wait for human approval of doc changes
- Second prompt (same context): sprint plan review — remaining sprints still make sense?
- Wait for human approval of plan changes

**5.3 — Git tag automation**
- After doc review and replan commits land, CLI offers to create the `sprint-N` tag
- Tag push is a separate explicit action

**5.4 — Sprint completion tracking**
- Move the completed sprint from `remaining-sprints.md` to `completed-sprints.md`
- Or: detect that the human has done this manually and don't duplicate

### Definition of Done
- After a sprint's code and tests land, `sprint-runner doc-review --project /path/to/repo --sprint 3` starts a fresh conversation, runs the two-prompt flow, and presents doc/plan changes
- Git tag `sprint-3` is offered after both commits land
- The full loop works: sprint runner → review → doc review → replan → next sprint runner

### Scope / Anti-scope
- **In:** Doc review mode, replan mode, fresh context enforcement, git tagging, completion tracking.
- **Out:** Study mode, spaced repetition, difficulty modes, automated command execution.

### Cut-off Value
Stopping here yields the complete sprint loop. Every phase of the manual workflow is automated except study mode. The tool is daily-drivable.

---

## Sprint 6: Study Mode + Polish

**Goal:** Build the async study mode that pulls from the learning database. Polish the CLI UX based on daily driving experience from Sprints 1–5.

### Tasks

**6.1 — Study mode** (`internal/modes/study.go`, `crates/learn-store/` read path)
- Query learning entries by project, sprint, topic, or recency
- Claude generates quizzes from stored concepts
- Spaced repetition basics: track review count and last-reviewed date, surface least-recently-reviewed topics first
- No repo access — pure learning

**6.2 — CLI UX polish**
- Based on actual daily-use friction from earlier sprints
- Likely candidates: better streaming display, command copy-to-clipboard, history navigation, progress indicators

**6.3 — Documentation pass**
- README reflects the as-built tool
- Architecture doc updated with any decisions that changed during implementation
- ADR sweep for any unrecorded decisions

### Definition of Done
- `sprint-runner study --project findmyhygienist` quizzes on concepts learned during FMH sprints
- Spaced repetition surfaces old topics before recent ones
- The tool has been used to run at least one real sprint on another project
- Docs are accurate to the as-built system

---

## Housekeeping (can be absorbed into any sprint)

- [ ] CI setup: GitHub Actions for Go tests + Rust tests + cross-compilation
- [ ] Release automation: `goreleaser` for cross-platform binaries
- [ ] Shell completions: bash/zsh/fish completions for subcommands
- [ ] Error diagnostics: `sprint-runner doctor` checks prerequisites (go, cargo, sqlite3, API key)
- [ ] Config migration: handle config format changes across versions
- [ ] Prompt template versioning: templates should declare which sprint-runner version they target

## Tech Debt (harder changes, schedule separately)

- [ ] FFI evaluation: if subprocess overhead becomes noticeable (unlikely), evaluate CGo/FFI for Rust integration (ADR-005 revision)
- [ ] Context window management: intelligent truncation and summarization when repo context exceeds the model's window
- [ ] Multi-project support: learning database partitioned by project, cross-project concept linking
- [ ] Plugin architecture: custom modes beyond the core five, user-defined gates and validators
