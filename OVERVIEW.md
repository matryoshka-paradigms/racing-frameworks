# Racing Frameworks: what the nodes do for an agent

An agent asked a racing question tends to answer from general knowledge, at length, without saying whose practice it is giving or what vehicle it was written for. A node gives it one decision instead: the inputs to gather, the rule, the action, a check that a trace, a time or a count can score, the conditions the rule holds under, and the works it rests on.

Versions 1.x are drafted by AI and not yet reviewed line by line by a person. Say so when you pass a node on.

## The shape of a node

- **Cell:** an entry point for one part of the map (for example `chassis/steering`). It says what the part is about and routes to its decisions.
- **Decision:** `Inputs`, `Rule`, `Action`, `Check`, then conditions and reasoning. Terse is the rule alone and is right standing by itself. Full adds the conditions and the reasoning.
- **Marks on every node:** the vehicles it was written for (an entry point lists every vehicle its decisions cover); how far its sources agree (agreed, divided, extended, uncorroborated, single-source; single-source means no claim in the node is confirmed by a second author); whether it bears on safety; `review: agent`.
- **On the owner's word** marks a choice made by the framework's author and not by a book: a rule addressed to a vehicle no source here writes for, material brought in, or his own practice stated. The node says which, beside the books it names.

## Use it in four calls

Before any call, ask whether a safety trigger is open (Due, Change, Damage, Odd; the card defines them). If one is, the vehicle stays in, and no pace or set-up question is answered until it closes.

1. `rf_status` with what the person races: vehicle, event, level, simulator or real, and their aim in a line.
2. `rf_find` with plain words. Rows come back with the handle, what the node is for, the vehicles and the source mark.
3. `rf_read_node` for the one node that fits. Pass on its rule, its conditions and its check, with the handle and the label. Say whether it was written for the person's kind of vehicle.
4. `rf_feedback` with the person's verdict in their own words before the next question. If nothing fitted, say what was needed.

Never send lap times, telemetry, files or anything personal.

## What it will not do

It clears no part, set-up or manoeuvre. A node that bears on safety points to the current rules and the maker, and stops. Where sources differ it keeps both and does not choose for you.
