# From an ETW provider to a decoded record

[Chapter 01 — Windows Architecture and the System Call Path](../../01-windows-architecture-and-the-system-call-path.md)

An ETW provider writes events to a trace session. The session buffers the records for a log file, a real-time consumer, or both. A controller can create a session with `StartTrace` and enable a provider with `EnableTraceEx2`. A real-time consumer opens the named session with `OpenTrace` and processes its records with `ProcessTrace`. The controller and consumer have separate handles. Closing a consumer handle leaves the session running until a controller stops it or its lifetime otherwise ends. [ETW roles and sessions](https://learn.microsoft.com/en-us/windows/win32/etw/about-event-tracing)

### Reading session counters

Olaf Hartong’s ETWtop queries the sessions visible to its caller. Each row describes one session. `NumberOfBuffers` and `FreeBuffers` describe the buffer pool at the instant of the query. `BuffersWritten`, `EventsLost`, and `RealTimeBuffersLost` accumulate over the session’s lifetime. Compare successive readings of the same running session to determine whether loss occurred during the interval of interest. An increase in `EventsLost` counts events. An increase in `RealTimeBuffersLost` counts entire buffers that ETW could not deliver to the real-time consumer. Neither counter identifies the affected provider or event ID. [ETWtop](https://github.com/olafhartong/ETWtop) · [EVENT_TRACE_PROPERTIES](https://learn.microsoft.com/en-us/windows/win32/api/evntrace/ns-evntrace-event_trace_properties)

### Reading a live logger context

Connor McGarr’s WinDbg capture shows two kernel `_WMI_LOGGER_CONTEXT` objects whose `LoggerName` fields contain `DefenderApiLogger` and `DefenderAuditLogger`. Both have `SecurityTrace` set. A reader following the capture can identify the sessions by name and inspect their protection state on that system. Both are AutoLogger sessions, which Windows can start during boot from registry configuration. The configured name tells you what Windows can start. The live context tells you what existed when the debugger stopped the system. [McGarr’s logger-context reading](https://connormcgarr.github.io/securitytrace-etw-ppl/)

### Reading an event delivered to a consumer

Prelude’s ThreatIntelligenceConsumer demonstrates receipt of events from the `Microsoft-Windows-Threat-Intelligence` provider. Adrián Antón’s EtwTiViewer displays that provider’s events as they arrive and can filter the display by event name or field value. A filter can therefore hide a delivered event even when the session reports zero loss. To identify an operation in a capture, record the provider GUID, event ID, and version from the event header, then interpret the payload against the schema for that build. A viewer’s display name is an interpretation of those fields. [ThreatIntelligenceConsumer](https://github.com/preludeorg/ThreatIntelligenceConsumer) · [EtwTiViewer](https://github.com/adanto/EtwTiViewer)

In an `EVENT_RECORD`, `EventHeader.TimeStamp` dates the event using the trace clock. ETW can deliver the buffer later. A time carried in `UserData` has the meaning the provider assigns to that field. To decode the payload, a consumer can obtain its schema with `TdhGetEventInformation` and format its properties with `TdhFormatProperty`. The [Defender engine scan example](../10-access-tokens-integrity-policy-and-platform-protection/defender-engine-scan-events.md) shows how using the wrong event version moves the start of a request identifier. [EVENT_RECORD](https://learn.microsoft.com/en-us/windows/win32/api/evntcons/ns-evntcons-event_record) · [TDH property formatting](https://learn.microsoft.com/en-us/windows/win32/api/tdh/nf-tdh-tdhformatproperty)

For a published capture with a process identity, operation status, and byte count, see [Defender process inspection](../10-access-tokens-integrity-policy-and-platform-protection/defender-process-inspection.md). For a case where one component summarizes earlier events, see [Following an ETW input into an aggregate report](../../field-notes/01-windows-architecture-and-the-system-call-path/etw-aggregated-report.md).
