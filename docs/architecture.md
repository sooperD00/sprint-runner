# Architecture: Sprint Runner

## 1. System Philosophy

Sprint Runner exists because good methodology shouldn't require manual paperwork. The tool automates the orchestration layer of a proven AI-assisted sprint workflow while keeping the human as the decision-maker at every meaningful boundary.

The core insight: **separate chat contexts produce better results than long-running conversations.** Each phase of development — discovery, building, reviewing, replanning — requires different cognitive posture from both the human and the AI. A builder context accumulates assumptions. A reviewer context with fresh eyes catches drift. A planner context with a full repo view sees sequencing problems. Sprint Runner enforces these boundaries structurally rather than relying on discipline.

The second insight: **Claude's output is untrusted input.** The sprint runner mode produces file paths, shell commands, `git add` lists, and install instructions. These will be executed against a real repository. The trust boundary between "Claude suggested this" and "the filesystem changed" must be explicit, validated, and typed.

---

## 2. Component Diagram

```
┌──────────────────────────────────────────────────────────────┐
│                        Go CLI Shell                          │
│                                                              │
│  ┌────────────┐  ┌────────────┐  ┌──────────┐  ┌─────────┐ │
│  │   Mode      │  │  Prompt    │  │  Context  │  │  Claude │ │
│  │  Manager    │  │  Templates │  │  Packager │  │   API   │ │
│  └─────┬──────┘  └─────┬──────┘  └─────┬─────┘  └────┬────┘ │
│        │               │               │              │      │
│        └───────────────┴───────────────┴──────────────┘      │
│                              │                               │
│                    ┌─────────▼──────────┐                    │
│                    │    UI / Terminal    │                    │
│                    │  (approval gates,  │                    │
│                    │   streaming, I/O)  │                    │
│                    └─────────┬──────────┘                    │
└──────────────────────────────┼───────────────────────────────┘
                               │
                    ┌──────────▼──────────┐
                    │   Rust Trust Layer   │
                    │                     │
                    │  ┌───────────────┐  │
                    │  │  Plan Parser  │  │  Structured commit plan →
                    │  │  & Validator  │  │  typed structs with validated
                    │  └───────────────┘  │  paths, commands, files
                    │                     │
                    │  ┌───────────────┐  │
                    │  │ Review Gate   │  │  State machine: Quiz →
                    │  │   Engine      │  │  Analysis → Approve/Revise
                    │  └───────────────┘  │
                    │                     │
                    │  ┌───────────────┐  │
                    │  │ Learn Store   │  │  Concepts → SQLite
                    │  │   Writer      │  │  (before gate advances)
                    │  └───────────────┘  │
                    └─────────────────────┘
                               │
                    ┌──────────▼──────────┐
                    │   Project Repo      │
                    │   (the state)       │
                    │                     │
                    │  docs/              │
                    │  remaining-sprints  │
                    │  completed-sprints  │
                    │  architecture.md    │
                    │  adr/              │
                    │  README.md          │
                    │  git tags           │
                    └─────────────────────┘
```

---

## 3. The Go Layer: Orchestration

### 3.1 Mode Manager

The mode manager tracks which phase the user is in and enforces the phase graph:

```
Discovery ──→ Sprint Runner ──→ Review ──→ Doc Review + Replan ──→ Sprint Runner
                                  │
                                  ├── (may split into multiple contexts per sprint)
                                  │
                                  ╰── learning synthesis (must complete before advancing)
```

Mode transitions are explicit user actions, not automatic. The mode manager's job is to know what context to assemble for each mode and to surface the right prompt template — not to decide when to switch. The human is the manager.

<!-- Later, a "manager mode" could orchestrate transitions automatically,
     but two Claude instances talking to each other has produced poor results
     in practice. The centaur model — human strategist, AI engine — is the
     right architecture for now. -->

### 3.2 Context Packager

Each mode needs different context from the project repository:

| Mode | Context Fed |
|---|---|
| Discovery | Reference materials, existing docs (if any), conversation history |
| Sprint Runner | Full repo zip (or relevant subset), `remaining-sprints.md`, completed sprint docs, relevant ADRs, `git grep` for cleanup markers |
| Review | Per-commit diffs, the commit plan, the specific files under review |
| Doc Review + Replan | Full repo zip (fresh clone), all docs, test results |
| Study | Learning database contents (no repo access) |

The packager handles: `git archive` for clean zips, doc extraction from the repo's `docs/` directory, `git grep` for sprint cleanup markers, and assembly of the context payload that accompanies each prompt.

### 3.3 Prompt Templates

Prompt templates live in a `prompts/` directory as text files with placeholder slots. Each mode has one or more templates. The CLI binds context variables (sprint number, sprint scope text, branch name, cleanup marker pattern) into the template before sending.

The templates encode the methodology's rules — things like "Claude never generates lockfiles," "Nicole runs the package manager herself," "use `RNU` for new files not `git diff`," and the structured format for commit plans. These rules were developed through 30+ sprints and are non-negotiable; the prompt template is where they live.

### 3.4 Claude API Client

Go handles the Anthropic Messages API:

- Streaming SSE responses so the human sees output as it generates
- Conversation history management within a mode's session (multi-turn within a phase)
- Model verification (the prompts currently assert Opus 4.7 — the CLI can enforce this)
- Context window awareness (warn if assembled context approaches the limit)

### 3.5 Terminal UI

The CLI's primary interaction surface. Responsibilities:

- Streaming Claude's response to the terminal in real time
- Presenting structured commit plans in a format ready for copy-paste or execution
- Approval prompts before any commit, install, or migration step
- Quiz presentation during review mode (question display, answer capture, pass/fail)
- Mode status display (which phase, which sprint, which commit)

---

## 4. The Rust Layer: Trust Boundary

### 4.1 Plan Parser

Claude's sprint runner mode outputs a structured commit plan — a text format that encodes dependencies, file lists, `git add` paths, `git diff` commands, commit messages, test expectations, and install instructions. This format was developed iteratively across 30+ sprints and is documented in the prompt templates.

The plan parser converts this text into a typed Rust structure:

```rust
// Illustrative — actual types will be refined during Sprint 2
pub struct CommitPlan {
    pub sprint_name: String,
    pub timestamp: String,
    pub files: Vec<FileEntry>,
    pub commits: Vec<Commit>,
    pub test_expectations: Vec<TestExpectation>,
    pub smoke_tests: Vec<SmokeTest>,
    pub issues: Issues,
}

pub struct FileEntry {
    pub path: ValidatedPath,      // validated: no traversal, exists or marked new
    pub status: FileStatus,       // New | Modified
    pub description: String,
}

pub enum CommitStep {
    Diff { path: ValidatedPath },
    ReadAndUnderstand { path: ValidatedPath },  // RNU — new files
    GitAdd { paths: Vec<ValidatedPath> },
    GitCommit { message: String },
    ShellCommand { command: ValidatedCommand }, // allowlisted
}
```

The key types:

- **`ValidatedPath`**: A file path that has been checked for directory traversal, null bytes, and (optionally) existence on disk. A hallucinated path is caught here, not when `git add` fails.
- **`ValidatedCommand`**: A shell command parsed and checked against an allowlist of safe operations (git commands, test runners, package manager invocations). Pipes, redirects, and command substitution are rejected unless explicitly allowlisted.

### 4.2 Review Gate Engine

The review gate is a state machine that enforces comprehension before commits land:

```rust
pub enum ReviewState {
    /// Commit diff is displayed; human hasn't responded yet
    Presented,
    /// Quiz question posed; awaiting human's typed analysis
    QuizPending { question: String },
    /// Human's answer submitted; Claude is evaluating
    Evaluating { human_answer: String },
    /// Human passed the comprehension check
    Passed,
    /// Human's analysis was insufficient; loop back with guidance
    NeedsRevision { feedback: String },
    /// Human explicitly approved (off/easy mode may skip quiz)
    ManualApprove,
    /// Commit plan was revised based on review discussion
    PlanRevised { original: Commit, revised: Commit },
}
```

Difficulty modes (future — MVP uses a single mode):

| Mode | Gate Behavior |
|---|---|
| Off | Human types approval, no quiz |
| Easy | Claude asks one concept question, accepts reasonable answers |
| Medium | Claude asks targeted questions about the specific code changes, evaluates understanding |
| Hard | Claude probes edge cases, asks "what would break if..." questions, requires specific technical depth |

Before the review gate advances past any commit, the learning synthesizer must run — extracting concepts and patterns from the review discussion into the learning database.

### 4.3 Learning Store Writer

A thin Rust layer over SQLite that writes structured learning entries:

```rust
pub struct LearningEntry {
    pub id: Uuid,
    pub project: String,
    pub sprint: u32,
    pub commit: String,
    pub topic: String,          // e.g. "Rust lifetime elision rules"
    pub concepts: Vec<String>,  // key points
    pub context: String,        // what code triggered this learning
    pub created_at: DateTime,
    pub review_count: u32,      // for spaced repetition (future)
    pub last_reviewed: Option<DateTime>,
}
```

The writer is invoked by the review gate engine before a commit can advance. This is a hard gate: learning synthesis happens, or the commit doesn't land. The study mode (implemented later) reads from this database.

---

## 5. Data Flow: A Complete Sprint

### Phase 1: Sprint Runner (builder context)

1. Human enters sprint runner mode
2. CLI reads `docs/remaining-sprints.md`, identifies the current sprint
3. CLI packages repo context: `git archive`, relevant docs, `git grep "SPRINT-N-CLEANUP"`
4. CLI loads sprint runner prompt template, binds sprint-specific variables
5. Human and Claude iterate on the sprint plan through conversation
6. Claude produces a structured commit plan
7. **Rust plan parser** validates the plan → typed `CommitPlan` struct
8. CLI presents the validated plan with executable commands

### Phase 2: Review (commit gate context)

For each commit in the plan:

1. CLI presents the commit's files (diffs for modified, full content for new)
2. **Rust review gate** enters `Presented` state
3. Claude poses a comprehension question → gate enters `QuizPending`
4. Human types their analysis → gate enters `Evaluating`
5. Claude evaluates → `Passed` or `NeedsRevision`
6. If passed: **Rust learn store** synthesizes concepts → SQLite
7. Gate advances; human executes the commit (or CLI does, with approval)
8. Commit plan may grow — human or Claude adds commits based on review discussion

If context gets long, human can split into a new review chat. The commit plan state persists locally.

### Phase 3: Doc Review + Replan (fresh context)

1. Tests pass. Human enters doc review mode.
2. CLI packages a fresh repo zip (clean clone or `git archive`)
3. **First prompt**: documentation assessment — do docs match what was just built?
4. Human and Claude agree on doc changes. Human commits.
5. **Second prompt** (same context): sprint plan review — are remaining sprints still correctly scoped and ordered?
6. Human and Claude agree on plan changes. Human commits.
7. Git tag: `sprint-N`

### Phase 4: Study (async, decoupled)

1. Human enters study mode at any time
2. CLI queries the learning database for topics
3. Claude quizzes, elaborates, reinforces
4. No repo changes. Pure learning.

---

## 6. Go ↔ Rust Interface

The Rust crates are invoked from Go. Two viable integration patterns:

**Option A: CLI subprocess.** Each Rust crate compiles to a small binary. Go shells out, passes input via stdin/file, reads structured output from stdout. Simple, debuggable, no FFI complexity. Adds ~10ms per invocation (process startup), which is negligible relative to API call latency.

**Option B: Shared library via CGo/FFI.** Rust crates compile to a C-compatible shared library. Go calls functions directly. Zero overhead, but adds build complexity (CGo, linking) and makes debugging harder.

<!-- ADR-005 will record this decision during Sprint 2 when the interface
     is actually built. Subprocess is the likely winner for MVP — simpler
     build, simpler debug, and the performance difference is irrelevant
     when the bottleneck is a human reading diffs. -->

---

## 7. Security & Trust Model

Sprint Runner operates on the user's local machine against their own repositories. The trust model is:

- **Claude's output is untrusted.** Every path, command, and file reference is validated before touching the filesystem.
- **The human approves every action.** No commits, installs, or migrations happen without explicit approval.
- **API keys are local.** Stored in `~/.sprint-runner/config.toml` with file permissions restricted to the user.
- **The learning database is local.** Personal learning state stays on the user's machine. It is never sent to the API unless the user explicitly enters study mode.
- **No telemetry.** Sprint Runner does not phone home.

---

## 8. What Sprint Runner Is Not

- **Not an autonomous agent.** Two Claude instances talking to each other produces confident garbage at scale. Sprint Runner is a centaur tool — human strategist, AI engine, CLI chessboard.
- **Not a replacement for git.** Sprint Runner wraps git workflows with structured output and approval gates. It does not replace git, invent a new VCS, or abstract away commit semantics.
- **Not an IDE plugin.** It's a CLI tool. It works alongside any editor. The terminal is the interaction surface.
- **Not project-specific.** Any project that follows the `docs/remaining-sprints.md` convention can use Sprint Runner. The prompt templates encode methodology, not domain knowledge.
