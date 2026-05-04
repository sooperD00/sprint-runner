# ADR 005: Review Gate Requires Comprehension, Not Just Approval

## Status
Accepted

## Context
The review phase gates each commit before it lands. The simplest gate is a "y/n" approval prompt. But the purpose of review in this workflow is not just quality control — it's learning. The human is building new skills (Rust, Go, whatever the project teaches), and rubber-stamping Claude's output defeats the purpose.

## Decision
The review gate requires the human to demonstrate comprehension before a commit advances. Claude poses questions about the code. The human types their analysis. Claude evaluates whether the understanding is sufficient. Only after passing does the gate advance.

Learning synthesis to the SQLite database is a hard prerequisite for gate advancement — the review gate will not advance past a commit until concepts are captured.

Difficulty modes (off, easy, medium, hard) control how rigorous the comprehension check is. MVP implements a single mode and plumbs the flag for future tuning.

## Rationale

- **"Just typing" isn't enough.** The original workflow asked the human to type their analysis before Claude responded, which was better than nothing but easy to game (type a surface-level observation, move on). Active quizzing forces engagement with the material.
- **Claude is capable of evaluating understanding.** It can assess whether a human's explanation of "why this function takes ownership instead of borrowing" reflects genuine understanding or is parroting the code comments. This is a real capability, not a gimmick.
- **Learning must be captured before it evaporates.** The review discussion surfaces concepts and patterns that are valuable beyond this commit. If they're not written down before the gate advances, they're lost. Making synthesis a hard gate ensures it happens.
- **Difficulty modes respect the human's state.** Sometimes you're deep in learning mode and want hard questions. Sometimes it's midnight and you just need to land the commit. `--review-difficulty off` is a valve, not an escape hatch.

## Alternatives Considered

**Approval-only gate (y/n).** Fast but doesn't produce learning. The human can approve code they don't understand, which means they can't maintain it.

**Mandatory written analysis without evaluation.** The original workflow's approach. Better than nothing, but the human can write shallow analysis and move on. No feedback loop.

**Time-gated review (must spend N minutes per commit).** Gameable (open the diff, go make coffee) and doesn't measure understanding.

## Consequences
- **Positive:** The human actually learns from every commit they approve. The learning database accumulates real understanding, not checkmarks.
- **Positive:** Code quality improves because the human is forced to understand what they're committing. Bugs caught in review that would have slipped through a rubber stamp.
- **Negative:** Slower. Each commit takes longer to land because the human must engage with the material. Accepted: that's the point. Sprint Runner is a learning tool first and a productivity tool second.
- **Negative:** Quiz quality depends on Claude's ability to generate good questions and evaluate answers fairly. Mitigated: the human can override (`--review-difficulty off`) when the quizzing is unhelpful, and the difficulty modes will be tuned based on experience.
