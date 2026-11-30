# Following an ETW input into an aggregate report

[Field notes — Windows Architecture and the System Call Path](../01-windows-architecture-and-the-system-call-path.md)

Xusheng Li traced a launch of `codex.exe` from a process summary into a Windows diagnostic report. Three readings give different meanings to numbers that might otherwise be read as process counts.

| Where Li observed it | Reading | Interpretation |
| --- | --- | --- |
| `KernelProcess` provider, `AppStateChangeSummary` | `LaunchCount=1`, `TerminateCount=0` | The input event summarized activity for the running process. |
| Saved `MissionControlAggregator` state | CLI slot 2 held the value 2 | The aggregator had recorded a match in the slot assigned to Codex. |
| `Microsoft.Windows.MissionControlAggregator`, `Segments.SubCohorts` | `CliAgentSubCohorts=4`, `FlushedFromSave=true` | Bit 2 was set in the emitted category mask. The value 4 does not count four launches. |

Li advanced the reporting window for this test so he could capture the output. Its event timestamp dates emission of the summary. Use the process-side record for activity within the window. [Published capture and experiment](https://xusheng.dev/posts/windows-coding-agent-telemetry/)
