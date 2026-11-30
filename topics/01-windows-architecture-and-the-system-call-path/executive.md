# Executive

[Chapter 01 — Windows Architecture and the System Call Path](../../01-windows-architecture-and-the-system-call-path.md)

The executive organizes higher-level services around resources with different lifetimes. The [Process Manager](../03-process-and-thread-lifecycles-images-and-notifications/process-manager.md) creates processes and threads, the [Memory Manager](../05-virtual-address-spaces-paging-and-memory-allocation/memory-manager.md) maintains address spaces, and the [I/O Manager](../06-device-stacks-and-the-life-of-an-io-request/io-manager.md) carries requests through device stacks. These services share facilities such as object handles and security checks. A section mapped into a process, for example, has both an object lifetime and a mapping lifetime.

A file-open stack can contain Ob routines for name resolution followed by I/O routines acting on a FILE_OBJECT. Those frames identify different responsibilities inside the same executive image. The thread and request identity connect them.
