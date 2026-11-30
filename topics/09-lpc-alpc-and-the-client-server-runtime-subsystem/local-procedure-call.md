# Local procedure call

[Chapter 09 — LPC, ALPC, and the Client/Server Runtime Subsystem](../../09-lpc-alpc-and-the-client-server-runtime-subsystem.md)

Local Procedure Call supplies message-based communication between processes on the same machine. The client sends a request to a port, and the server dispatches it and can send a reply. [ALPC](alpc.md) succeeded the older LPC implementation while retaining compatibility with existing communication patterns. The application's visible RPC interface may sit several layers above the transport.[^sym-1]

For a synchronous classic LPC request, a waiting client has already crossed the send boundary. Its stack alone cannot distinguish a message still queued from one that a server thread has accepted and is processing. Correlate the waiting thread's message ID and port with the server's receive state. A queued request directs attention to receiver availability. A delivered request directs attention to the handling thread, including any downstream wait that prevents it from replying. These relationships carry over conceptually to ALPC, although the debugger structures and commands differ.[^source-2]

[^sym-1]: Implementation entry point — `nt!NtRequestWaitReplyPort`, line 1,721,934 in `ntoskrnl.26200.8737.c`.

[^source-2]: David Probert, *Lightweight Procedure Calls*, “Client waiting for reply” and “Common server problems”.
