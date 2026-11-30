# Section object

[Chapter 05 — Virtual Address Spaces, Paging, and Memory Allocation](../../05-virtual-address-spaces-paging-and-memory-allocation.md)

A section connects one backing store to one or more virtual views. A file-backed section can expose the same file contents in several [processes](../03-process-and-thread-lifecycles-images-and-notifications/process.md) at different addresses. Copy-on-write changes the relationship for an individual page: a writer receives a private copy while other views continue to refer to the original contents. The sequence diagrams illustrate this divergence.[^sym-14]

The mapping API carries both a section and a destination process. `MmMapViewOfSection` can resolve the section's control area before dispatching the mapping. Unmapping takes a process and a view address. Removing one view therefore identifies a mapping lifetime; another process can still have a view of the same backing.[^nt-evidence-2]

![Shared pages and private pages](../../img/shared-memory.svg)

![Objects behind a file-backed section](../../img/section-content.svg)

Follow a mapped VAD to its section backing where symbols permit. A shared backing control area can explain corresponding views at different virtual addresses. A private copy-on-write page can diverge even while the VAD still identifies the original mapping.

### When an image mapping fails

In the .NET Framework 4 loader path James Forshaw examined, the runtime first requested an image section for an assembly file. When that mapping failed with `ERROR_BAD_EXE_FORMAT` and the applicable policy check allowed the load to continue, the runtime constructed a `FlatImageLayout`. It requested a read-only data mapping of the file and checked the PE format. In a trace, follow both mapping requests for that file: the first return explains why the loader took the fallback, while the second tells you whether the runtime obtained a view of the bytes. Execution of managed code is a later observation. [Forshaw’s loader analysis](https://projectzero.google/2026/11/virtualbox-process-hardening.html)

[^sym-14]: Implementation entry point — `nt!NtCreateSection`, line 1,549,709 in `ntoskrnl.26200.8737.c`.

[^nt-evidence-2]: `ntoskrnl.26200.8737.c`, `nt!MmMapViewOfSection` (line 1,451,686), `nt!MmUnmapViewOfSection` (line 1,393,235).
