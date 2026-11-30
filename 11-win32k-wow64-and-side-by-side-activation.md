# Win32k, WOW64, and Side-by-Side Activation

[Contents](README.md)

A Windows application depends on both an execution environment and a binding environment. A GUI thread acquires windowing state as it begins using GUI services. WOW64 supports a 32-bit application on a 64-bit installation. An activation context determines how certain application dependencies and names resolve.

<a id="tracing-a-component-load"></a>

### Following a 32-bit GUI application

When a 32-bit application on x64 Windows loads a versioned component, the loading thread’s activation context matters. Select the 32-bit application context and match the dependency in the manifest to the activation context in force at the load. In a parsed `sxstrace` log, follow the manifest dependency through resolution to the selected assembly. To find the DLL path actually mapped, read `FileName` in the kernel ETW `Image/Load` record for that PID and load time. [Microsoft Learn on sxstrace](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sxstrace) A later snapshot taken after the thread restored its previous context may show a different binding environment.

If that application thread enters `nt!PsConvertToGuiThread` on its first GUI service call, inspect the status when the routine returns on that thread. A stack captured inside the routine shows conversion in progress. The [GUI thread topic](topics/11-win32k-wow64-and-side-by-side-activation/gui-thread.md) identifies the thread state available in a later dump.[^nt-evidence-1]

## In this chapter

<a id="subsystem"></a>

- [Subsystem](topics/11-win32k-wow64-and-side-by-side-activation/subsystem.md)

<a id="window-subsystem"></a>

- [Window subsystem](topics/11-win32k-wow64-and-side-by-side-activation/window-subsystem.md)

<a id="win32k-initialization"></a>

- [Win32k initialization](topics/11-win32k-wow64-and-side-by-side-activation/win32k-initialization.md)

<a id="win32k-interfaces"></a>

- [Win32k interfaces](topics/11-win32k-wow64-and-side-by-side-activation/win32k-interfaces.md)

<a id="win32k-callouts"></a>

- [Win32k callouts](topics/11-win32k-wow64-and-side-by-side-activation/win32k-callouts.md)

<a id="gui-thread"></a>

- [GUI thread](topics/11-win32k-wow64-and-side-by-side-activation/gui-thread.md)

<a id="wow64"></a>

- [WOW64](topics/11-win32k-wow64-and-side-by-side-activation/wow64.md)

<a id="sxs-assembly"></a>

- [SxS assembly](topics/11-win32k-wow64-and-side-by-side-activation/sxs-assembly.md)

<a id="manifest"></a>

- [Manifest](topics/11-win32k-wow64-and-side-by-side-activation/manifest.md)

<a id="activation-context"></a>

- [Activation context](topics/11-win32k-wow64-and-side-by-side-activation/activation-context.md)

<a id="com-activation-and-class-factories"></a>

- [COM activation and class factories](topics/11-win32k-wow64-and-side-by-side-activation/com-activation-and-class-factories.md)

[Field notes and listings](field-notes/11-win32k-wow64-and-side-by-side-activation.md)

[^nt-evidence-1]: `ntoskrnl.26200.8737.c`, `nt!KiConvertToGuiThread` (line 1,051,178), `nt!PsConvertToGuiThread` (line 1,866,843).
