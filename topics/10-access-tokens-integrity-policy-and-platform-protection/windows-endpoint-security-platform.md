# How WESP applies an endpoint security rule

[Chapter 10 — Access Tokens, Integrity Policy, and Platform Protection](../../10-access-tokens-integrity-policy-and-platform-protection.md)

The Windows endpoint security platform (WESP) lets a security product install rules from user mode. Windows supplies the driver that receives the kernel callback and applies the rule. Consider a rule that restricts access to a process. When a program opens a handle to that process, the Object Manager gives the driver an opportunity to reduce the requested access before the handle is granted. The callback applies the installed rule without waiting for the security service to return a verdict. If the service decides how to respond only after receiving an asynchronous notification, Windows may already have granted the handle. [Microsoft’s platform overview](https://learn.microsoft.com/en-us/windows/win32/wesp/windows-endpoint-security-platform-portal) · [Object Manager callbacks](../02-the-object-manager-namespaces-and-handles/object-type-callback.md)

### From a rule to a kernel callback

DbgMan traced both ends of a rule update. In the binaries examined, the client calls `EspUpdateRules`. The client library, `espclient.dll`, compiles the filter into a binary decision diagram. Each test has two branches, and its result selects the next test or ends the evaluation. The library sends the compiled update over the Filter Manager communication port `\EspFilterPort`. When the monitored operation occurs, `FilterBdd::evaluate` in `wesp.sys` walks the diagram using properties of that operation. The caller waits for this evaluation to finish. The evaluator looks up each property when a test first needs it and caches the value so later tests can reuse it. DbgMan’s analysis gives no timing measurements for the work this adds to the caller’s request. [DbgMan, *WESP: MS’s New Way to Build EDRs*](https://0xdbgman.github.io/posts/wesp-ms-new-way-to-build-edrs/)

The process-creation case has two callers at different times. The security service installs the rule. Later, a program asks Windows to create a process, and the kernel evaluates the installed rule while that request is outstanding.

```mermaid
sequenceDiagram
    participant S as Security service
    participant W as wesp.sys
    participant K as Process Manager
    participant C as Calling program
    S->>W: Install compiled rule through espclient.dll
    C->>K: Request process creation
    K->>W: Invoke process creation callback
    alt Rule returns a blocking verdict
        W->>K: Set CreationStatus to failure and return
        K-->>C: Return failure
    else No blocking verdict from WESP
        W-->>K: Return with CreationStatus unchanged
        K->>K: Continue processing the request
    end
```

In the [annotated IDA view of the process callback](https://0xdbgman.github.io/assets/img/wesp/da69dac8-f070-44b1-815f-480dff693d3f.png), follow the verdict lookup to the store into `CreationStatus`. The diagram reconstructs that branch from the published code analysis. It does not depict a recorded process launch.

| Operation | Where the rule takes effect in the examined driver |
| --- | --- |
| Process creation | The process-notify callback can set `PS_CREATE_NOTIFY_INFO.CreationStatus` to a failure status. The creator sees the process creation fail. |
| Creation or duplication of a process handle | An Object Manager pre-operation callback can remove rights from the desired access mask. The caller can receive a valid handle with fewer rights. |
| File open | On build 26300.10075, `EspFltPreCreate` reads `Data->Iopb->TargetFileObject`. On the branch that calls `EspFsFilePreCreate`, its result can supply the status used to complete the request before the file system opens the file.[^file-create] |
| Image load | The image notification gives the driver a point to observe the mapping. That callback has no return value through which a rule could refuse the load. |

These examples describe the implementation DbgMan examined. For a particular client and Windows build, `EspGetEventCapabilities` reports which actions the platform supports for an event type. [Implementation analysis](https://0xdbgman.github.io/posts/wesp-ms-new-way-to-build-edrs/) · [WESP event capabilities](https://learn.microsoft.com/en-us/windows/win32/wesp/wesp-api-overview)

### Reading a WESP notification

A pre-operation notification records a rule match while Windows is handling the request. To establish how the operation ended, look for a completion notification where the event supports one and the rule requested it. WESP can capture selected properties when the event occurs. Querying them later can fail if the underlying process or file object has already gone away. The client queue can also drop new notifications when it fills. A gap in that queue therefore leaves open whether Windows saw the operation. [WESP rules, event objects, and queues](https://learn.microsoft.com/en-us/windows/win32/wesp/wesp-api-overview)

In DbgMan’s analysis, the client receives rule notifications through Filter Manager. The driver also registers the ETW provider `Microsoft.Windows.WESP.Driver`. An ETW session listing that provider identifies a source of driver diagnostics. To attribute a particular decision to a security product, look for the matching client rule and operation outcome. Defender Antivirus reports its own detections and actions in its [Operational channel](defender-telemetry.md). [DbgMan’s driver and client analysis](https://0xdbgman.github.io/posts/wesp-ms-new-way-to-build-edrs/)

**TODO:** Add a public WESP capture showing the matched rule, the operation it applied to, and the caller-visible result for the same request.

For registry activity during startup, the [ELAM discussion](elam.md#wesp-during-early-boot) follows the early driver’s registrations and the runtime registry callback’s conditional wait.

[^file-create]: `wesp.sys.26300.10075.c`, `EspFltPreCreate`, lines 932,497–932,510 and 932,566–932,599. A stack reaching `EspFsFilePreCreate` places the create on the file-processing branch. Entry to the outer callback alone leaves the branch and verdict unresolved.
