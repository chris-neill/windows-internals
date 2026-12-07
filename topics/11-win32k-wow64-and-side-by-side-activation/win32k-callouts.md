# Win32k callouts

[Chapter 11 — Win32k, WOW64, and Side-by-Side Activation](../../11-win32k-wow64-and-side-by-side-activation.md)

The [process](../03-process-and-thread-lifecycles-images-and-notifications/process.md) subsystem uses registered callouts to invoke Win32k where a general kernel operation requires GUI-specific work. Process and [thread](../03-process-and-thread-lifecycles-images-and-notifications/thread.md) teardown may release windowing resources, a [job](../03-process-and-thread-lifecycles-images-and-notifications/job.md) operation may enforce UI limits, and a batch flush may submit pending GDI work. A callout thus explains why a windowing module can appear on a stack that began with an executive operation.

The two callback directions leave different evidence. `PsEstablishWin32Callouts` installs a kernel callback registration. `KeUserModeCallback` contains a transition through `KiCallUserMode`. A stack in the latter can therefore belong to user-mode work nested inside a pending GUI service. The kernel registration alone says nothing about which user callback executed.[^nt-evidence-2]

A GUI system service can temporarily return to user mode to obtain work from a client-side routine. In the callback sequence David Probert shows in *Win32K.sys*, the kernel supplies a callback index and argument data. User-mode dispatch selects the routine through the process's kernel callback table, and a callback return resumes the pending kernel operation. The thread can therefore have an outer system service still in progress while it executes application-side code. When interpreting a nested stack, pair the callback with the service that issued it before attributing the inner work to a new request.[^source-1]

The saved transition context shows whether the thread entered another kernel component or resumed user code inside a pending GUI service.

[Reading a Win32 callout table](../../field-notes/11-win32k-wow64-and-side-by-side-activation/win32k-callouts.md)

[^nt-evidence-2]: `ntoskrnl.26200.8737.c`, `nt!PsEstablishWin32Callouts` (line 1,159,967), `nt!KeUserModeCallback` (line 1,423,785). See also `ntoskrnl.exe.26300.10075.c`, `nt!PsEstablishWin32Callouts` (lines 1,185,804–1,185,818), `nt!KeUserModeCallback` (lines 1,455,156–1,455,374).

[^source-1]: David Probert, *Win32K.sys*, “User mode callbacks”.
