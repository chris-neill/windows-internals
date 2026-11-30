# Server DLLs in the older CSR layout

[Field notes — LPC, ALPC, and the Client/Server Runtime Subsystem](../09-lpc-alpc-and-the-client-server-runtime-subsystem.md)

The historical server index assigned 0 to the core server, 1 to base, 2 to console, 3 to USER and 4 to side-by-side support. Console and USER entries could both lead into `winsrv.dll`. Identify the Windows generation before applying these indexes to a message.

[Chapter discussion — CSRSS](../../topics/09-lpc-alpc-and-the-client-server-runtime-subsystem/csrss.md)

**Build and component scope.** The kernel supplies ALPC transport and resource handling. Classic LPC structures are historical, and CSR request interpretation belongs to the session’s user-mode server.
