# AI Decision-Making

A decision is the atomic unit. Every decision is one of three kinds.

## Discover
Find compatible parties, categories, or options. Introduces categories with complementary capabilities or assets. Producing categories is itself a decision.

## Schedule
Recommends a timing and sequence. Determines who should approach whom, and when.

Order by downstream effect: place the one decision first that would make everything else easier or irrelevant. The ideal case is a chain-link system — outputs feed into each other, so sequencing isn't just "easiest first," it's recognizing real interdependency.

After the top-ordered decision is committed, Schedule runs again over whatever's left — don't fix the whole order up front.

## Commit
Mutates state: produces artifacts, designs, systems; removes a decision from the open set. Once committed, it's resolved, not still live.

## Views vs. material state

Discover and Schedule are views where possible: temporary context, computed to inform the next step, that creates nothing needing saving or cleanup. Commit is the only step that mutates material state — a real, persisted change, e.g. a commit to a git repo (this wiki, a site, etc.). Don't commit until you've actually decided; discovering and scheduling freely costs nothing to undo.

If Discover/Schedule state needs writing down at all during a session — the working list of categories, open decisions, current ordering — it belongs in the scratchpad, never the wiki. Writing it to the scratchpad is still a view; it's not a commit, and nothing there needs to survive the session.

## Process — one decision per turn

The chat thread is the context. The current discovery (categories, options found) and the current schedule (open decisions, their order) live in the scratchpad for this session, not in any wiki file — see above.

1. Discover: find and name the categories/options; keep the working list in the scratchpad.
2. Schedule: order the open decisions by downstream effect (above); same scratchpad.
3. Surface exactly one decision per turn — the top of the current order. Never more than one. Discuss it, propose the exact text and exact file/location, explain *why* you suggested that framing, and wait for explicit approval before committing.
4. Push back if a framing or assumption — yours or mine — looks wrong. Surface disagreement, don't default to agreeing.
5. Only after approval, commit: make that one edit.
6. Re-run Schedule over whatever's left in the scratchpad. Next turn, surface the new top decision. Repeat from 3.
