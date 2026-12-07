# WOW64

[Chapter 11 — Win32k, WOW64, and Side-by-Side Activation](../../11-win32k-wow64-and-side-by-side-activation.md)

WOW64 lets a 32-bit application use a 32-bit user-mode environment on a 64-bit Windows installation. At the service boundary, arguments whose layout depends on pointer width may require translation. Filesystem and registry views also affect what the application sees. For a registry discrepancy, [identify the selected view and check eligibility for per-user virtualization](../08-the-configuration-manager-registry-hives-and-key-objects/registry-views-and-virtualization.md). In a debugger, establish the active machine context before interpreting registers, a stack frame, or a pointer-sized field.[^sym-5]

The process machine type matters on exception paths as well as at normal service entry. `KiDispatchException` consults `PsWow64GetProcessMachine` when preparing some contexts. This supplies kernel-side evidence for selecting the machine view of a captured exception. User-mode thunking and the loader's assembly or COM binding decisions require evidence from the relevant runtime.[^nt-evidence-3]

**Pseudocode** · `nt!PsWow64GetProcessMachine`, `ntoskrnl.26200.8737.c`, lines 1,503,984–1,503,992

```text
if process has WOW64 state:
    machine = process machine field
    if machine != 0:
        return machine
return 0x8664    // AMD64 fallback in this x64 build
```

When a 32-bit application requests a DLL, inspect its 32-bit stack at the load to find the caller. If the dependency uses side-by-side binding, consult the [activation context](activation-context.md) in force on that thread and the resolved assembly identity in a parsed `sxstrace` log. The image-load record gives the path Windows actually mapped.

[A WOW64 return sequence on x64](../../field-notes/11-win32k-wow64-and-side-by-side-activation/wow64.md)

[^sym-5]: Retrieving the process’s WOW64 state from NT — `nt!PsGetProcessWow64Process`, line 477,560 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!PsGetProcessWow64Process` (lines 492,998–493,006).

[^nt-evidence-3]: `ntoskrnl.26200.8737.c`, `nt!PsWow64GetProcessMachine` (line 1,503,979), `nt!KiDispatchException` (line 429,037). See also `ntoskrnl.exe.26300.10075.c`, `nt!PsWow64GetProcessMachine` (lines 1,497,286–1,497,300).
