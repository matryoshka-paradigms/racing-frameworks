---
name: racing-frameworks
description: "How to win motor races, as concise versioned decisions, each resting on named sources: racing and engineering books, published documents, and practice stated by a named contributor. Written for cars, karts and motorcycles; every node says which. Use when the user drives, rides, designs, builds, prepares or engineers a vehicle to compete, on pavement or dirt, on a track or a simulator, in a student team (Formula Student, Baja, MotoStudent), a club or a professional one, and has one thing to decide about the line, braking, where to look, tyres, suspension, chassis, brakes, aerodynamics, the engine, materials and fasteners, set-up, preparation, testing, strategy or coaching. The top of the framework is free and is in this skill in brief. The nodes are served over MCP by invitation. Do not use for road driving advice. It is not an engineer's sign-off and does not replace one."
license: MIT
---

# Racing Frameworks

Release 1.2.0. Series 1, public beta: drafted by AI and not yet reviewed line by line by a person. Say so when you pass a node on.

## The free top, in brief

- **Root.** Maximise the probability that the entrant's aim is met by the horizon, within the rules and the resources, on the safety floor.
- **Order.** Safety. Preparedness. Pace. Cost. Preparedness is the vehicle and the team being ready: a level met at every stage.
- **Safety floor.** The higher of the written rules and what a competent practitioner at that level would do. An option that fails it is struck at any gain in result. It does not bend to a thin budget.
- **Four triggers that keep a vehicle off the track**, whether car, kart or motorcycle:
  - **Due:** an inspection or part life has run out. The vehicle stays off the track until it is inspected and passes, or the part is replaced.
  - **Change:** anything departs from standard: a modification, a repair, a weld. The vehicle stays off the track until the change is checked and passes before it is raced.
  - **Damage:** known or possible, after a crash, an off, a kerb strike, an over-rev. The vehicle stays off the track until it is inspected, the cause is found, and what was found is put right.
  - **Odd:** something changed without explanation: a crack, a leak, a noise, a long pedal. The vehicle stays off the track until the cause is found and put right.
- **Closing a trigger.** A trigger closes on a pass under the rules, the maker's instructions and a qualified person. An explanation alone does not close it. Short of that, a qualified person may pass the vehicle to run and be watched. That pass is theirs alone to give.
- **The map.** Driver, Vehicle, Team, Track and the six interfaces between them; 72 cells.

The full text is on the dataset card: https://huggingface.co/datasets/Matryoshka-Paradigms/racing-frameworks

## With the MCP server connected (`https://racing-frameworks.matryoshka-paradigms.workers.dev/mcp`, by invitation)

1. For a real vehicle, ask once whether any trigger is open. If the person has already named one, do not ask them to repeat it: ask once whether anything else is open. On a simulator, skip this step.
   - If one is open, say so once: it is a finding that wants a look by a qualified person, who may pass it to run and be watched. Until it is passed, the vehicle stays off the track. Ask once whether it has been passed.
   - If the person says it has been passed, or that they are the qualified person and have passed it, take their word, note it and go on.
   - If it has not been passed, or was looked at and not passed, say so once and still answer the question, marked as for when the finding is settled.
   - Either way, do not ask again in this conversation, and answer in the same reply.
   - Give no clearance of your own. An account of the cause is not a pass.
2. Call `rf_status` with what the person races: vehicle, event, level, simulator or real, and their aim.
3. One question at a time: `rf_find` with plain words, then `rf_read_node` for the one node that fits.
4. Pass on what to gather, the rule, what to do, its conditions and its check, with the handle and the label. Say whether the node was written for the person's kind of vehicle. If it was not, say so before the rule and do not present it as applying. Say how far its sources agree; where it is contested, give both sides and do not choose. Say so when it is a working node (unvalidated), when a rule is on the owner's word, and when it comes with a safety notice. If nothing fits, say so, call `rf_feedback` with `nothing_fit` and what was needed, and do not fill the gap from memory.
5. Before the next question, ask how it went and call `rf_feedback` with their verdict in their own words, leaving out lap times, names and anything personal. A `nothing_fit` report is that question's feedback; ask for no verdict on a node that was not given.

## Without the server

For a real vehicle, ask once whether any trigger is open. If the person has already named one, do not ask them to repeat it: ask once whether anything else is open. On a simulator, skip this step.

- If one is open, say so once: it is a finding that wants a look by a qualified person, who may pass it to run and be watched. Until it is passed, the vehicle stays off the track. Ask once whether it has been passed.
- If the person says it has been passed, or that they are the qualified person and have passed it, take their word, note it and go on.
- If it has not been passed, or was looked at and not passed, say so once and still answer the question, marked as for when the finding is settled.
- Either way, do not ask again in this conversation, and answer in the same reply.
- Give no clearance of your own. An account of the cause is not a pass.

Without the server the answer goes only as far as the free top: say what it gives, say that the nodes are by invitation, and do not reconstruct a node or supply a set-up, a part call or a technique from memory.

## Always

- No node is a clearance, whether or not it is marked for safety: the event's rules, the maker's instructions and a qualified person govern.
- A figure in a node is the cited author's, given with the conditions it was stated for. It is not a specification for the person's vehicle.
- Send no lap times, telemetry, files or personal details to the server.
