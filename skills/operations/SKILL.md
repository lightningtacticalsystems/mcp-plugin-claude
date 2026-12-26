---
name: operations
description: Finds the user's Lightning sessions, debriefs their operations and looks up operator profiles. Use when the user asks to list their sessions, to review, summarize or compare the operations of a session (such as their last one), asks about its scores, winners, area captures, trophies, team changes or an operator's performance, asks for their own Lightning operator profile or the profile of an operator number (OPR-1000), or asks how a Lightning operation mode or trophy works.
---

# Operations

Turn the operations of a Lightning session into a clear debrief for operators and organizers, and answer questions about operators and operation modes.

## Read the reference documents

Lightning publishes the reference documents that explain its data. Before the first use of `get_sessions` or `get_operations_by_session` in a conversation, or to explain a mode or a trophy:

1. Call `get_document` with the name `summary`. It lists the other documents and when to read them.
2. Read the ones the request needs: `terminology` to name teams and operators, `operations-modes` for the modes, their events and their trophies. A plain list of sessions does not need `operations-modes`, and an operator profile needs no document.

- Read each document once per conversation. If a name in `summary` does not work, call `list_documents`.
- Use the documents for names, rules and the meaning of events and trophies. Use this skill for how to read the returned fields and write the answer.
- If the documents are unavailable, continue with this skill and do not invent the meaning of a mode, event or trophy.
- If a mode is missing from the documents, report only its scores, teams, winner and events.
- For a question about how a mode or trophy works, answer from `operations-modes`, without loading any session.

## Get the data

### Sessions and operations

1. Find the session.
   - If the user gave a session ID, use it.
   - Otherwise call `get_sessions`. It returns the sessions the user organized or played in, most recent first, with their ID, period, number of operations and modes.
   - For "my last session", take the first one. For a date or a mode, take the one that matches. If several match, list them with their date, number of operations and modes, and ask which one.
   - `get_sessions` returns at most the 50 most recent sessions. If it returns 50 and the session the user wants is older than all of them, say that it may exist but is beyond this limit, and ask for its session ID. Never say that it does not exist, and never present 50 as the user's total number of sessions.
   - Never guess an ID, and do not use an operation ID from a report link as a session ID.
2. If the user only wants their sessions, list them and stop there.
3. Call `get_operations_by_session` with the session ID. One call returns every operation of the session, most recent first, so do not repeat it for each operation.
4. To compare sessions, call it once per session, only for the sessions the question needs.

### Operator profiles

- For the user's own profile, call `get_operator_profile_mine`. Also call it when the user asks about their own performance in a session: its `number` identifies them among the operators, as `OPR-<number>`.
- For another operator, call `get_operator_profile_by_number` with the number only: 1000 for `OPR-1000`. There is no search by name. If the user gives only a name, take the number from session data already loaded, or ask for it. Never guess a number.
- Guests (`GST-<number>`) have no profile. Never look up a guest number.
- `null` means that the user's account is not linked to an operator profile, or that no operator has this number. Say so. If the user's own profile is `null`, ask which operator or guest they were.
- A profile gives a name, hashtags, the total number of operations played and trophies won, and a link. It gives neither the list of these operations or trophies, nor another operator's sessions. Do not look up every operator of a session for a debrief.

If a result is empty or an error, say so plainly. If sign-in is needed, ask the user to reconnect Lightning.

## Read the data

- `begin`, `end` and `time` are in UTC. Convert them to the user's time zone when it is known; otherwise label them as UTC.
- `OPR-<number>: <name>` is a registered operator. `GST-<number>` is a guest. Guest numbers are reused: never treat the same guest number in two sessions as the same person.
- Final scores are in `teams[].score`: `points`, or `time` in milliseconds for `invasion`. `rank` is the final rank. `winner.teamName` names the winning team.
- `timeline` lists the events. `action` is the event, `area` the area, `byOperator` the operator the event is about and `forTeam` that operator's own team. The team that benefits can be a different one: see the modes below.
- `trophies` are awards, with the operator or team who won them. `action` and trophy names are the names of the `operations-modes` document written as one word, sometimes with a slightly different spelling: `DominationCapturesFirstOne` is "Domination captures first one", `DropCatched` is "Drop caught".
- An operation without `end` may still be running: do not declare a winner. An operation with an `end` but no `winner.teamName` is finished without a recorded winner: say so, and do not deduce one.

## Adapt to the mode

Check the `mode` of each operation first.

- `domination`: `AreaCaptured` is a capture. Area holds only apply to this mode.
- `invasion`: `AreaCaptured` is the capture of the targeted area by the attackers. The score is the time a team took to capture the whole route as attackers, so the lowest wins. Show it in minutes and seconds, never as "0 points".
- `prisoners`: in `OperatorCaptured` and `OperatorCapturedBy`, `byOperator` is the operator who **was captured**, and `forTeam` their own team. The capturing operator is not in the timeline: only trophies can name one. Never credit `byOperator` with the capture.
- `warmup`: `OperatorRespawned` is an operator's return, which gives points to the opponents.
- `contamination`: `byOperator` is the operator who was contaminated or who deserted. There is usually no winner.
- `convoy`: for `ConvoySuccessByAttacker` and `ConvoyHijackedByConveyor`, the operator acted for the opposing team.
- `convoy` and `invasion` are played in two rounds, with the roles swapped. One operation contains both, so its timeline can start and complete twice. `OperationsSeriesComplete` closes the second round.

Area captures only exist in `domination` and `invasion`. For any other mode, do not mention area captures, and do not present their absence as zero captures. If the user asks about area captures and the session has neither mode, say that they only exist in these two modes.

If a session mixes modes, count captures separately for `domination` and `invasion`, and say which mode each count covers. Do not compare scores between different modes.

## Compute

- In `domination` and `invasion`, count captures per operator from the `AreaCaptured` events. In `domination`, include operators listed in `teams` who have no capture.
- Teams can change between operations. Work out each operator's wins from the team they were in for that operation, never from the team name alone.
- In `domination`, an area is held from its capture until the next capture of the same area, or until the end of the operation.
- The timeline has no running score and no amounts of resources. Do not state the score at a given moment, or how much an operator extracted or conveyed.

## Write the answer

Answer in the user's language. For a specific question, answer only that. For a full debrief:

1. Start with the date of the session and the overall result: number of operations, mode and wins.
2. Give one table in chronological order: start time, mode if it varies, final score of each team, winner, and number of captures for `domination` and `invasion`.
3. Point out what stands out: closest operation, most one-sided one, trophies, team changes and, in `domination`, long holds and areas that changed hands often.
4. For `domination`, rank operators by captures.
5. Link each operation to its report with `link`.

For a profile, give the name, number, hashtags if any, operations played, trophies won and the link.

Captures are only part of an operator's contribution: they may defend or support without capturing. Never describe an operator without captures as inactive or weak. Do not rank or judge operators from the totals of their profiles.

Report only what the data shows. It contains no hits, eliminations or positions.
