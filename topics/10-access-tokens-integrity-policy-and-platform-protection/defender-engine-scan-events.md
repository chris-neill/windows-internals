# Following a Defender engine scan request

[Chapter 10 — Access Tokens, Integrity Policy, and Platform Protection](../../10-access-tokens-integrity-policy-and-platform-protection.md)

A stream scan has an identity of its own. In Dobin Rutishauser’s published capture, the ETW provider is `Microsoft-Antimalware-Engine` ({0A002690-3839-4E3A-B3B6-96D8DF868D99}). For its version 1 stream-scan records, event ID 5 marks the start and event ID 6 marks the end. The payload field named `Id` identifies the request. [Published capture and event schemas](https://blog.deeb.ch/posts/defender-am-events/)

| Order in the excerpt | Event ID and version | Payload `Id` |
| --- | --- | --- |
| First stream-scan end | 6, version 1 | 1793979201 |
| Next stream-scan start | 5, version 1 | 1793979202 |
| Next stream-scan end | 6, version 1 | 1793979202 |

All three rows display the same millisecond. Only the last two bracket the same request. Between them, the capture also shows a behavior-monitor notification ending with `MatchedThreatsNumber=0`. That count belongs to the notification, which has its own sequence field (`AttrSeq`). The stream-scan end record carries no verdict. To establish what Defender reported about a resource, follow the [detection and action records](defender-telemetry.md).

Keep the provider and event version with the numeric ID when decoding another trace. Rutishauser’s manifest analysis found that IDs 30–33 recur across versions with different task assignments. The article identifies the analyzed engine DLL by hash and labels the detailed reverse engineering as AI-generated. The rows above come from its displayed capture.

Event ID 1 illustrates the effect on decoding. In version 1 of the scan-request start event, the payload begins with the 16-byte request ID. Version 2 puts a pointer-sized `EngineId` before it. From that field order, a decoder applying the version 1 layout to a version 2 record would read the pointer as the first bytes of the request ID and could associate the scan with the wrong request. [Scan-request schemas](https://blog.deeb.ch/posts/defender-details/#scanrequest)
