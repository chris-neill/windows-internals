# Native API

[Chapter 01 — Windows Architecture and the System Call Path](../../01-windows-architecture-and-the-system-call-path.md)

Ntdll supplies the user-mode interface to native system [services](executive.md) as well as substantial user-mode runtime and loader code. An Nt entry point that represents a system service prepares the architecture-specific transition. A routine such as a loader helper may instead perform most of its work before it reaches any such entry point.[^sym-1]

Record the resolved Ntdll export and the return status before a Win32 wrapper translates it. The native NTSTATUS and the caller-visible result can describe the same failure in different error vocabularies. [The TEB status-conversion example](../03-process-and-thread-lifecycles-images-and-notifications/teb.md) shows where Ntdll can preserve the incoming status on the calling thread.

[^sym-1]: System-information service — `nt!NtQuerySystemInformation`, line 1,884,303 in `ntoskrnl.26200.8737.c`.
