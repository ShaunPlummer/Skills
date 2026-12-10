---
name: bug-investigation-report
description: >-
  Writes a bug investigation report that compares every piece of evidence for a
  Journey SDK bug (work item, session logs, recordings, screenshots) against the
  app and SDK components at the failing build to identify the root cause. Use
  when the user asks for a bug investigation, a root cause analysis, a
  session-log bug report, or to fill the bug investigation report template.
---

# Bug investigation report

## Process

1. Complete 'Gather the evidence'.
2. Complete 'Build the timeline'.
3. Complete 'Compare against the components'.
4. Copy [template.md](template.md) to `<issue-id>-<symptom>.md` next to the log bundle, then complete 'Write the report'. Match the shape of [example.md](example.md). The example's facts belong to that incident only.
5. Complete 'Review'.
6. Share the report's file name with the user.

## Gather the evidence

Collect every artifact before reading any one of them closely. Record each one in Context, or as Not supplied.

- **Work item.** For Azure DevOps use `az boards work-item show --id <id> --org <org> --expand relations`. Read the title, the repro steps, the comments, and the attachment names. QA's wording becomes the QA report claims.
- **Log bundle.** The journey folder, every navigation file in it, and the debug file. List the folder so a missing file can be recorded as None plus the search.
- **Recordings and screenshots.** Note each attachment. If one cannot be opened, say so in Video rather than describing it.
- **Source at the build.** Find the app tag for the build number, then follow the dependency versions down to each SDK component the logs touch. Record each repo, tag, and commit in Context. If a component's commit is not the one in the build, say so and do not cite it as the cause.

Use the work item and attachments to locate the session. They are claims to check, not established facts.

## Build the timeline

Put the session's rows in time order across all three logs, then read them against these rules.

| Log | Path | Use |
| --- | --- | --- |
| Journey | `<base>/<journeyId>/Log-Journey-*.csv` | Start, leg summaries, skips, stop |
| Navigation | `<base>/<journeyId>/<legId>/Log-Navigation-{Unmapped\|Indoor\|Outdoor\|Transit}[-position]-*.csv`. Exported bundles may flatten these into the journey folder. | One leg's executor |
| Debug | `<base>/<folder>/Log-SDK-Debug-*.csv` | Planning. Outside every journey folder, one file per process. Exported bundles place it in a folder such as `undefined/`. |

A debug file is written only when SDK debug logging is enabled. A missing debug file is that gap, not a successful plan.

`Leg Index` is 0-based and is the preferred way to name a leg. Navigation filenames and `Journey Sequence Position` use position, `index + 1` / count. A skip is `Skipping to leg index:<index> (<position>/<count>)`.

Every log writes the route type as a numeric id. Report the id. Debug event names already carry the family, such as `Transit Leg Planned`.

| Id | Route type |
| --- | --- |
| -1 | Unmapped |
| 0 | Indoor |
| 1 | Outdoor |
| 2 | Transit |
| 4 | Tram |
| 8 | Subway |
| 16 | Rail |
| 32 | Bus |
| 64 | Ferry |
| 128 | Cable car |

### Planning rows

Planning is two phases. Report only rows that were written.

Summary (`planJourney`), one row per request, no leg id:

- Same map or same cluster (intra-venue or intra-cluster walk): one `Indoor Planning Completed`.
- Otherwise: one `API Planning Completed` per API call. `Summary Count` and `Journey IDs` list every summary that call returned.

`Cluster Enriched` is written only after a successful plan is saved.

Details, which runs twice. The details plan runs when the app opens the journey details (`getJourneyDetails`). The start plan runs again inside `StartJourneyUseCase`. Each writes, for that journey, one `* Leg Planned` row per leg in its summary, then one `Leg Details Planned`. A summary with five legs writes five `* Leg Planned` rows per plan, and `Leg Count` is 5. If the journey was never started, the start plan has no rows. Other summaries from the same call have no leg rows unless their details were requested. A missing leg row is a gap to report.

An already elaborated leg (typical of an intra-venue or intra-cluster walk) logs SUCCESS, blank duration, `Is Elaborated` true, and does not call `planRoute`. `Leg Details Planned` stays SUCCESS when some legs failed. `Failed Leg Count` is the signal.

| What failed | Where it shows |
| --- | --- |
| Summary request | The completed row only (`Indoor Planning Completed` or `API Planning Completed`), Outcome FAILURE. No `* Leg Planned` row exists. |
| A leg at details time | That leg's `* Leg Planned` FAILURE. Details does not write a new completed row. `Leg Details Planned` carries the failed count. |

### Execution rows

A navigation file is created when executor creation is logged. That requires the leg's journey-plan `Route` and a registered navigator. It does not require the navigator's planned route. `Failed to create navigation executor` is ERROR. `Started navigation executor` is DEBUG. If the session wrote other DEBUG rows, a missing start line is evidence. If it did not, the missing line says nothing. A missing file is not that ERROR.

A completed leg advances to the next index without a journey-log row. Only a skip writes `Skipping to leg index`. A missing skip does not mean a leg never started. The navigation file is the evidence.

## Compare against the components

For each step in the timeline, find the component that wrote the row, read the code at the investigated commit, and state what the next step needs from it. The first step where the session differs from that is the divergence. Then read the guard that let the session carry on past it, and the consumer that turned it into what the user saw.

| Step | Rows | Component |
| --- | --- | --- |
| Plan summaries | `API Planning Completed`, `Indoor Planning Completed`, `Cluster Enriched` | `GetJourneyPlanFromAPIUseCase`, `GetJourneyPlanFromIndoorUseCase`, `GetJourneyPlanUseCase` |
| Plan legs | `* Leg Planned`, `Leg Details Planned` | `GetDetailedJourneyPlanUseCase`, then the leg type's navigator `planRoute` |
| Start | `Journey started`, leg summaries | `StartJourneyUseCase` gates, then `DefaultJourneyController.startJourney` |
| Move between legs | `Skipping to leg index`, the next navigation file | `DefaultJourneyController.moveToLeg`, or leg completion in `journeyState` |
| Create and run the executor | Navigation file header, `Failed to create navigation executor`, `Started` and `Stopped navigation executor` | `DefaultJourneyController.logExecutorCreation`, `startExecutor`, `stopExecutor`, the navigator's `execute` |
| Journey state | No row. Null states log only to Logcat. | `DefaultJourneyController.observeLegState`, `observeJourneyState` |
| Screen | No SDK row | The app ViewModel that observes the journey state, and its screen |

Separate the root cause from the origin. The root cause is the established defect in this build that produces the bug summary. The origin is why the input was bad in the first place. When the origin is unknown, record it as an open question and do not call it the root cause.

## Write the report

Replace brackets. Delete guidance. Omit Video only when no recording or screenshot was supplied. Write the bug summary and cause last.

### Bug summary

What a person could observe: what they did, the last thing that worked, and the first thing that did not. Attribute anything known only from QA to the reporter. No evidence IDs, log events, or code symbols, so later evidence edits do not rewrite the summary.

### Cause

Four parts, in this order, as prose, with no subheadings. Scenario is the established product setup the events start from. Events are what the product did, in time order, one step a sentence. Contributing factors are established conditions in this build that let that sequence continue. A factor is a fact. Results are the product effect that accounts for the bug summary. Cite evidence IDs for every sentence that is not common knowledge. Stop at what is established. Name the open question when the origin is still unknown.

### Evidence

IDs are `Q` for QA claims, `E` for log rows and attachments, `V` for recordings, `C` for code steps, and `O` for open questions. Cause, QA report, and Gaps cite them.

Give every QA claim a finding, including claims the logs cannot settle. Keep QA's wording and any QA theory attributed to QA. Quote the shortest excerpt that carries the finding.

An E row's source is the file and line for a log row, or the attachment name for a screenshot. Do not copy the evidence into the report. For a missing event, name it, the file, and the level that writes it, and call it unobserved.

A C row's source is the class, function, and line numbers. The commit is in Context. Start from the symbol that writes the decisive line, then the guard that selected the branch. Expected is what the next step needs from this one, read from the source. This session is evidence IDs or unobserved.

## Review

- Every artifact in Context was read, or is marked Not supplied or not reviewed.
- Every sentence in Cause that is not common knowledge cites an ID, and every ID it cites exists.
- Every E and C row is cited at least once.
- The root cause is a defect in this build, and the origin is an open question unless established.

## Do

- Cite the leg's `* Leg Planned` FAILURE and the `Leg Details Planned` failed count when a leg fails at details time.
- Check that the details plan and the start plan each wrote one `* Leg Planned` row per leg.
- Use one `Indoor Planning Completed` for an intra-venue or intra-cluster walk.
- Record a searched-and-absent file as None plus the search.

## Don't

- Don't invent an `API Planning Completed` row, or one summary row per leg, for an intra-venue or intra-cluster walk.
- Don't treat `Leg Details Planned` SUCCESS as every leg planned.
- Don't treat a missing DEBUG start line as `Failed to create navigation executor`.
- Don't treat a missing skip row as a leg that never started.
- Don't paste a log essay. One excerpt when the wording is the finding.
- Don't present QA's explanation as something the log established.
- Don't explain a row this build does not write.
- Don't put evidence IDs, log events, or code symbols in the bug summary.
- Don't call a still-open origin the root cause.
