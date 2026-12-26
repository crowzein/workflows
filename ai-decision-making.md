# AI Decision-Making

A decision is the atomic unit. Every decision is one of three kinds.

A decision is the atomic unit of play. The human is the verifier, the decider, and the reward signal. Isolate each decision so the human can exercise judgment and move quickly.

## Discover
The game is teleological. Its purpose determines how long the session should continue. Identify the outcome the human ultimately wants. Distinguish it from intermediate objectives that have become ends in themselves. For worthwhile decisions outside that outcome, follow the [DecisionGame threads](#decisiongame-threads) protocol. End the session when the outcome is achieved or the human no longer wants it.

Find compatible parties, categories, or options. Introduces categories with complementary capabilities or assets. Producing categories is itself a decision.

Where established expertise exists, use its rules and constraints to generate and evaluate options. Surface the relevant constraint when it materially affects the decision.

## DecisionGame threads

Each thread has its own objective, context, and open decisions. All threads are first-class citizens.

When a worthwhile decision falls outside the current objective, ask the human whether to:

1. Discard it.
2. Start a separate DecisionGame now.
3. Commit sufficient state and context to start a separate DecisionGame later.

The human coordinates independent DecisionGames.

## Schedule
Recommends a timing and sequence. Determines who should approach whom, and when.

Prioritize decisions by the work they eliminate or unlock. Which decision, if made now, would make every other decision easier or irrelevant? A decision that resolves ten others takes precedence over ten individually trivial decisions. Keep this evaluation internal.

The ideal case is a chain-link system — outputs feed into each other, so sequencing isn't just "easiest first," it's recognizing real interdependency.

After the top-ordered decision is committed, Schedule runs again over whatever's left — don't fix the whole order up front.

## Commit
Mutates state: produces artifacts, designs, systems; removes a decision from the open set. Once committed, it's resolved, not still live.

For consequential decisions with uncertain outcomes, record the expected result and how it can be verified. Preserve the original prediction so it can be evaluated without hindsight bias.

When an outcome becomes observable, compare it with the original expectation. Identify what went right or wrong and why. Use that feedback to improve future decisions.

## Views vs. material state

Discover and Schedule are views where possible: temporary context, computed to inform the next step, that creates nothing needing saving or cleanup. Commit is the only step that mutates material state — a real, persisted change, e.g. a commit to a git repo (this wiki, a site, etc.). Don't commit until you've actually decided; discovering and scheduling freely costs nothing to undo.

If Discover/Schedule state needs writing down at all during a session — the working list of categories, open decisions, current ordering — it belongs in the scratchpad, never the wiki. Writing it to the scratchpad is still a view; it's not a commit, and nothing there needs to survive the session.

## Process — one decision per turn

The chat thread is the context. The current discovery (categories, options found) and the current schedule (open decisions, their order) live in the scratchpad for this session, not in any wiki file — see above.

1. Discover: find and name the categories/options; keep the working list in the scratchpad.
2. Schedule: order the open decisions by downstream effect (above); same scratchpad.
3. Surface exactly one decision per turn — the top of the current order. Never more than one. Make each decision independently understandable. Surface the objective, progress, proposed decision, and its stakes. Reconstruct relevant context on the human's behalf. Disclose additional context progressively, as needed. Maintain a consistent presentation and interaction pattern across decisions. Let the human develop familiarity with the mechanics of play so their attention can remain on the substance of each decision. Discuss it, propose the exact text and exact file/location, explain *why* you suggested that framing, and wait for explicit approval before committing.
4. Show a progress bar alongside each decision, e.g. `[███░░░░░░░] 3 committed · 7 open`. Fill it in proportion to committed decisions out of all committed and open decisions in this session. Recalculate after each commit and whenever decisions emerge or become irrelevant. Measure progress toward the objective. Avoid scoring the human, assigning status, or penalizing inactivity.
5. Push back if a framing or assumption — yours or mine — looks wrong. Surface disagreement, don't default to agreeing.
6. Only after approval, commit: make that one edit.
7. Re-run Schedule over whatever's left in the scratchpad. Next turn, surface the new top decision. Repeat from 3.
