# Win32k initialization

[Chapter 11 — Win32k, WOW64, and Side-by-Side Activation](../../11-win32k-wow64-and-side-by-side-activation.md)

Establishing the Win32 [subsystem](window-subsystem.md) for a session requires cooperation between session startup, [CSRSS](../09-lpc-alpc-and-the-client-server-runtime-subsystem/csrss.md), and kernel-side windowing services. Server DLL initialization and the establishment of dispatch and callout state make GUI operations available. A later application's first GUI call also initializes [thread](../03-process-and-thread-lifecycles-images-and-notifications/thread.md)-specific state, a separate event from creating the session infrastructure.[^sym-2]

[Session startup in the older Win32 subsystem](../../field-notes/11-win32k-wow64-and-side-by-side-activation/win32k-initialization.md)

[^sym-2]: NT side of GUI service-table initialization — `nt!PsInitializeWin32kServiceTable`, line 2,015,448 in `ntoskrnl.26200.8737.c`.
