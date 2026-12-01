# From an ETW provider to a decoded record

[Chapter 01 — Windows Architecture and the System Call Path](../../01-windows-architecture-and-the-system-call-path.md)

Event Tracing for Windows (ETW) separates the component that emits an event from the session that buffers it and the consumer that interprets it. The collector in `defendetw.txt` performs two roles in one process. As controller, it calls `StartTrace` to create a named real-time session and `EnableTraceEx2` to select providers. As consumer, it opens that session with `OpenTrace` and calls `ProcessTrace`, which delivers an `EVENT_RECORD` to its callback. The two handles have separate lifetimes. Closing the consumer handle ends consumption. Stopping the session through `ControlTrace` ends collection and returns session statistics. [ETW roles and sessions](https://learn.microsoft.com/en-us/windows/win32/etw/about-event-tracing)

On the provider side of the Defender case, the kernel supplies the event descriptor and payload to ETW. The collector receives the resulting record and interprets it using metadata. In particular, the kernel's open-process audit descriptor and the collector's sequential export ID occupy different namespaces. An export can contain several instances of one provider event ID.[^nt-evidence-4]

**Event time and delivery time.** The sample selects the system-time clock and formats the event-header timestamp in UTC to milliseconds. ETW buffers records before delivering them, so callback arrival time can be later. A provider can also include a time field in the payload for the operation it describes. Keep all three meanings separate when comparing events across components. The Defender example in [chapter 10](../10-access-tokens-integrity-policy-and-platform-protection/defender-telemetry.md) contains two of these times.

**Decoding the payload.** The record header identifies the provider and carries the event descriptor. In `etwformat.txt`, `TdhGetEventInformation` supplies the event schema. The decoder walks its properties and advances through `UserData` by the number of bytes consumed by `TdhFormatProperty`. An earlier integer field may give the count or byte length of a later field. For pointer-sized data, the sample prefers the event's 32-bit or 64-bit header flag. When neither is present it assumes the decoder's own pointer width, an assumption worth recording in a cross-architecture capture. [TDH property formatting](https://learn.microsoft.com/en-us/windows/win32/api/tdh/nf-tdh-tdhformatproperty)

The collector's text export is a projection of the record. It retains selected names, formatted values, the provider GUID, and a nonzero activity ID when available. It omits the numeric event ID and version and the header's PID and TID from its metadata list. The decoder also flattens nested structures. Its ordered list can hold two properties with the same name, but exporting them as duplicate object keys can cause a downstream parser to discard one. For a trace meant to be reexamined, preserve the original records and their schema identity alongside formatted output.

The private `Microsoft-Antimalware-Engine` provider illustrates why a decoder needs the event version. In its manifest, event 1 starts a scan request. Version 1 begins with the 16-byte request ID. Version 2 places a pointer-sized `EngineId` before that ID. A decoder using the older layout would start the request ID at the wrong byte and could miscorrelate the scan. The resource count and first resource path describe the request. A detection or remediation outcome requires its own record. The manifest establishes the field order and types. Interpretations of internal scan-source values come from analysis of a particular engine binary. [Defender engine event schemas and analysis](https://blog.deeb.ch/posts/defender-details/#scanrequest)

**Loss and filtering.** At shutdown the collector prints `EventsLost` and `RealTimeBuffersLost`. The former counts lost events and the latter counts buffers lost en route to the real-time consumer. Neither counter measures records discarded by the application. This callback skips WPP trace messages, and a TDH metadata failure can yield an empty decoded record. A zero session-loss count and an incomplete application report can therefore coexist. [ETW session statistics](https://learn.microsoft.com/en-us/windows/win32/api/evntrace/ns-evntrace-event_trace_properties)

*Implementation example:* `telemetry.zip`, `defendetw.txt` (controller and consumer), `etwformat.txt` and `etwformat_h.txt` (decoder and property representation).

[Following an ETW input into an aggregate report](../../field-notes/01-windows-architecture-and-the-system-call-path/etw-aggregated-report.md)

### Reading a live logger context

Connor McGarr’s WinDbg capture shows the `SecurityTrace` flag set on two live `_WMI_LOGGER_CONTEXT` objects. Their `LoggerName` fields identify `DefenderApiLogger` and `DefenderAuditLogger`. Both were AutoLogger sessions: the kernel could start them during boot from registry configuration. Looking for a `StartTrace` call in a Defender process would miss that startup path.

The AutoLogger registry entry describes the configured session. The logger context shows which session existed and which flags it held when inspected. To establish that a particular provider event reached the recording, inspect the event record for its provider and event ID. Neither the logger name nor the security flag identifies an individual event. [McGarr’s logger-context reading](https://connormcgarr.github.io/securitytrace-etw-ppl/)

[^nt-evidence-4]: `ntoskrnl.26200.8737.c`, `nt!PsOpenProcess` (line 1,332,845), `nt!EtwTiLogReadWriteVm` (line 1,602,342).
