# Loaded module list

[Chapter 03 — Process and Thread Lifecycles, Images, and Notifications](../../03-process-and-thread-lifecycles-images-and-notifications.md)

The user-mode loader records modules in entries reachable through the [PEB](peb.md)'s loader data. An entry connects an [image](image-file-format.md) base and size with module names and bookkeeping links. A loader walk shows the modules represented in that bookkeeping at that instant. An address-[space](../05-virtual-address-spaces-paging-and-memory-allocation/user-space.md) walk answers the separate question of which image-backed regions are mapped.

Follow PEB.Ldr in the process being examined and match an entry's image base to the mapped headers. A later list snapshot shows currently listed modules. A load/unload trace is needed to reconstruct transient loads.

To establish that another process read a loader entry, match the read address to an entry reachable from the target's loader data at that time. Several structures can have the same size. The [Defender process-inspection example](../10-access-tokens-integrity-policy-and-platform-protection/defender-process-inspection.md) shows this distinction in a recorded trace.
