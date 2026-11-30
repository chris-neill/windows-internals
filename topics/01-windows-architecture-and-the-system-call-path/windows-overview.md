# Windows overview

[Chapter 01 — Windows Architecture and the System Call Path](../../01-windows-architecture-and-the-system-call-path.md)

On x86 and x64, applications normally execute at privilege level 3. A system call transfers the calling thread to privilege level 0, where the kernel and kernel-mode drivers execute. At a breakpoint inside a service, the thread may therefore have both user and kernel frames.

![Windows execution layers](../../img/architecture.svg)

![How executive services share kernel facilities](../../img/architecture2.svg)

![Windows application platforms](../../img/platform-landscape.svg)

To identify the caller, examine the user-side frames at the transition. The same kernel service can handle requests from an application, a service host, or a subsystem server.
