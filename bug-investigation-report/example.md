# 34634 — Unmapped transit

> This is an example of a completed report. Copy the format, structure and writing style, not this incident. Links are examples. In a real report each one points at the file the Journey SDK wrote, relative to the extracted log bundle.

## Bug summary

The user planned an eight-leg journey from a GPS location by London Blackfriars to Westfield London. They skipped the first walk, then completed the next three legs. The fourth leg was an unmapped walk out of West Hampstead Thameslink, from platform 4 to the station entrance. The next leg was an outdoor walk from that entrance to Exit Main at West Hampstead. That walk never started, and neither did the three legs after it. The reporter says that after pressing continue on the unmapped screen, the bottom sheet showed a loading animation and did not move on.

## Cause

The outdoor leg contained the same coordinates for both the start and end points (E3). It already carried the journey-plan `Route` built from its geometry (E7). That leg is index 4 of 8, in the middle of the route.

When the SDK attempted to plan the leg, the outdoor module returned a failure J0001 (E1). That failure did not store a planned outdoor route (C1). `getJourneyDetails` still returned a success result, with a failed leg count of 1 (E2). `StartJourneyUseCase` then started the journey (E4). After the user confirmed they had completed the unmapped leg (Q1, E5), outdoor executor creation failed because `plannedRoutes` had no entry for that `Route` (E6, C3).

`StartJourneyUseCase` checks three things before a journey starts, and this leg passed all three (C2). The details result is a success whatever the failed leg count. The outdoor navigator is registered. The missing-`Route` check covers only an indoor leg whose `route` is null, so this outdoor leg was not refused.

With no executor, the journey state stayed null (C4), so the unmapped screen stayed on its loading branch (C5). The three later legs never started (E8). Why the plan stored one coordinate on those two nodes is still open (O1).

## Open questions

- **O1** — Why the journey plan stored Entrance `ENT_4900WHMPSTM1` and Exit Main `ENT_4900WHMDSTD0` at the same coordinate, `51.546799, -0.190475`.

## Endpoints

| Field | Origin | Destination |
| --- | --- | --- |
| Type | unmapped | mapped-poi |
| Name | Origin | unknown |
| Map name | | Westfield London |
| Node ID | | 400-509 |
| Map ID | | `bdde2e1b-05cd-4e9f-986a-7f152cb6bb38` |
| Cluster ID | | `7700d7ae-2e7a-4466-95aa-6fb800b8e374` |
| Map version | | 1.197 |
| Latitude | 51.511992000000006 | 51.5054161 |
| Longitude | -0.1038617 | -0.2183294 |
| Elevation | | |
| Location source | | |
| Heading | | |
| Stop ID | | |

## QA report

**Steps:** From the work item. 1. Plan the route. 2. Lock the phone for at least 45 minutes. 3. Unlock and click skip to next stage at the unmapped changeover (continue to entrance). 4. The app displays a rogue UI state. Frequency: consistent.

| Claim | Reported | Expected | Finding | Evidence |
| --- | --- | --- | --- | --- |
| Q1 | "unlocking the phone and clicking next step (continue to station exit)", then "Rouge UI app state was shown, with bottom sheet displaying loading animation" | "skips to next transit leg" | Supported. The next leg is the outdoor walk at index 4, and the next transit leg is index 6. | E5 settles the continue press. E6 and C3–C5 account for the loading screen. The screenshot and recording were not reviewed. |
| Q2 | "lock the phone for 45 mins at least", "instructions was delivered at the 45min mark" | Unknown | Unresolved, and not needed for the account | The screen lock is not logged. The leg failed to plan before the journey started (E1, E4). The continue press was 26 min 32 s after the start (E5). |
| Q3 | "EXACT ROUTE: Maze Hill --unmapped transit--> West Hampstead" | Unknown | Contradicted for this session | The journey log origin is a GPS location by London Blackfriars (journey log line 5). It may describe a different run. |
| Q4 | "consistent" | Unknown | Unresolved | One session was supplied. |
| Q5 | "Example 2: Journey in LA comes up with unnecessary last leg" | Unknown | Unresolved | Not in this log bundle. |

## Context

| Field | Value |
| --- | --- |
| Journey ID | `cd32d203-6f74-4eb4-be0e-bbe4a06edbf7` |
| Device ID | `b501d8bb-026c-47bf-973f-a17f7817c4e5` |
| Device | Pixel 7, Android 16, timezone `+0000` |
| App version | Waymap 2.24.0, build 119150 |
| Map environment | `live` |
| Deployment | `LDN` |
| Journey started | 2026-11-27 12:02:27.565 |
| Journey log | [Log-Journey-2026-11-27-12-02-27.558.csv](cd32d203-6f74-4eb4-be0e-bbe4a06edbf7/Log-Journey-2026-11-27-12-02-27.558.csv) |
| Debug log | [Log-SDK-Debug-2026-11-27-12-01-05.422.csv](undefined/Log-SDK-Debug-2026-11-27-12-01-05.422.csv) |
| Work item | [#34634](https://dev.azure.com/Waymap/End%20User%20Experience/_workitems/edit/34634). Repro steps, log bundle, recording, screenshot. |
| App source | `waymap-android-2` tag `2.24.0.119150` (`9fdafae9`), `silversdk` 0.1.106 |
| SDK source | `WaymapSDK` tag `0.1.106` (`f3099bb`), `journey` 0.0.130, `WaymapOutdoorNavigation` 1.0.44 |
| Journey source | `JourneySDK` tag `0.0.130` (`745cad7e`) |
| Outdoor navigator source | `ApplicationModules` tag `v1.0.44` (`53ad900`) |

## Journey legs

Ends are the journey-log leg summary at 12:02:27 (lines 9–16). Navigation files were searched as `<journeyId>/**/Log-Navigation-*`. This bundle holds them directly in the journey folder. The only skip in the journey log is `Skipping to leg index:1 (2/8)` at 12:02:39.330 (line 31). The other legs advanced on completion, which writes no journey-log row. Details plan is the leg's `* Leg Planned` outcome when the journey details were opened at 12:02:20. Start plan is the outcome when the journey was planned again at start, at 12:02:27.

| Index | Type | LegId | From | To | Details plan | Start plan | Navigation file |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 1 | `3e52e2ea-c3e7-48f9-9371-06b3190b65ae` | Origin, unmapped | London Blackfriars, unmapped | SUCCESS | SUCCESS | [Log-Navigation-Outdoor-1-2026-11-27-12-02-27.557.csv](cd32d203-6f74-4eb4-be0e-bbe4a06edbf7/Log-Navigation-Outdoor-1-2026-11-27-12-02-27.557.csv) |
| 1 | -1 | `2660bc6b-d5d2-454f-a077-244a71d7480b` | London Blackfriars | platform 2, stop `9100BLFR2` | SUCCESS | SUCCESS | [Log-Navigation-Unmapped-2-2026-11-27-12-02-39.331.csv](cd32d203-6f74-4eb4-be0e-bbe4a06edbf7/Log-Navigation-Unmapped-2-2026-11-27-12-02-39.331.csv) |
| 2 | 16 | `5895c615-c5c9-4770-869a-e6190612fcb7` | platform 2, `9100BLFR2` | platform 4, `9100WHMPSTM4` | SUCCESS | SUCCESS | [Log-Navigation-Transit-3-2026-11-27-12-02-42.309.csv](cd32d203-6f74-4eb4-be0e-bbe4a06edbf7/Log-Navigation-Transit-3-2026-11-27-12-02-42.309.csv) |
| 3 | -1 | `20073f6f-5926-437c-9313-d64061e87ad4` | platform 4, `9100WHMPSTM4` | Entrance `ENT_4900WHMPSTM1` | SUCCESS | SUCCESS | [Log-Navigation-Unmapped-4-2026-11-27-12-19-21.976.csv](cd32d203-6f74-4eb4-be0e-bbe4a06edbf7/Log-Navigation-Unmapped-4-2026-11-27-12-19-21.976.csv) |
| 4 | 1 | `40ca0cf3-e14a-4b37-a5ee-ca4de94ac971` | Entrance `ENT_4900WHMPSTM1`, `51.546799, -0.190475` | Exit Main `ENT_4900WHMDSTD0`, `51.546799, -0.190475` | FAILURE `J0001` (E1) | FAILURE `J0001` (E1) | [Log-Navigation-Outdoor-5-2026-11-27-12-28-59.329.csv](cd32d203-6f74-4eb4-be0e-bbe4a06edbf7/Log-Navigation-Outdoor-5-2026-11-27-12-28-59.329.csv) |
| 5 | -1 | `4662ca10-4e4b-4856-a1e6-a6681c671f05` | Exit Main `ENT_4900WHMDSTD0` | platform 1, `9100WHMDSTD1` | SUCCESS | SUCCESS | None |
| 6 | 16 | `3f1932f7-258e-4180-8403-a38cf8fe7055` | platform 1, `9100WHMDSTD1` | Platform 1, `9100SHPDSB1` | SUCCESS | SUCCESS | None |
| 7 | 0 | `c03da206-c831-4a1e-a7d6-d657088ef16a` | Platform 1, `9100SHPDSB1` | `unknown`, node `400-509` | SUCCESS | SUCCESS | None |

Index 4 has no `Started navigation executor` row. This session writes DEBUG rows, such as that line in the other navigation files, so the absence is consistent with the failed create. It ends with ERROR `Failed to create navigation executor` (E6). That ERROR is the failed create.

## Planning requests

This journey does not share a map or cluster across its ends, so the summary row is `API Planning Completed`, one row for all seven summaries in that call. Two earlier calls in the same file, at 12:01:10 (0 summaries) and 12:01:55 (2 summaries), do not include this journey. The details plan and the start plan each wrote one `* Leg Planned` row for each of the 8 legs (debug lines 12–22 and 25–32).

| Event | Time | Covers | Outcome |
| --- | --- | --- | --- |
| API Planning Completed | 12:02:13.087 | Seven journey ids; this journey is the first. No leg id. | SUCCESS, duration 3940 ms |
| Cluster Enriched | 12:02:13.088 | The same seven journey ids | SUCCESS |
| Leg Details Planned | 12:02:21.495 | Details plan for this journey, 8 legs | SUCCESS, failed count 1 |
| Leg Details Planned | 12:02:27.561 | Start plan for this journey, 8 legs | SUCCESS, failed count 1 |

```
2026-11-27 12:02:27.557,INFO, Outdoor Leg Planned, cd32d203-6f74-4eb4-be0e-bbe4a06edbf7, 40ca0cf3-e14a-4b37-a5ee-ca4de94ac971, 4, 1, 199, FAILURE, false, PLAN_ERROR, vj3, "ValidationError(... code=J0001, message=startCoord has the same value as endCoord 51.546799,-0.190475 ...)"
```

## Evidence

| Evidence | Time | Leg | Event | Source |
| --- | --- | --- | --- | --- |
| E1 | 12:02:20.641 and 12:02:27.557 | 4 | Outdoor plan FAILURE, `J0001`, identical coordinates | Debug log lines 18 and 29 |
| E2 | 12:02:21.495 and 12:02:27.561 | | `Leg Details Planned` SUCCESS, Leg Count 8, Failed Leg Count 1 | Debug log lines 24 and 33 |
| E3 | 12:02:27.564 | 4 | Leg summary. Entrance `ENT_4900WHMPSTM1` and Exit Main `ENT_4900WHMDSTD0` both at `51.546799, -0.190475`. | Journey log line 13 |
| E4 | 12:02:27.565 | | `Journey started` | Journey log line 17 |
| E5 | 12:28:59.329–12:28:59.331 | 3 | Location at the route end, `51.546799, -0.190475`, then `Stopped navigation executor`. The last GPS fix was about 105 m from the route end, outside the 10 m arrival distance, so the leg completed on a confirmation. | `Log-Navigation-Unmapped-4-2026-11-27-12-19-21.976.csv` lines 734–736 |
| E6 | 12:28:59.346 | 4 | `Failed to create navigation executor`. No location rows. `Started navigation executor` (DEBUG) unobserved. | `Log-Navigation-Outdoor-5-2026-11-27-12-28-59.329.csv` line 28 |
| E7 | 12:28:59.339–12:28:59.346 | 4 | 17 stored geometry points, from `51.54848, -0.19184` to `51.54747, -0.19118`. Point 12 is `51.54679, -0.19048`. | `Log-Navigation-Outdoor-5-2026-11-27-12-28-59.329.csv` lines 10–26 |
| E8 | Through 14:12:29.843 | 5–7 | No navigation file. `Journey stopped` (INFO, journey log) unobserved. The last journey row is device status. | Journey folder listing; journey log line 3199 |

## Video

The work item attaches a recording, `MicrosoftTeams-video (5) (1).m4v`, and a screenshot in the repro steps. Neither was reviewed for this report, so the reporter's loading animation is not matched to a timecode.

## Code

| Code | Step | Source | Expected | This session |
| --- | --- | --- | --- | --- |
| C1 | Plan the outdoor leg | `GetDetailedJourneyPlanUseCase.planLegRoute`, lines 126–169, calls `DefaultOutdoorNavigator.planRoute`, lines 66–78. `plannedRoutes` is written only on success, line 76. A failure logs `* Leg Planned` FAILURE, lines 148–158, and `planLegs` keeps the unelaborated leg, lines 107–110. | A planned route in `plannedRoutes` for the leg's `Route` | E1. Equal coordinates, `J0001`, leg stays unelaborated. |
| C2 | Start anyway | `StartJourneyUseCase.invoke`, lines 36–56. It fails only when there is no detailed summary, lines 36–41, a leg type has no navigator, lines 43–46, or an indoor leg has no `route`, lines 48–56. `GetDetailedJourneyPlanUseCase.planLegs` logs SUCCESS and returns the summary whatever `failedLegCount` is, lines 113–120 and 72. | Every leg has a planned route before the journey starts | E2, E4. Started with Failed Leg Count 1. |
| C3 | Create the executor | `DefaultJourneyController.mapControllerStateToExecutor`, lines 134–145, calls `DefaultOutdoorNavigator.execute`, which returns `RouteNotFoundException` when `plannedRoutes` has no entry, lines 53–55. `logExecutorCreation` writes the ERROR, lines 366–371. | An outdoor executor | E6. The 17 stored geometry points (E7) are not the planned route. |
| C4 | Journey state | `DefaultJourneyController.startExecutor` returns null with no navigation-log row, lines 382–384. `observeLegState` emits a null leg state, lines 177–178, and `observeJourneyState` emits a null journey state, lines 200–203. | A journey state for index 4 | Unobserved in the logs. These paths write only to Logcat. No later navigation file opened (E8). |
| C5 | Screen | App `UnmappedLegViewModel.uiState` maps a null journey state to `Loading`, line 50, and `UnmappedLegScreen` shows `LoadingScreen`, line 53. Continue sends `ConfirmLocation(true)`, lines 103–110. | The outdoor leg screen | Q1. The reporter saw a loading animation. |

## Gaps

| Question | Established | Next check | Would settle it |
| --- | --- | --- | --- |
| O1 | The outdoor planner rejected the coordinates it was given (E1). Both nodes already shared `51.546799, -0.190475` on the leg summary (E3). The leg's geometry runs from platform 4 to platform 1 and passes that coordinate at point 12 (E7). | The journey-plan response that produced this leg's start and end nodes. The attached `Blackfriars-Westfield_00*.json` files contain no West Hampstead nodes, so they are not that response. | A response field that shows whether the duplicate coordinate came from the planner or from a later rewrite. |
