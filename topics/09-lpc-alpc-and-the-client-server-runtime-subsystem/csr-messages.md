# CSR messages

[Chapter 09 — LPC, ALPC, and the Client/Server Runtime Subsystem](../../09-lpc-alpc-and-the-client-server-runtime-subsystem.md)

The client-side CSR routines in Ntdll package a request for the subsystem server. CSR_API_MSG carries an API number that identifies the server and operation, while a capture buffer can marshal variable-sized parameters. Only after decoding the API number can the receiver interpret the message body using the correct operation-specific layout.

In the historical CSR protocol, use the API number in CSR_API_MSG to identify the target server operation and inspect a CSR_CAPTURE_BUFFER when present for captured data. A transport-level message ID correlates delivery but does not identify the CSR API.

[Decoding a CSR message](../../field-notes/09-lpc-alpc-and-the-client-server-runtime-subsystem/csr-messages.md)
