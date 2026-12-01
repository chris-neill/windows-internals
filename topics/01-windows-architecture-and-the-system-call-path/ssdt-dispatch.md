# SSDT dispatch

[Chapter 01 — Windows Architecture and the System Call Path](../../01-windows-architecture-and-the-system-call-path.md)

On x64, SYSCALL transfers control to the configured [kernel](kernel-overview.md) entry point. Entry code establishes the kernel execution environment before the service dispatcher interprets the service number and locates the implementation in a service table. Return code restores user state. Older x86 paths use different instructions and conventions; the dispatch diagram and accompanying listing should be interpreted in that architectural context.[^sym-2]

![From a user stub to a system service](../../img/ssdt-dispatch.svg)

When identifying a service by number, record the build, architecture, and selected service table. The same number can identify different routines on different builds.

### Which service table did this x86 thread use?

On the historical 32-bit Windows builds discussed here, start with the thread issuing the call. Its `ETHREAD` contains the kernel thread structure in `Tcb`. The `Tcb.ServiceTable` pointer identifies the service descriptors used by that thread. The service number selects a descriptor and an entry in its dispatch table. Two threads can therefore issue the same service number on the same build and reach different handlers if their descriptors lead to different entries. Windows itself had a reason to change this pointer during [conversion to a GUI thread](../11-win32k-wow64-and-side-by-side-activation/gui-thread.md).

Kimmo Kasslin’s 2006 analysis of Mailbot describes selected system services reaching modified handlers through an alternate table assigned to the calling thread. To examine such a call in a dump, resolve the issuing thread’s service-table pointer using symbols for that x86 build. Follow the descriptor for the service and compare the resulting handler address with the expected entry for that service. Inspecting the global table alone leaves out the pointer that selected the table for this call. [Kasslin, *Kernel Malware: The Attack from Within*, p. 12](https://archive.f-secure.com/weblog/archives/kasslin_AVAR2006_KernelMalware_paper.pdf#page=12)

BlackEnergy 2 illustrates when that thread-specific state could be established. In *Malware Analyst’s Cookbook*, the authors describe a thread-creation callback that applied an alternate table to threads starting after the rootkit loaded. On a creation notification, the executing thread is the creator. The callback’s `ThreadId` identifies the new thread whose dispatch state matters here. A callback registration in a dump identifies a place to investigate; the new thread’s service-table pointer supplies the evidence for which table it held at capture time. [Thread notification arguments](../03-process-and-thread-lifecycles-images-and-notifications/thread-callback.md) · [*Malware Analyst’s Cookbook*, chapter 17](https://repo.zenk-security.com/Virus-Infections-Detections-Preventions/Malware%20Analyst%27s%20Cookbook.pdf#page=689)

[Service entry registers on x86 and x64](../../field-notes/01-windows-architecture-and-the-system-call-path/ssdt-dispatch.md)

[^sym-2]: Service-table registration — `nt!KeAddSystemServiceTable`, line 1,829,886 in `ntoskrnl.26200.8737.c`.
