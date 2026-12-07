# Kernel stack

[Chapter 05 — Virtual Address Spaces, Paging, and Memory Allocation](../../05-virtual-address-spaces-paging-and-memory-allocation.md)

Each executing [thread](../03-process-and-thread-lifecycles-images-and-notifications/thread.md) needs a kernel stack for service calls, exceptions, and nested driver calls. Kernel stack space is limited, and its available extent depends on architecture and execution history. Large automatic objects and deep recursion consume the caller's remaining budget. KeExpandKernelStackAndCallout provides a controlled way to invoke a routine that needs additional stack.[^sym-17]

The kernel exposes several stack landmarks. `IoGetInitialStack` reads the current thread's initial-stack member, whereas `IoGetStackLimits` asks the runtime for the applicable bounds and clears both outputs when it cannot obtain them. An initial stack pointer alone does not measure remaining capacity or establish that a dump contains every stack page.[^nt-evidence-4]

Build 26300.10075 retains the same failure behavior. If both values returned by `IoGetStackLimits` are zero, the helper failed to obtain the bounds. Subtracting those values would produce a misleading estimate of zero remaining space.

**Pseudocode** · `nt!IoGetStackLimits`, `ntoskrnl.exe.26300.10075.c`, lines 494,847–494,854

```text
if RtlpGetStackLimits(low, high) fails:
    *low = 0
    *high = 0
```

Inspect the thread's kernel stack limits and saved stack pointer before relying on a truncated backtrace. Missing pages or unwind data can cut the backtrace short even when the thread used much of its stack.

[^sym-17]: Implementation entry point — `nt!KeExpandKernelStackAndCalloutEx`, line 91,323 in `ntoskrnl.26200.8737.c`.

[^nt-evidence-4]: `ntoskrnl.26200.8737.c`, `nt!IoGetStackLimits` (line 94,257), `nt!IoGetInitialStack` (line 1,781,498). See also `ntoskrnl.exe.26300.10075.c`, `nt!IoGetStackLimits` (lines 494,847–494,854), `nt!IoGetInitialStack` (lines 1,822,625–1,822,628).
