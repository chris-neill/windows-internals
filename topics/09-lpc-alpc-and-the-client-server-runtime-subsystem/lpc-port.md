# LPC port

[Chapter 09 — LPC, ALPC, and the Client/Server Runtime Subsystem](../../09-lpc-alpc-and-the-client-server-runtime-subsystem.md)

In classic LPC the server creates a named connection port and waits for messages. A client's connect request reaches that listener. The server accepts or rejects the request and completes the handshake for an accepted client. The connected endpoints now identify one conversation, while the named port remains available for additional clients. A port name seen at connect time therefore answers where clients rendezvous. The communication port on a blocked thread identifies which connection to examine.[^source-1][^sym-2]

[^source-1]: David Probert, *Lightweight Procedure Calls*, “Creating an LPC server” through “Establishing an LPC connection”.

[^sym-2]: Implementation entry point — `nt!NtCreatePort`, line 1,118,339 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!NtCreatePort` (lines 1,142,081–1,142,091).
