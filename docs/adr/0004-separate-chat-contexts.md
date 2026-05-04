# ADR 004: Separate Chat Contexts Per Phase

## Status
Accepted

## Context
Sprint Runner orchestrates conversations with Claude across multiple development phases. The phases could share a single long-running conversation, use separate conversations with shared history, or use completely separate contexts.

## Decision
Each phase gets a separate Claude conversation with no shared history. Context is provided explicitly through the assembled prompt (repo state, docs, sprint scope), not through conversation carry-over.

Specifically:
- Discovery: own context
- Sprint Runner: own context
- Review: own context (may split into multiple contexts within a sprint if conversation gets long)
- Doc Review + Replan: own context (deliberately fresh — this is the "fresh eyes" phase)
- Study: own context (completely decoupled from sprint cycle)

## Rationale

- **Attention degrades with context length.** Long conversations accumulate assumptions. A sprint runner context that has been building for 90 minutes will normalize architectural drift that a fresh context would catch. This is not theoretical — it's observed across 30+ sprints. The doc review phase exists *specifically* because fresh eyes catch what tired eyes miss.
- **Each phase needs different cognitive posture.** The builder is optimistic and forward-moving. The reviewer is skeptical and detail-oriented. The planner is strategic and big-picture. Carrying builder context into review contaminates the reviewer's skepticism.
- **Context window is finite.** A full sprint of building, reviewing, and learning can exceed the model's context window. Separate conversations avoid the problem entirely.
- **Debugging is easier.** When something goes wrong in review, you look at the review conversation. When the sprint plan had a problem, you look at the sprint runner conversation. Interleaved phases in one conversation make it hard to find what happened.

## Alternatives Considered

**Single long-running conversation per sprint.** Simplest to implement but worst for quality. The builder context's accumulated assumptions directly impair the reviewer and planner. Observed in practice: when review happens in the same context as building, the "review" is a rubber stamp.

**Shared summary carried between phases.** Each phase starts fresh but receives a summary of what happened in the previous phase. This could work but adds complexity (who writes the summary? how much detail?) and risks the summary itself carrying biased framing from the previous phase. The repo docs *are* the summary — they're just the actual docs, not a generated intermediary.

**Two Claude instances in conversation.** The "autonomous agent" pattern where one Claude instance manages and another executes. Produces confident garbage at scale. The human is the manager; Claude is the engine. This is the centaur model, not the autonomous model.

## Consequences
- **Positive:** Each phase gets Claude's full, unbiased attention. No accumulated assumptions.
- **Positive:** The doc review phase reliably catches drift that built up during the sprint.
- **Positive:** Context window pressure is eliminated. Each conversation starts clean.
- **Positive:** The human remains the connective tissue between phases, which forces understanding. You can't hand off to the next phase what you don't understand yourself.
- **Negative:** Context assembly cost. Each phase must be given all the context it needs explicitly. Sprint Runner automates this (that's the point), but the assembled context must be comprehensive.
- **Negative:** Cross-phase continuity depends on the docs and the human, not on Claude's memory. If the human forgets to mention a decision from the review phase, the replanner doesn't know about it. Mitigated: the review phase updates docs before the replan phase reads them.
