# VAD

[Chapter 05 — Virtual Address Spaces, Paging, and Memory Allocation](../../05-virtual-address-spaces-paging-and-memory-allocation.md)

A virtual address descriptor represents an interval of virtual page numbers and records properties such as protection and the nature of its backing. Searching the process's VAD tree identifies the allocation that covers an address. It does not establish residency. Two neighboring pages covered by the same VAD can be in different translation states.[^sym-6]

**Pseudocode** · `nt!MiLocateAddress`, `ntoskrnl.26200.8737.c`, lines 308,551–308,584

```text
vad = process.cached_vad
if vad == NULL:
    return NULL
vpn = address >> 12
if vad.first_page <= vpn <= vad.last_page:
    return vad

vad = process.vad_tree.root
while vad exists:
    if vpn < vad.first_page:
        vad = vad.left
    else if vpn > vad.last_page:
        vad = vad.right
    else:
        process.cached_vad = vad
        return vad
return NULL
```

![Searching a virtual address descriptor tree](../../img/vad.svg)

For a file-backed VAD, follow the backing relationship to identify the mapped file. Inspect the PTE separately for the state of the particular page.

- [ ] **TODO** Add a cited dump reading that pairs a VAD with the PTE for one address in the same process. Mark the allocation range and the page’s translation state, and identify the build and process context used for both displays.

A memory-read event can describe both the bytes copied and the larger region containing them. Use the operation's base address and byte count for the read interval. The region's base, size, and protection describe the surrounding mapping. A successful read inside a region does not establish that every committed page in it was read. [Worked example](../10-access-tokens-integrity-policy-and-platform-protection/defender-process-inspection.md)

[^sym-6]: Implementation entry point — `nt!MiLocateAddress`, line 308,545 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!MiLocateAddress` (lines 78,708–78,748).
