# LPC, ALPC, and the Client/Server Runtime Subsystem

[Contents](README.md)

A local server exposes a connection endpoint. Once the client connects, ALPC carries messages and can associate additional attributes with them. For larger transfers, a port section provides backing storage, a region identifies part of that storage, and a view maps it into a participant's address space.

<a id="following-a-server-request"></a>

### Following a buffer from client to server

An ALPC client can ask a server to process a buffer too large to carry in the message itself. The client creates a port section and maps a view, writes the bytes there, and sends a message with a data-view attribute. The port section supplies the backing storage. The region identifies a range in that storage. A view gives one process an address for that range.[^sym-4][^sym-5][^nt-evidence-2]

At the server, first match the received message to the connected port and request. Check that the data-view bit is set in `ValidAttributes`, then read `ViewBase` and `ViewSize` from the received attribute. If the protocol identifies a record by offset, verify that the record fits in the view and use the receiver’s base to locate it. The [worked address example](topics/09-lpc-alpc-and-the-client-server-runtime-subsystem/alpc-view.md) follows the same bytes through two different mappings. A successful receive means the message reached the server. Follow the server’s handler to see whether it read the record.[^kernel-build-1]

## In this chapter

<a id="local-procedure-call"></a>

- [Local procedure call](topics/09-lpc-alpc-and-the-client-server-runtime-subsystem/local-procedure-call.md)

<a id="lpc-port"></a>

- [LPC port](topics/09-lpc-alpc-and-the-client-server-runtime-subsystem/lpc-port.md)

<a id="alpc"></a>

- [ALPC](topics/09-lpc-alpc-and-the-client-server-runtime-subsystem/alpc.md)

<a id="alpc-client"></a>

- [ALPC client](topics/09-lpc-alpc-and-the-client-server-runtime-subsystem/alpc-client.md)

<a id="alpc-attributes"></a>

- [ALPC attributes](topics/09-lpc-alpc-and-the-client-server-runtime-subsystem/alpc-attributes.md)

<a id="alpc-section"></a>

- [ALPC section](topics/09-lpc-alpc-and-the-client-server-runtime-subsystem/alpc-section.md)

<a id="alpc-region"></a>

- [ALPC region](topics/09-lpc-alpc-and-the-client-server-runtime-subsystem/alpc-region.md)

<a id="alpc-view"></a>

- [ALPC view](topics/09-lpc-alpc-and-the-client-server-runtime-subsystem/alpc-view.md)

<a id="alpc-security"></a>

- [ALPC security](topics/09-lpc-alpc-and-the-client-server-runtime-subsystem/alpc-security.md)

<a id="csrss"></a>

- [CSRSS](topics/09-lpc-alpc-and-the-client-server-runtime-subsystem/csrss.md)

<a id="csr-messages"></a>

- [CSR messages](topics/09-lpc-alpc-and-the-client-server-runtime-subsystem/csr-messages.md)

<a id="csr-process-structure"></a>

- [CSR process structure](topics/09-lpc-alpc-and-the-client-server-runtime-subsystem/csr-process-structure.md)

[Field notes and listings](field-notes/09-lpc-alpc-and-the-client-server-runtime-subsystem.md)

[^sym-4]: Implementation entry point — `nt!NtAlpcCreatePortSection`, line 1,390,374 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!NtAlpcCreatePortSection` (lines 1,729,686–1,729,761).

[^sym-5]: Implementation entry point — `nt!AlpcpCreateRegion`, line 1,390,455 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!AlpcpCreateRegion` (lines 1,493,285–1,493,377).

[^nt-evidence-2]: `ntoskrnl.26200.8737.c`, `nt!NtAlpcCreateSectionView` (line 1,391,940), `nt!NtAlpcDeleteSectionView` (line 1,712,984).

[^kernel-build-1]: Windows 11 x64 decompilation, `ntoskrnl.26200.8737.c`, `nt!AlpcInitializeMessageAttribute` (line 518,907), `nt!AlpcGetMessageAttribute` (line 518,898). See also `ntoskrnl.exe.26300.10075.c`, `nt!AlpcGetMessageAttribute` (lines 534,021–534,027).
