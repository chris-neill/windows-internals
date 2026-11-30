# CSR process structure

[Chapter 09 — LPC, ALPC, and the Client/Server Runtime Subsystem](../../09-lpc-alpc-and-the-client-server-runtime-subsystem.md)

CSRSS keeps its own CSR_PROCESS and CSR_THREAD records for [subsystem](../11-win32k-wow64-and-side-by-side-activation/subsystem.md) bookkeeping. These records connect incoming requests with client state and the handles held by the server. They describe the subsystem's view of its clients. The kernel process list serves a different purpose and can have a different membership.

CSR_PROCESS and CSR_THREAD describe server-maintained client bookkeeping. Correlate their client IDs with the executive process and thread and the session's CSRSS. A CSR record and an EPROCESS are distinct objects with different lifetimes.

[Finding server-side client records](../../field-notes/09-lpc-alpc-and-the-client-server-runtime-subsystem/csr-process-structure.md)
