# Reading pool counts for minifilter contexts

[Field notes — File Objects, Volume Mounts, Caching, and Oplocks](../07-file-objects-volume-mounts-caching-and-oplocks.md)

In a Windows Containers issue about `wcifs.sys`, Jori Huisman published two pool readings from the same boot. Between August 20 and 23, 2026, allocations tagged `WCsc` rose from 7,246,092 to 7,483,567. Both readings showed zero frees for the tag. Huisman associated the tag with stream contexts. These are counts of allocations since boot; the difference, 237,475, is the growth between the readings. [Original environment, pool tables, and diagnosis](https://github.com/microsoft/Windows-Containers/issues/646)

Filter Manager maintains references to attached contexts, and a minifilter can hold additional references. For example, a successful `FltGetStreamContext` gives its caller a reference that the caller releases with `FltReleaseContext`. The pool counts identify outstanding storage. To attribute its retention to a specific path, follow acquisition and release for the same context pointer through that path, including its error exits. The pool tag alone cannot identify which caller retained a reference. [Getting a context](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/getting-contexts) · [Releasing a context](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/releasing-contexts)
