# ALPC

[Chapter 09 — LPC, ALPC, and the Client/Server Runtime Subsystem](../../09-lpc-alpc-and-the-client-server-runtime-subsystem.md)

Advanced Local Procedure Call provides connection-oriented local messaging. Small payloads travel with a message, while attributes can describe additional resources such as a shared view or transferred handle. A sender can combine sending and waiting for a reply. Transporting the message, mapping shared storage, and adopting the [client](alpc-client.md)'s security context are separate decisions.[^sym-3]

Suppose a client asks a server to process a record in a shared buffer. The inline message might carry an operation code and the record’s offset within the view. Those fields belong to the application protocol. ALPC supplies the message envelope and the optional data-view attribute. A trace that records only the inline length can therefore account for the control message while leaving the size of the shared buffer unknown.

[^sym-3]: Implementation entry point — `nt!NtAlpcSendWaitReceivePort`, line 1,324,526 in `ntoskrnl.26200.8737.c`.
