# View bookkeeping in private ALPC structures

[Field notes — LPC, ALPC, and the Client/Server Runtime Subsystem](../09-lpc-alpc-and-the-client-server-runtime-subsystem.md)

In the examined layout, `KALPC_REGION.ViewListHead` links the region’s views and `NumberOfViews` counts them. A process-side path begins at `EPROCESS.AlpcContext`. To follow a view across message delivery, inspect the view’s owner-message count as well as the region’s view count. They count different things. In the secured-view path examined, delivery changes write access to the sender’s mapping. Inspect the protections on each view in its owning process.

[Chapter discussion — ALPC view](../../topics/09-lpc-alpc-and-the-client-server-runtime-subsystem/alpc-view.md)

**Build and component scope.** The kernel supplies ALPC transport and resource handling. Classic LPC structures are historical, and CSR request interpretation belongs to the session’s user-mode server.
