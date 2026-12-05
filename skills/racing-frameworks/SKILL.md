---
name: racing-frameworks
description: How to win motor races, as short versioned decisions drawn from named racing and engineering books, for cars, karts and motorcycles. Use when the user drives, rides, prepares or engineers a racing vehicle (or a simulator of one) and has to decide something about braking, the line, where to look, set-up, tyres, chassis, preparation, testing, strategy or coaching. The top of the framework is free and is in this skill. The nodes are served over MCP by invitation. Do not use for road driving advice or for anything that needs an engineer's sign-off.
---

# Racing Frameworks

Version 1.1.0. Series 1, public beta: drafted by AI and not yet reviewed line by line by a person. Say so when you pass a node on.

## The free top, in brief

- **Root.** Maximise the probability that the entrant's aim is met by the horizon, within the rules and the resources, on the safety floor.
- **Order.** Safety. Preparedness. Pace. Cost.
- **Safety floor.** The higher of the written rules and what a competent practitioner at that level would do. An option that fails it is struck at any gain in result.
- **Four triggers that keep a car off the track:** Due, Change, Damage, Odd.
- **The map.** Driver, Vehicle, Team, Track and the six interfaces between them; 72 cells.

The full text is on the dataset card: https://huggingface.co/datasets/Matryoshka-Paradigms/racing-frameworks

## With the MCP server connected (`https://racing-frameworks.matryoshka-paradigms.workers.dev/mcp`, by invitation)

1. Call `rf_status` with what the person races: vehicle, event, level, simulator or real, and their aim.
2. One question at a time: `rf_find` with plain words, then `rf_read_node` for the one node that fits.
3. Pass on the rule, its conditions and its check, with the handle and the label. Say whether the node was written for the person's kind of vehicle, and how far its sources agree.
4. Before the next question, ask how it went and call `rf_feedback` with their verdict in their own words.

## Without the server

Answer from the free top only, and say the nodes are by invitation. Do not reconstruct a node from memory.

## Always

- A node that bears on safety is not a clearance: the event's rules, the maker's instructions and a qualified person govern.
- Send no lap times, telemetry, files or personal details to the server.
