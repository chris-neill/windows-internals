# System call

[Chapter 01 — Windows Architecture and the System Call Path](../../01-windows-architecture-and-the-system-call-path.md)

A native service stub selects a service number and enters the kernel using the calling architecture's convention. The dispatcher recovers the arguments and invokes the service. GUI services dispatch into the windowing subsystem.

For the x64 entry instructions, start at `nt!KiSystemCall64` or its shadow entry, `nt!KiSystemCall64Shadow`, in disassembly with matching symbols. The older export, `ntoskrnl.26200.8737.c`, declares these labels at lines 15,995 and 28,975. The [KVA shadow entry path](kernel-va-shadow.md) explains why the first instructions must be mapped before the processor switches page tables.

Correlate entry and return by thread. When a service blocks, the thread's kernel stack can retain the service path across a scheduling gap. CPU time inside the service and elapsed time between its entry and return can therefore differ substantially.
