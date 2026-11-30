# KUSER_SHARED_DATA

[Chapter 01 — Windows Architecture and the System Call Path](../../01-windows-architecture-and-the-system-call-path.md)

KUSER_SHARED_DATA exposes frequently read system information through a shared mapping. [User](../05-virtual-address-spaces-paging-and-memory-allocation/user-space.md) code can read published fields without crossing into the [kernel](../05-virtual-address-spaces-paging-and-memory-allocation/kernel-space.md) on every query. Although the user mapping has a well-known address, the layout and the kernel's own access path must be interpreted for the target build.[^sym-4]

For example, Vista introduced a shared flags word, and Windows 8 reassigned two of its bits. Decode that word with definitions for the captured build. Applications querying a supported processor feature can use the corresponding API.[^source-4]

[Shared-data addresses on x64](../../field-notes/01-windows-architecture-and-the-system-call-path/kuser-shared-data.md)

[^sym-4]: Implementation entry point — `nt!MiInitializeSharedUserData`, line 2,032,983 in `ntoskrnl.26200.8737.c`.

[^source-4]: Geoff Chappell, *SharedDataFlags in KUSER_SHARED_DATA* and *ProcessorFeatures in KUSER_SHARED_DATA*.
