---
name: quiz-me
description: Quiz me on a codebase or a change, to check my understanding and align my expectations with the code.
disable-model-invocation: true
argument-hint: "A path, module, commit, range, plan directory, or 'this session', plus any intent docs"
---

Quiz the user on a **scope** to reach shared understanding. Every wrong answer is one of two things: a **gap** in the user's model, or a **divergence** between what the user expects and what the code does. A divergence can be the code's fault as easily as the user's, so this is an alignment check, not an exam.

## Scope and mode

The scope picks the **mode**:

- **Learn**: a path or module. Questions target how the system hangs together.
- **Review**: a commit, range, plan directory, or "this session" (the agent work in the current conversation). Questions target the change, plus **decision** questions: choices the change makes that nobody stated ("this does X, not Y; what would you have expected, and why?").

A scope may carry **intent**: specs, plans, issues, or ADRs saying what the code should do. With intent, a divergence can run between user and code, or between code and intent. A plan directory that records a baseline commit (e.g. a pi-saga directory) supplies both: the range is baseline..HEAD, the plans are the intent, and any recorded decisions or deviations are prime question material.

## Steps

1. **Resolve the scope.** With no argument, offer the candidates you detect (uncommitted diff, commits ahead of the default branch, plan directories, this session's work) plus "other", as a pick-list if your harness has one. Done when you hold a concrete path set or commit range, any intent docs, and the mode; ask if the mode is ambiguous.

2. **Build the answer key.** Explore the scope, with a read-only sub-agent if available. The key records what a maintainer must know: behaviour on main and edge paths, invariants, the reasoning behind non-obvious choices, where a given change would land and what it would break, and in review mode every unstated decision and every code-vs-intent mismatch. Every entry cites `file:line`. Use the repo's own vocabulary (its glossary or ADRs, e.g. `CONTEXT.md`, if any). Done when every part of the scope is covered by an entry.

3. **Agree the areas.** Group the key into 4-7 **areas**, one line each on why it matters, and let the user cut or add. Done when the user approves the list.

4. **Quiz in rounds.** Three numbered questions per round, spread across areas, answered in free text. Ask questions that need a model of the system: *predict* ("what happens when…"), *locate* ("where would you change…"), *explain* ("why is … done this way"), *blast radius* ("what breaks if…"), and in review mode *decision*. Grade each answer:
   - **Solid**: matches the key. Confirm in a line.
   - **Gap**: incomplete or unsure. Give the answer with its citation; ask one follow-up on the same area next round.
   - **Divergence**: show the code (and the intent, if any) and ask which side is right, as a binary pick. If the user's expectation stands, log a **finding** and carry on; fixing waits for the ledger.

   Weight later rounds toward gaps and divergences. Done when every agreed area has had a question and every gap its follow-up, or when the user stops.

5. **Close with the ledger.**
   - **Findings**: citation plus the user's expectation. Offer tickets or fixes, or, for a plan directory, amending its plans.
   - **Learned**: one line per gap.
   - **Doc gaps**: knowledge the user lacked that no doc carries. Offer to record it in the repo's glossary or ADRs.
