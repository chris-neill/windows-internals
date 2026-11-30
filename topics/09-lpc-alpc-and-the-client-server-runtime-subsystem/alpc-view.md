# ALPC view

[Chapter 09 — LPC, ALPC, and the Client/Server Runtime Subsystem](../../09-lpc-alpc-and-the-client-server-runtime-subsystem.md)

A [region](alpc-region.md) identifies backing storage, while a KALPC_VIEW records how that region appears in a participant's address space. A server and client can map the same bytes at different addresses. The implementation tracks views both through the region and through [process](../03-process-and-thread-lifecycles-images-and-notifications/process.md) state so it can release mappings during message cleanup or process exit.

View creation resolves two distinct resources. `NtAlpcCreateSectionView` references the port object and resolves the port's ALPC section resource before creating the view and returning its base and size. The port-section identifier therefore cannot be used as a process-local view address. The deletion path locates the view among the port's resources.[^nt-evidence-2]

In the secured-view implementation examined here, delivery changes which participant can write to the view. Message counts help track outstanding ownership. For a dump, distinguish the lifetime of the message, the lifetime of a view, and the lifetime of the underlying port [section](alpc-section.md).

For an address calculation, choose a sender base of `0x10000000` and a receiver base of `0x30000000`. Adding the illustrative offset `0x180` gives `0x10000180` in the sender and `0x30000180` in the receiver. Correlate the endpoints through the message and shared range, then apply the offset locally. A pointer copied verbatim out of the sender's data would identify the wrong address in the receiver.

![The sender’s address 0x10000180 and receiver’s address 0x30000180 both identify offset 0x180 in the same shared ALPC region.](../../img/alpc-view-offset.svg)

[View bookkeeping in private ALPC structures](../../field-notes/09-lpc-alpc-and-the-client-server-runtime-subsystem/alpc-view.md)

[^nt-evidence-2]: `ntoskrnl.26200.8737.c`, `nt!NtAlpcCreateSectionView` (line 1,391,940), `nt!NtAlpcDeleteSectionView` (line 1,712,984).
