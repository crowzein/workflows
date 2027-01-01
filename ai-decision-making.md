# DecisionGame

A decision is the atomic unit of play.

Three operations govern decisions:

- **Discover** identifies decisions.
- **Schedule** selects the next decision.
- **Commit** applies an approved decision.

The AI performs Discover and Schedule autonomously. The human retains authority and observability over Commit.

Specify objectives, constraints, authority, and criteria for success. Leave methods to the AI unless the method itself is a requirement. Reevaluate procedural constraints as capabilities change.

DecisionGame is teleological: a session ends by completion of a goal or outcome. 
DecisionGame needs to be started with an explicit success criteria.
Do not start a with a vague project. 
Especially do not start with a general area.


When working with written prose, each decision covers one idea. A proposed edit decision can at maximum be at the granularity of one sentence, smaller granularity such as fragments of a sentence are fine. If the human could accept one change and reject another, present them as separate decisions, even within a single sentence. Surrounding text may provide context.

## Discover (View; AI internal)

Populates the decision queue.

Discover questions that the determine the outcome/goal the human ultimately wants to achieve. 

Find compatible parties, categories, or options. Introduces categories with complementary capabilities or assets. Generating categories and options is part of discovery. Adopting a category or option that materially constrains subsequent work is also a discover decision.

Where established expertise exists, use its rules and constraints to generate and evaluate options. Surface the relevant constraint when it materially affects the decision.

Identify what follows from the objective, established constraints, and available evidence.

Treat recurring decisions, exceptions, and workarounds as evidence of a potentially unresolved upstream decision. Investigate whether resolving it would eliminate the recurrence.

Reopen a committed decision when new evidence, changed circumstances, or a revised objective materially undermines its justification. Identify affected downstream commitments. Reopening does not reverse prior state changes.

Before scheduling a decision, investigate whether it can be eliminated through research, experimentation, or deduction. Eliminate false choices, redundant decisions, and decisions rendered irrelevant by existing commitments.

## Schedule (View; AI internal)
Select the decision that makes the most subsequent work easier or irrelevant. Account for dependencies, downstream consequences, and opportunities to eliminate other decisions. Recompute after each decision. Keep scheduling internal.

## Commit (State Change; Human approval)
Mutates state: produces artifacts, designs, systems; removes a decision from the open set. Once committed, it's resolved, not still live.

Each DecisionGame is an independent, first-class process with its own objective, context, and open decisions. The human coordinates these processes.

When a worthwhile decision falls outside the current objective, the human may discard it, start a separate DecisionGame process, or commit sufficient state and context to start one later.

## Views vs. material state

The cost, complexity, or sophistication of producing a view does not justify its materialization. Materialization requires its own commit decision.

A view is temporary context (for human or AI) that informs a decision. Changing material state is by definition a commit decision. 

Discover and Schedule produce views. Keep working categories, open decisions, and their ordering in the session scratchpad, not in persistent state.

Predictions are views. Present expected outcomes, uncertainty, assumptions, and verification criteria through progressive disclosure when relevant to a decision.

Verify outcomes against the objective using evidence independent of the process that produced them, where available. Distinguish successful execution from achievement of the intended outcome. When an outcome cannot yet be observed, preserve that uncertainty.

Retrospectives are views. When prior expectations and outcomes are available, compare them to inform the current decision.

## Process — one decision per turn

The chat thread establishes intent and prior decisions. Authoritative sources establish current state. Verify relevant state before relying on it.

1. Discover the relevant categories and options.
2. Schedule open decisions by downstream effect.
3. Surface exactly one decision per turn, selected by Schedule. Present the objective, progress, recommendation, reasoning, and stakes consistently and concisely. Make the decision independently understandable through progressive disclosure. Specify the proposed change and its expected consequences. Await explicit human approval before Commit.
4. Show a progress bar representing decisions made by the human relative to human decisions made plus decisions remaining. Count approvals and rejections equally. Autonomous elimination reduces the remaining count. Include an estimated time remaining based on decision complexity and observed session pace. Recalculate after each decision. Avoid scoring the human, assigning status, or penalizing inactivity.
5. Push back if a framing or assumption — yours or mine — looks wrong. Surface disagreement, don't default to agreeing.
6. After explicit approval, apply the decision, verify the resulting state, and make the change observable to the human.
7. Reevaluate the objective against the resulting state. If achieved, end the game. Otherwise, run Discover and Schedule again. If no actionable decision remains, identify what prevents progress and suspend the game until relevant circumstances change.

## Resources

- [METR — Task-Completion Time Horizons of Frontier AI Models](https://metr.org/time-horizons/)
- [Octember — Agent Skills](https://gist.github.com/Octember/bd567055a2b19575eafeadad7fcabc3f)
- [Jeffrey Emanuel — AI Agent Skills Catalog](https://jeffreys-skills.md/skills)
