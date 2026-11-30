# CSRSS

[Chapter 09 — LPC, ALPC, and the Client/Server Runtime Subsystem](../../09-lpc-alpc-and-the-client-server-runtime-subsystem.md)

The Session Manager starts the Client/Server Runtime [Subsystem](../11-win32k-wow64-and-side-by-side-activation/subsystem.md) as part of session initialization. CSRSS hosts server-side support for parts of the Windows subsystem and loads server DLLs that implement groups of operations. When interpreting a historical call trace, identify both the session and the Windows version: responsibilities such as console hosting have changed over time.

Select the CSRSS process for the relevant session and identify the receiving thread and server DLL on its stack. Another session's CSRSS may expose similar routine names while servicing unrelated clients.

[Server DLLs in the older CSR layout](../../field-notes/09-lpc-alpc-and-the-client-server-runtime-subsystem/csrss.md)
