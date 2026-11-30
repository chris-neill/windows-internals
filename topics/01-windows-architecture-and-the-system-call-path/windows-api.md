# Windows API

[Chapter 01 — Windows Architecture and the System Call Path](../../01-windows-architecture-and-the-system-call-path.md)

Windows API entry points reside in DLLs such as Kernel32, Advapi32, User32, and Gdi32. Some routines finish in the caller, some contact a server, and others invoke kernel services. Even a call into Ntdll can complete in user mode.

[Calling conventions in 32-bit traces](../../field-notes/01-windows-architecture-and-the-system-call-path/windows-api.md)
