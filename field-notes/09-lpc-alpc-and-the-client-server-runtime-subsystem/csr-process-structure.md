# Finding server-side client records

[Field notes — LPC, ALPC, and the Client/Server Runtime Subsystem](../09-lpc-alpc-and-the-client-server-runtime-subsystem.md)

In a matching CSRSS process, `CsrRootProcess` is a starting point for examining `CSR_PROCESS` records. Their thread records describe clients as seen by that server. Select the CSRSS instance for the session in question.

[Chapter discussion — CSR process structure](../../topics/09-lpc-alpc-and-the-client-server-runtime-subsystem/csr-process-structure.md)

**Build and component scope.** The kernel supplies ALPC transport and resource handling. Classic LPC structures are historical, and CSR request interpretation belongs to the session’s user-mode server.
