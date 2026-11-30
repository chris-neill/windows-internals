# Kernel overview

[Chapter 01 — Windows Architecture and the System Call Path](../../01-windows-architecture-and-the-system-call-path.md)

The kernel schedules threads, handles traps and interrupts, and coordinates processors with platform support from the hardware abstraction layer. The kernel and much of the executive share `ntoskrnl.exe`. In a stack trace, use the routine symbol to distinguish a scheduler frame from a Memory Manager or I/O Manager frame.
