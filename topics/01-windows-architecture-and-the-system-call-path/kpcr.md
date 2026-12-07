# KPCR

[Chapter 01 — Windows Architecture and the System Call Path](../../01-windows-architecture-and-the-system-call-path.md)

The [kernel](kernel-overview.md) processor control region (KPCR) provides access to processor-local state. On x86 and x64 it contains the KPRCB, whose CurrentThread identifies the thread running on that logical processor. In a multiprocessor dump, select the logical processor whose state you want to inspect and follow its `KPRCB.CurrentThread` to the running thread’s stack. This identifies the thread at capture time. To identify the thread that ran earlier, use a trace record from that time. The corresponding field on another processor describes a different execution context. The private layouts depend on architecture and build.[^source-3]

For systems with processor groups, distinguish the processor index from the group-relative processor number. On Windows 11 build 26200.8737, `KeGetProcessorNumberFromIndex` writes the group and group-relative number to the caller’s `PROCESSOR_NUMBER`. Check the return status before using those fields. In build 26300.10075, index zero maps directly to group zero, processor zero. For other indices the routine checks the index limit and the mapping entry. On failure it returns `STATUS_INVALID_PARAMETER` without writing the output.[^nt-evidence-5]

On Windows ARM64, establish the execution mode of the captured register context before following `x18`. Windows reserves it as the platform register. In kernel mode it points to the current processor’s KPCR; in user mode it points to the current thread’s [TEB](../03-process-and-thread-lifecycles-images-and-notifications/teb.md). An exception can leave both a current kernel context and a saved user context available to the debugger. Decode the register from the context you selected. [McGarr’s ARM64 register discussion](https://connormcgarr.github.io/arm64-windows-internals-basics/) · [ARM64 interrupt entry](../04-interrupts-deferred-execution-and-synchronization/arm64-interrupt-dispatch.md)

[^source-3]: Geoff Chappell, *KPRCB*.

[^nt-evidence-5]: `ntoskrnl.26200.8737.c`, `nt!KeGetProcessorNumberFromIndex` (line 342,879). See also `ntoskrnl.exe.26300.10075.c`, `nt!KeGetProcessorNumberFromIndex` (lines 67,450–67,471).
