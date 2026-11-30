# Session startup in the older Win32 subsystem

[Field notes — Win32k, WOW64, and Side-by-Side Activation](../11-win32k-wow64-and-side-by-side-activation.md)

In the historical startup sequence, `winsrv.dll` initializes from CSRSS and calls `NtUserConnectToProcess`. A call from `UserClientDllInitialize` in a client process belongs to the client side of that initialization. Check the process on a startup stack before assigning work to the session server.

[Chapter discussion — Win32k initialization](../../topics/11-win32k-wow64-and-side-by-side-activation/win32k-initialization.md)

**Build and component scope.** The kernel exposes Win32 callout and callback boundaries. Win32k, WOW64 user-mode components, the loader and COM implement different portions of the chapter. Earlier x86 conversion details are historical.
