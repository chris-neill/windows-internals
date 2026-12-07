# ALPC security

[Chapter 09 — LPC, ALPC, and the Client/Server Runtime Subsystem](../../09-lpc-alpc-and-the-client-server-runtime-subsystem.md)

An ALPC server can obtain a client security context from the message, from static port security, or from the client thread waiting for completion. In the implementation described here, `ALPC_PORT.StaticSecurity` and `KALPC_MESSAGE.WaitingThread` help distinguish those paths. The impersonation level limits the operations the server may perform with the token.[^sym-6]

If the server opens a file on behalf of the client after reading the buffer, inspect the server thread’s [effective token](../10-access-tokens-integrity-policy-and-platform-protection/impersonation.md) at the open. The data-view attribute explains how the server obtained the bytes. A security attribute describes an available context. The token in effect during the access check establishes whose rights Windows evaluated.

[^sym-6]: Implementation entry point — `nt!NtAlpcCreateSecurityContext`, line 1,397,987 in `ntoskrnl.26200.8737.c`.
