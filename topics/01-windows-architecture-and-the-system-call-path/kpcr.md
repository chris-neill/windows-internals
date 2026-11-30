# KPCR

[Chapter 01 — Windows Architecture and the System Call Path](../../01-windows-architecture-and-the-system-call-path.md)

The [kernel](kernel-overview.md) processor control region (KPCR) provides access to processor-local state. On x86 and x64 it contains the KPRCB, whose CurrentThread identifies the thread running on that logical processor. In a multiprocessor dump, select the logical processor whose state you want to inspect and follow its `KPRCB.CurrentThread` to the running thread’s stack. This identifies the thread at capture time. To identify the thread that ran earlier, use a trace record from that time. The corresponding field on another processor describes a different execution context. The private layouts depend on architecture and build.[^source-3]

For systems with processor groups, distinguish the processor index from the group-relative processor number. On Windows 11 build 26200.8737, `KeGetProcessorNumberFromIndex` writes the group and group-relative number to the caller’s `PROCESSOR_NUMBER`. Preserve both when correlating per-processor samples.[^nt-evidence-5]

[^source-3]: Geoff Chappell, *KPRCB*.

[^nt-evidence-5]: `ntoskrnl.26200.8737.c`, `nt!KeGetProcessorNumberFromIndex` (line 342,879).
