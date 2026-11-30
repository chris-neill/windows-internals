# Interpreting Defender detection and action records

[Chapter 10 — Access Tokens, Integrity Policy, and Platform Protection](../../10-access-tokens-integrity-policy-and-platform-protection.md)

A Defender investigation can produce records about a signature match, a detection associated with a resource, an action on that resource, and preparation of a report. They answer different questions. The examples embedded in `detect.txt` come from different dates. They illustrate these distinctions, but do not establish an end-to-end sequence for one detection.

For a trace that shows the engine starting or ending a scan, first [identify the scan request](defender-engine-scan-events.md) before looking for a detection associated with the resource.

Consider the March 25, 2024 EICAR test-file example. The exported event-header time is **13:32:11.410 UTC**. The payload's **Detection Time** is **13:32:11.383 UTC**. The 27 ms difference is between detection time as reported by Defender and the event timestamp. The record contains no timestamp for delivery to the collector or completion of remediation. It identifies the detection source as real-time protection, gives a resource path, reports the process name as unknown, and lists the action as not applicable. It supports the conclusion that Defender reported a detection for that resource. Process attribution and quarantine each require further evidence.

| Investigative question | Evidence to use |
| --- | --- |
| Which detection and resource did Defender report? | Retain the detection ID, threat ID, resource path, detection time, and product and intelligence versions. The threat ID identifies the classified threat and can recur across detections. |
| What happened to the resource? | Correlate a corresponding action record and read its action and outcome. In Defender's Operational channel, 1116 records detection, 1117 reports the action taken, and 1118 reports a noncritical action failure. An action of **Allow** has a different consequence from **Quarantine**. |
| Was a report delivered or a user notified? | A report-construction start establishes that preparation began. Delivery, a cloud response, or presentation to a user requires evidence from that later stage. |

The public event IDs above come from the [Defender Antivirus event reference](https://learn.microsoft.com/en-us/defender-endpoint/troubleshoot-microsoft-defender-antivirus). The sample export omits the numeric header event ID, so the displayed EICAR record alone cannot verify that ID.

Provider identity distinguishes different accounts of the same investigation. The kernel routines discussed in the [process-inspection case](defender-process-inspection.md) produce operation telemetry. The EICAR example here comes from Defender's own provider and carries product-level detection fields. Connecting the two would require records from the same investigation and a matching process lifetime, resource and time. These two source examples are separate captures.[^nt-evidence-3]

**What the summary counts.** `DetectionsProcessRecord` increments its processed counter before decoding. Its ordered rules stop at the first match, even when the selected handler returns without counting it. For the public detection example the handler groups by the pair *(threat ID, path)* when default deduplication is enabled. Two records with different detection IDs for the same threat and path can consequently contribute one entry to that handler's total. Other handlers use other keys. A summary count measures this program's grouping policy. To count distinct detection episodes, return to the individual records and correlate their identities and times. See [ETW collection and decoding](../01-windows-architecture-and-the-system-call-path/event-tracing.md) for earlier stages that affect coverage.

*Implementation example:* `telemetry.zip`, `detect.txt` (embedded records, matching, and deduplication) and `detect_h.txt` (consumer interface).

### Following a detection into the user session

A Defender detection record identifies the threat and resource. To investigate whether Windows displayed a notification, follow the matching notification into the affected user session. A call to the WinRT method `ToastNotifier.Show`, if captured for that notification, identifies a request to present it. To establish that a banner appeared, look for a shell-side observation of that banner in the session, such as a contemporaneous screen recording showing its contents. Defender’s notification settings also affect which messages a user receives. [ToastNotifier.Show](https://learn.microsoft.com/en-us/uwp/api/windows.ui.notifications.toastnotifier.show) · [Defender notification settings](https://learn.microsoft.com/en-us/defender-endpoint/configure-notifications-microsoft-defender-antivirus)

Windows Security Center has a separate meaning of *notification*. A client that calls `WscRegisterForChanges` registers a callback for changes that could affect security-provider health. Seeing that callback run gives the client a reason to query health again. It supplies neither a Defender detection ID nor a record of a banner appearing. [Windows Security Center change callback](https://learn.microsoft.com/en-us/windows/win32/api/wscapi/nf-wscapi-wscregisterforchanges)

[^nt-evidence-3]: `ntoskrnl.26200.8737.c`, `nt!PsOpenProcess` (line 1,332,845), `nt!EtwTiLogReadWriteVm` (line 1,602,342).
