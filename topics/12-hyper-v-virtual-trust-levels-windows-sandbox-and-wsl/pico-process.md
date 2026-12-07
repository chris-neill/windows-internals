# Pico process

[Chapter 12 — Hyper-V, Virtual Trust Levels, Windows Sandbox, and WSL](../../12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl.md)

A pico [process](../03-process-and-thread-lifecycles-images-and-notifications/process.md) has a minimal native process environment and relies on a registered provider to supply the operating-system personality expected by its threads. A system call or exception can therefore follow a provider-specific path. Inferring conventional Win32 loader or [subsystem](../11-win32k-wow64-and-side-by-side-activation/subsystem.md) state from the presence of a process object would miss this design.

The kernel supplies process machinery and a provider interface. `PspCreatePicoProcess` uses `PsCreateMinimalProcess`; `PsRegisterPicoProvider` records provider routines; a separate system-call dispatch path invokes provider code indirectly. This explains where an NT process object enters the WSL 1 account. WSL 2 Linux syscall dispatch takes place in the guest kernel.[^nt-evidence-3]

| Process type | User-mode environment | Kernel-side services |
| --- | --- | --- |
| Conventional NT process | PEB, TEB, loader, and image | NT system services |
| Minimal process | Reduced or absent conventional environment | Native process infrastructure |
| Pico process | Provider-defined environment | Registered pico provider |

Identify the target build and provider before interpreting a minimal process's user state. The absence of an ordinary Windows PEB or Win32 loader list can be consistent with this process model. It does not by itself demonstrate dump corruption.

[^nt-evidence-3]: `ntoskrnl.26200.8737.c`, `nt!PspCreatePicoProcess` (line 1,164,163), `nt!PsRegisterPicoProvider` (line 1,164,122), `nt!PsPicoSystemCallDispatch` (line 1,826,301). See also `ntoskrnl.exe.26300.10075.c`, `nt!PsPicoSystemCallDispatch` (lines 1,865,803–1,865,813).
