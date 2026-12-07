# Process

[Chapter 03 — Process and Thread Lifecycles, Images, and Notifications](../../03-process-and-thread-lifecycles-images-and-notifications.md)

A process supplies the resources within which [threads](thread.md) execute. Its virtual address [space](../05-virtual-address-spaces-paging-and-memory-allocation/virtual-address-space.md) contains executable images and private allocations, its handle table refers to [executive](../01-windows-architecture-and-the-system-call-path/executive.md) objects, and its primary [token](../10-access-tokens-integrity-policy-and-platform-protection/token.md) supplies the default security context. An [image](image-file-format.md) filename consequently identifies only one ingredient of a process. Several live processes can execute the same image with different resources and identities.[^sym-2]

Dobin Rutishauser’s Defender capture includes a process start key as well as a PID. In build 26200.8737 the process start-key accessor and the Threat Intelligence identity formatter construct the key from corresponding process and system state. Compare start keys where both records provide them. Across exports that omit them, use creation time and capture scope to guard against PID reuse.[^nt-evidence-6]

![Resources reached from a process](../../img/process.svg)

![Process types and service dispatch](../../img/process-types.svg)

Even an apparently simple process flag can move between representations. In Windows Server 2003 SP1, three properties previously kept as individual Boolean members were packed into a flags word in KPROCESS. Reusing an earlier byte offset would read unrelated data, and reading an entire flags word as a Boolean would combine several properties. For comparisons across dumps, first identify the named property in each target's type information and compare its decoded value.[^source-3]

In a kernel debug session, `!process 0 0` lists process summaries. Use the selected EPROCESS with `!process <EPROCESS> 7` to inspect its threads and stacks where captured. The process summary locates the owner. The individual thread, its wait state and its stack identify what was executing or blocked. [WinDbg process display](https://learn.microsoft.com/en-us/windows-hardware/drivers/debuggercmds/-process)

When correlating a process across time, record its PID and creation time or trace process key. An EPROCESS address identifies the object in a dump, but both PIDs and object addresses can be reused after the original process and object are gone.

[^sym-2]: Implementation entry point — `nt!PsGetProcessId`, line 496,667 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!PsGetProcessId` (lines 516,140–516,143).

[^nt-evidence-6]: `ntoskrnl.26200.8737.c`, `nt!PsGetProcessStartKey` (line 525,595), `nt!EtwpTiFillProcessIdentity` (line 125,749). See also `ntoskrnl.exe.26300.10075.c`, `nt!PsGetProcessStartKey` (lines 542,475–542,478), `nt!EtwpTiFillProcessIdentity` (lines 205,245–205,264).

[^source-3]: Geoff Chappell, *ProcessFlags in KPROCESS*.
