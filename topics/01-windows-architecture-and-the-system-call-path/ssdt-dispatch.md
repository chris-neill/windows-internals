# SSDT dispatch

[Chapter 01 — Windows Architecture and the System Call Path](../../01-windows-architecture-and-the-system-call-path.md)

On x64, SYSCALL transfers control to the configured [kernel](kernel-overview.md) entry point. Entry code establishes the kernel execution environment before the service dispatcher interprets the service number and locates the implementation in a service table. Return code restores user state. Older x86 paths use different instructions and conventions; the dispatch diagram and accompanying listing should be interpreted in that architectural context.[^sym-2]

![From a user stub to a system service](../../img/ssdt-dispatch.svg)

When identifying a service by number, record the build, architecture, and selected service table. The same number can identify different routines on different builds.

[Service entry registers on x86 and x64](../../field-notes/01-windows-architecture-and-the-system-call-path/ssdt-dispatch.md)

[^sym-2]: Service-table registration — `nt!KeAddSystemServiceTable`, line 1,829,886 in `ntoskrnl.26200.8737.c`.
