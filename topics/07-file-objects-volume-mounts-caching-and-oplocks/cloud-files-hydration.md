# Following a read through Cloud Files hydration

[File Objects, Volume Mounts, Caching, and Oplocks](../../07-file-objects-volume-mounts-caching-and-oplocks.md)

A Cloud Files placeholder can carry a file name, logical size and provider identity before all of its contents are available locally. Suppose an application reads a range that still needs data. The Cloud Files platform can ask the sync provider to fetch those bytes, then use the provider’s transfer to satisfy the pending I/O. An open that only inspects metadata need not fetch that range.

### From the read to the provider

The provider connects to its sync root with `CfConnectSyncRoot` and registers callbacks. For a fetch, the platform invokes the registered `CF_CALLBACK_TYPE_FETCH_DATA` callback. Its two arguments answer different questions. `CF_CALLBACK_INFO` identifies the connection, file and operation. `CF_CALLBACK_PARAMETERS.FetchData` describes the byte range the platform needs. [Callback identity](https://learn.microsoft.com/en-us/windows/win32/api/cfapi/ns-cfapi-cf_callback_info) · [Fetch parameters](https://learn.microsoft.com/en-us/windows/win32/api/cfapi/ns-cfapi-cf_callback_parameters)

| In a provider trace | How to interpret it |
| --- | --- |
| `FileIdentity` and `FileIdentityLength` | Provider-defined bytes stored with the placeholder. The provider can use them to locate its backing content. |
| `ConnectionKey`, `TransferKey`, `RequestKey` | Identify the connection, the placeholder transfer, and the individual operation on that file. Preserve the request key when recording the response. Multiple requests can concern the same file. |
| `RequiredFileOffset`, `RequiredLength` | The range the platform needs. The optional range fields let it suggest additional bytes the provider can fetch. |
| `ProcessInfo` | Information about the triggering process, available when the provider requested process information at connect time. A missing value leaves caller attribution unresolved. |

### Following the bytes back

For a data transfer, the provider calls `CfExecute` with `CF_OPERATION_INFO.Type` set to `CF_OPERATION_TYPE_TRANSFER_DATA`. On a callback response, it carries the connection, transfer and request keys into the operation info. `CF_OPERATION_PARAMETERS.TransferData` supplies the buffer, file offset, length and `CompletionStatus`. The provider can supply the requested bytes in more than one transfer. Match the connection, transfer and request keys, then take the union of the successful transfers’ byte ranges. Suppose a callback requires bytes 0 through 8191. If two successful transfers both cover bytes 0 through 4095, their lengths sum to 8192, but bytes 4096 through 8191 are still unaccounted for in those provider records. [CfExecute](https://learn.microsoft.com/en-us/windows/win32/api/cfapi/nf-cfapi-cfexecute) · [Operation parameters](https://learn.microsoft.com/en-us/windows/win32/api/cfapi/ns-cfapi-cf_operation_parameters)

A transfer may also come from background hydration. To follow a particular application read, retain its file identity, offset, requested length and final I/O status alongside the provider records. The return from `CfExecute` describes the provider’s call into the platform. The original reader receives its own completion. [Cloud Files operation types](https://learn.microsoft.com/en-us/windows/win32/api/cfapi/ne-cfapi-cf_operation_type)

On the kernel side, Cisco Talos identifies `cldflt!CldiStreamCompleteRequest` in its analysis of Cloud Files minifilter version 10.0.26100.8457. That symbol gives a reader with the matching driver a place to examine the lifetime of an internal stream request. A frame there identifies work in the filter; the application’s I/O completion still supplies the outcome of the read. [Talos driver analysis](https://www.talosintelligence.com/vulnerability_reports/TALOS-2026-2426)
