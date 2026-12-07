# ALPC section

[Chapter 09 — LPC, ALPC, and the Client/Server Runtime Subsystem](../../09-lpc-alpc-and-the-client-server-runtime-subsystem.md)

NtAlpcCreatePortSection associates a new or existing memory-manager section with an ALPC port. The resulting port-section handle names the ALPC resource. At this stage neither participant has a new mapping. NtAlpcCreateSectionView establishes a view for accessing the data, and NtAlpcDeletePortSection releases the port-section handle.[^sym-4]

At this point the client might have a usable mapping even if it has yet to send a message. Look for a matching receive with a valid data-view attribute to establish that the server received a description of the view.

[^sym-4]: Implementation entry point — `nt!NtAlpcCreatePortSection`, line 1,390,374 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!NtAlpcCreatePortSection` (lines 1,729,686–1,729,761).
