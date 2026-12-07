# GUI thread

[Chapter 11 — Win32k, WOW64, and Side-by-Side Activation](../../11-win32k-wow64-and-side-by-side-activation.md)

A thread can begin life without GUI-specific state. Its first service call that requires [Win32k](window-subsystem.md) support can trigger conversion to a GUI thread and allocation of the associated windowing structures. In a dump, distinguish the ordinary executive thread object from this additional state before interpreting a GUI-related pointer.[^sym-4]

In the x64 export for build 26200.8737, `KiConvertToGuiThread` calls `PsConvertToGuiThread`, which evaluates process policy and can invoke distinct Win32 callouts during conversion. To see how a particular attempt ended, capture the status returned by `nt!PsConvertToGuiThread` on the calling thread. The routine can return early, for example when process policy prohibits Win32k calls. In a later dump, inspect the Win32 thread pointer that `nt!PsGetThreadWin32Thread` reads for that same thread. A non-NULL pointer shows the thread had associated Win32 state at capture time. It cannot date the conversion.[^nt-evidence-1]

David Probert’s *Win32K.sys* shows how that first call worked on an earlier x86 kernel. Conversion allocated a suitable kernel stack, switched the thread’s service table and invoked callouts to initialize Win32 state. A second call to the same GUI API on that thread could dispatch directly using the state the first call had set up.[^source-2]

[^sym-4]: Retrieving GUI thread state from NT — `nt!PsGetThreadWin32Thread`, line 491,528 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!PsGetThreadWin32Thread` (lines 510,910–510,913).

[^nt-evidence-1]: `ntoskrnl.26200.8737.c`, `nt!KiConvertToGuiThread` (line 1,051,178), `nt!PsConvertToGuiThread` (line 1,866,843).

[^source-2]: David Probert, *Win32K.sys*, “Convertion to GUI Thread” and “GUI Initialization”.
