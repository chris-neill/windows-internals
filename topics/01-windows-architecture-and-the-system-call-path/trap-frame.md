# Trap frame

[Chapter 01 — Windows Architecture and the System Call Path](../../01-windows-architecture-and-the-system-call-path.md)

Kernel entry code saves the state needed by that entry path in a `KTRAP_FRAME`. Nested events can leave multiple frames. In a kernel debug session, `.trap <frame-address>` selects the saved context for subsequent register and stack displays. Some entry paths save only a subset of the registers. Treat registers marked unavailable as unknown. [WinDbg trap-frame context](https://learn.microsoft.com/en-us/windows-hardware/drivers/debuggercmds/-trap--display-trap-frame-)[^sym-3]

[^sym-3]: Constructing a context from saved kernel frames — `nt!KeContextFromKframes`, line 427,250 in `ntoskrnl.26200.8737.c`.
