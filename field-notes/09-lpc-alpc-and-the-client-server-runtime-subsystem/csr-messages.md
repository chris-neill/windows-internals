# Decoding a CSR message

[Field notes — LPC, ALPC, and the Client/Server Runtime Subsystem](../09-lpc-alpc-and-the-client-server-runtime-subsystem.md)

Read the API number in `CSR_API_MSG` before casting the payload to a server-specific type such as `BASE_API_MSG`. A `CSR_CAPTURE_BUFFER` can carry additional marshalled parameters. Client-side landmarks include `ntdll!CsrClientConnectToServer` and `ntdll!CsrClientCallServer`.

[Chapter discussion — CSR messages](../../topics/09-lpc-alpc-and-the-client-server-runtime-subsystem/csr-messages.md)

**Build and component scope.** The kernel supplies ALPC transport and resource handling. Classic LPC structures are historical, and CSR request interpretation belongs to the session’s user-mode server.
