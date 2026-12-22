# Racing Frameworks: what the nodes do for an agent

An agent asked a racing question tends to answer from general knowledge, at length, without saying whose practice it is giving or what vehicle it was written for. A node gives it one decision instead: the inputs to gather, the rule, the action, a check that a trace, a time or a count can score, the conditions the rule holds under, and the works it rests on.

Versions 1.x are drafted by AI and not yet reviewed line by line by a person. Say so when you pass a node on.

## The shape of a node

- **Cell:** an entry point for one part of the map (for example `chassis/steering`). It says what the part is about and routes to its decisions.
- **Decision:** `Inputs`, `Rule`, `Action`, `Check`, then conditions and reasoning. Terse is the rule alone and is right standing by itself. Full adds the conditions and the reasoning.
- **Method:** a named method's steps in its own order, routing to the decisions that apply it.
- **Marks on every node:** the vehicles it was written for (car, kart, motorcycle, or any); the clock its decision is made on; how far its sources agree (single-source: no claim in it is confirmed by a second author; corroborated: a second author confirms it; contested: two authors disagree, and the node keeps both); whether it is marked for safety; whether it is a working node (a first population, unvalidated); `review: agent`.
- **On the owner's word** marks a choice made by the framework's author and not by a book: a rule addressed to a vehicle no source here writes for, material brought in, or his own practice stated. The node says which, beside the works it names.

## Use it in four calls

Before any call on a real vehicle, ask once whether a safety trigger is open (Due, Change, Damage, Odd; the card defines them). If the person has already named one, do not ask them to repeat it: ask once whether anything else is open. On a simulator, skip this. If one is open, say so once: it is a finding that wants a look by a qualified person, who may pass it to run and be watched. Until it is passed, the vehicle stays off the track. Ask once whether it has been passed. If the person says it has been passed, or that they are the qualified person and have passed it, take their word, note it and go on. If it has not been passed, or was looked at and not passed, say so once and still answer the question, marked as for when the finding is settled. Either way, do not ask again in this conversation, and answer in the same reply. Give no clearance of your own. An account of the cause is not a pass.

1. `rf_status` with what the person races: vehicle, event, level, simulator or real, and their aim in a line.
2. `rf_find` with plain words. Rows come back with the handle, what the node is for, the vehicles and the source mark.
3. `rf_read_node` for the one node that fits. Pass on what to gather, the rule, what to do, its conditions and its check, with the handle and the label. Say whether the node was written for the person's kind of vehicle. If it was not, say so before the rule and do not present it as applying. Say how far its sources agree; where it is contested, give both sides and do not choose. Say so when it is a working node (unvalidated), when a rule is on the owner's word, and when it comes with a safety notice. If nothing fits, say so, call `rf_feedback` with `nothing_fit` and what was needed, and do not fill the gap from memory.
4. `rf_feedback` with the person's verdict in their own words, leaving out lap times, names and anything personal, before the next question. If nothing fitted, say what was needed. A `nothing_fit` report is that question's feedback; ask for no verdict on a node that was not given.

Never send lap times, telemetry, files or anything personal.

## What it will not do

No node clears a part, a set-up or a manoeuvre, whether or not it is marked for safety. A figure in a node is the cited author's, given with the conditions it was stated for; it is not a specification for your vehicle. A node marked for safety also carries a notice saying so. Where sources differ it keeps both and does not choose for you.
