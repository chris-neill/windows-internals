# ALPC client

[Chapter 09 — LPC, ALPC, and the Client/Server Runtime Subsystem](../../09-lpc-alpc-and-the-client-server-runtime-subsystem.md)

The server creates a listening port with NtAlpcCreatePort. The client requests a connection with NtAlpcConnectPort, and the listener accepts it with NtAlpcAcceptConnectPort. Once connected, either participant can use NtAlpcSendWaitReceivePort to send, receive, or combine sending with a wait for a reply. The call supports a timeout and an alertable-wait option.

The named listener, client connect and server accept enter separate kernel routines. Once connected, `NtAlpcSendWaitReceivePort` contains paths for sending, receiving and synchronous request handling. A stack that ends at the common service entry cannot identify which phase blocked. Inspect the operation arguments, thread wait and connected port.[^nt-evidence-1]

Record the status of connect, accept and the subsequent send/wait operation separately. A connected port handle confirms the handshake completed. A timeout on a later synchronous exchange does not establish that the connection itself failed.

[^nt-evidence-1]: `ntoskrnl.26200.8737.c`, `nt!NtAlpcCreatePort` (line 1,351,645), `nt!NtAlpcConnectPort` (line 1,353,311), `nt!NtAlpcAcceptConnectPort` (line 1,716,961), `nt!NtAlpcSendWaitReceivePort` (line 1,324,526). See also `ntoskrnl.exe.26300.10075.c`, `nt!NtAlpcCreatePort` (lines 1,675,551–1,675,561).
