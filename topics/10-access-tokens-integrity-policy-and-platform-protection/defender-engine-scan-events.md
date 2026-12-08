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

### Following a file-scan message through Filter Manager

On build 26300.10075, one path through `WdFilter!MpDoScanFile` sends a message to a connected user-mode client. WdFilter supplies the message buffer, space for a reply, a reply-length pointer, and an optional timeout. Filter Manager matches the send to a receive and can wait again for the client’s reply. A stack in `FltSendMessage` identifies the transport call. To tell which wait is outstanding, locate the instruction within the routine.[^scan-port]

```mermaid
sequenceDiagram
    participant W as WdFilter
    participant F as Filter Manager
    participant U as User-mode port client
    W->>F: Send scan message and request a reply
    alt Delivery wait expires
        F-->>W: STATUS_TIMEOUT
    else Receive available
        F-->>U: Deliver message to waiting receive
        alt Client replies in time
            U->>F: Reply to this message
            F-->>W: Return status and reply length
        else Reply wait expires
            F-->>W: STATUS_TIMEOUT
        end
    end
```

The diagram follows the reply and timeout branches in the decompilation. A timeout can occur before delivery or after delivery while the client prepares a reply. WdFilter tests for `STATUS_TIMEOUT` (258) separately because that value passes the signed NTSTATUS success test. On the reply path it also checks the returned length before interpreting the buffer. The transport status alone cannot supply a scan verdict. To associate the exchange with a particular engine event above, the capture must link the port request to the engine’s scan identifier.[^scan-port]

[^scan-port]: `WdFilter.sys.26300.10075.c`, `MpDoScanFile`, lines 28,854–28,889. `fltMgr.sys.26300.10075.c`, `FltSendMessage`, lines 15,404–15,411, 15,512–15,540, and 15,585–15,680.
