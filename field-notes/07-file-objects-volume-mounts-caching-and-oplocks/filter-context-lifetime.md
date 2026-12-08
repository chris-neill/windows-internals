# Reading pool counts for minifilter contexts

[Field notes — File Objects, Volume Mounts, Caching, and Oplocks](../07-file-objects-volume-mounts-caching-and-oplocks.md)

In a Windows Containers issue about `wcifs.sys`, Jori Huisman published two pool readings from the same boot. Between August 20 and 23, 2026, allocations tagged `WCsc` rose from 7,246,092 to 7,483,567. Both readings showed zero frees for the tag. Huisman associated the tag with stream contexts. These are counts of allocations since boot; the difference, 237,475, is the growth between the readings. [Original environment, pool tables, and diagnosis](https://github.com/microsoft/Windows-Containers/issues/646)

Filter Manager maintains references to attached contexts, and a minifilter can hold additional references. For example, a successful `FltGetStreamContext` gives its caller a reference that the caller releases with `FltReleaseContext`. The pool counts identify outstanding storage. To attribute its retention to a specific path, follow acquisition and release for the same context pointer through that path, including its error exits. The pool tag alone cannot identify which caller retained a reference. [Getting a context](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/getting-contexts) · [Releasing a context](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/releasing-contexts)

### Which stream context was attached?

On build 26300.10075, Defender’s `MpCreateStreamContext` passes a candidate context and an `OldContext` output pointer to `FltSetStreamContext`. The operation is `FLT_SET_CONTEXT_KEEP_IF_EXISTS`. If the instance already has a context for that stream, WdFilter releases the candidate and puts the existing context in its caller’s output slot. A trace of the candidate’s allocation and release can therefore describe an attempted attachment while a different context remains attached. Record the candidate, the returned status, and the output pointer together.[^attach]

```text
status = try to attach candidate, keeping any existing context
if attachment failed:
    release candidate
    if status is STATUS_FLT_CONTEXT_ALREADY_DEFINED:
        copy existing context to caller's output slot
```

WESP has the same collision branch on this build. Its helper selects the set operation from an argument, so the WdFilter example’s fixed keep-existing policy applies only to WdFilter. Both drivers distinguish an already-defined context from other failures before using the returned pointer.[^attach]

### When the final release precedes cleanup

`FltReleaseContext` atomically decrements the reference count. When the previous count was one, the releasing thread has removed the last reference. At DISPATCH_LEVEL, Filter Manager records `DoFreeContext` as the work routine. It queues the work immediately if it has capacity or holds the item on a throttled list. The allocation can consequently appear in a pool snapshot after its last reference has gone.[^release]

![Context release branches according to the previous reference count and the releasing thread’s IRQL. At DISPATCH_LEVEL a worker performs final cleanup.](../../img/minifilter-context-release.svg)

To check for this interval in a debugger, follow the context from the final decrement to the queued work item. The worker receives Filter Manager’s context header, so account for the header when comparing its argument with the context pointer supplied by the minifilter. These build-specific paths explain what to inspect in a live case. Huisman’s two pool readings contain aggregate counts and cannot establish which path retained the wcifs allocations.[^release]

[^attach]: `WdFilter.sys.26300.10075.c`, `MpCreateStreamContext`, lines 32,012–32,049. `wesp.sys.26300.10075.c`, helper labeled `sub_18048B8C4` in this export, lines 931,056–931,073 and 931,089–931,094.
[^release]: `fltMgr.sys.26300.10075.c`, `FltReleaseContext`, lines 4,606–4,615 and 4,725–4,769, and `DoFreeContext`, beginning at line 5,943.
