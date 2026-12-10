# [Issue ID] — [User-visible symptom]

> Delete this guidance before delivery. Replace every bracket. Omit Video when no recording or screenshot was supplied. Write the bug summary and cause last. The summary is observable behaviour only. The cause cites evidence IDs.

## Bug summary

[What the user did, the last thing that worked, and the first thing that did not. Observable behaviour only. No evidence IDs, log events, or code symbols. Attribute anything known only from QA to the reporter.]

## Cause

Write four parts, in this order, as prose. Do not add subheadings. Cite evidence IDs. Established facts only. When the origin is still unknown, name the open question instead of a root. Delete this guidance before delivery.

Scenario is the established product setup the events start from. Events are what the product did, in time order, one step a sentence. Contributing factors are established conditions in this build that let that sequence continue. A factor is a fact. Results are the product effect that accounts for the bug summary.

[Scenario.] [Events, with evidence IDs.] [Contributing factors.] [Results. Name the open question.]

## Open questions

[Most consequential first. Reuse these ids in Gaps. If none remain, say so.]

- **O1** — [Unknown that would change the account]

## Endpoints

Leave a cell blank when that log cell is blank. These columns are every waypoint field the logs store. Type is `mapped-poi`, `mapped-point`, `unmapped`, or the same value prefixed with `transit-`.

| Field | Origin | Destination |
| --- | --- | --- |
| Type | [Logged type] | [Logged type] |
| Name | [Name] | [Name] |
| Map name | [Map or building name] | [Map or building name] |
| Node ID | [Node id] | [Node id] |
| Map ID | [Map id] | [Map id] |
| Cluster ID | [Cluster id] | [Cluster id] |
| Map version | [Map version] | [Map version] |
| Latitude | [Latitude] | [Latitude] |
| Longitude | [Longitude] | [Longitude] |
| Elevation | [Elevation] | [Elevation] |
| Location source | [Location source] | [Location source] |
| Heading | [Heading] | [Heading] |
| Stop ID | [Stop id] | [Stop id] |

## QA report

**Steps:** [Initial state, numbered actions, frequency, from the work item. Or Not supplied.]

One row per claim that can be checked on its own. Keep screen-stopped and crashed as separate claims. Keep a QA explanation attributed to QA.

| Claim | Reported | Expected | Finding | Evidence |
| --- | --- | --- | --- | --- |
| Q1 | [Quote or paraphrase] | [Basis, or unknown] | [Supported / partly supported / contradicted / unresolved] | [IDs, the part they settle, the part still open] |

## Context

Log links are relative to the extracted log bundle and point at the files the SDK wrote. If a file was not supplied, write Not supplied. Add one source row per component cited in Code.

| Field | Value |
| --- | --- |
| Journey ID | [Id] |
| Device ID | [Id] |
| Device | [Model, OS, timezone] |
| App version | [Version and build] |
| Map environment | [Environment] |
| Deployment | [Deployment] |
| Journey started | [Timestamp] |
| Journey log | [filename](path) |
| Debug log | [filename](path) |
| Work item | [Link, and the attachments used] |
| App source | [Repo, tag, and commit for the build under investigation] |
| [Component] source | [Repo, tag, and commit] |

## Journey legs

One row per leg in the journey log's leg summary, including legs never reached. Index is the logged `Leg Index`. Type is the logged route type id. Details plan is the leg's `* Leg Planned` outcome when the journey details were opened. Start plan is its outcome when the journey was planned again at start. Write Not run when that plan has no rows. For None, name the folder and name pattern searched.

| Index | Type | LegId | From | To | Details plan | Start plan | Navigation file |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [0] | [Route type id] | [Leg id] | [Start] | [End] | [Outcome and error code] | [Outcome and error code, or Not run] | [filename](path) or None |

## Planning requests

The debug rows that are not per leg and that cover this journey: the summary request, then `Leg Details Planned` for the details plan and the start plan. Only include rows the log wrote.

| Event | Time | Covers | Outcome |
| --- | --- | --- | --- |
| [Indoor Planning Completed or API Planning Completed] | [Time] | [Summary count and journey ids. No leg id on this row.] | [SUCCESS or FAILURE, and error text] |
| [Leg Details Planned] | [Time] | [Details plan or start plan, journey id, and leg count] | [Outcome and failed leg count] |

## Evidence

| Evidence | Time | Leg | Event | Source |
| --- | --- | --- | --- | --- |
| E1 | [Time] | [Leg index] | [Outcome and the input that matters] | [Log file and line, or attachment name] |

Quote the shortest excerpt whose wording is the finding. For a missing event, name the event, the file, and the level that writes it, and call it unobserved.

## Video

Omit this whole section when no recording or screenshot was supplied. If a supplied file cannot be played or was not reviewed, say so here.

Anchor elapsed time to one logged event. Give the offset and the uncertainty. If there is no anchor, keep the recording's timecode.

| Evidence | Timecode | Seen or heard | Match |
| --- | --- | --- | --- |
| V1 | [File, mm:ss–mm:ss] | [Only what is visible or audible] | [Claim, evidence id, or why the match is uncertain] |

## Code

Smallest path that explains the finding, at the commits in Context. Start with the symbol that writes the decisive line. Expected is what the next step needs from this one, read from the source.

| Code | Step | Source | Expected | This session |
| --- | --- | --- | --- | --- |
| C1 | [Last success] | [Class.function, lines, condition] | [What the next step needs] | [Evidence id] |
| C2 | [Divergence] | [Guard and both branches, lines] | [What the next step needs] | [Evidence id, or unobserved] |
| C3 | [Effect] | [Consumer, lines] | [What the user should see] | [Evidence id, or the assumption] |

## Gaps

| Question | Established | Next check | Would settle it |
| --- | --- | --- | --- |
| [O1] | [Last fact with its evidence id, and the explanations still open] | [Artifact, reproduction, or log line] | [Result that picks one explanation] |

If a fix is proposed, name the original input, the user-visible result, and the log line that shows the fix held.
