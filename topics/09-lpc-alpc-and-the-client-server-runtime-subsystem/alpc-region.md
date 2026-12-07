# ALPC region

[Chapter 09 — LPC, ALPC, and the Client/Server Runtime Subsystem](../../09-lpc-alpc-and-the-client-server-runtime-subsystem.md)

A region identifies the range within a port section that backs message data. KALPC_REGION tracks that range and its views. Creating a section view associates a mapping with the region. The data-view attribute describes the resulting view to the message recipient.[^sym-5]

[^sym-5]: Implementation entry point — `nt!AlpcpCreateRegion`, line 1,390,455 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!AlpcpCreateRegion` (lines 1,493,285–1,493,377).
