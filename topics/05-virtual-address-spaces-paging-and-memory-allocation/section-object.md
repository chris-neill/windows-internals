# Section object

[Chapter 05 — Virtual Address Spaces, Paging, and Memory Allocation](../../05-virtual-address-spaces-paging-and-memory-allocation.md)

A section connects one backing store to one or more virtual views. A file-backed section can expose the same file contents in several [processes](../03-process-and-thread-lifecycles-images-and-notifications/process.md) at different addresses. Copy-on-write changes the relationship for an individual page: a writer receives a private copy while other views continue to refer to the original contents. The sequence diagrams illustrate this divergence.[^sym-14]

A byte-range lock held on the backing file can conflict with an ordinary file read while a readable view still permits access to the same bytes. See [Reading the locked range through a mapped view](../07-file-objects-volume-mounts-caching-and-oplocks/sharing-and-byte-range-locks.md#reading-the-locked-range-through-a-mapped-view).

The mapping API carries both a section and a destination process. `MmMapViewOfSection` can resolve the section's control area before dispatching the mapping. Unmapping takes a process and a view address. Removing one view therefore identifies a mapping lifetime; another process can still have a view of the same backing.[^nt-evidence-2]

![Shared pages and private pages](../../img/shared-memory.svg)

![Objects behind a file-backed section](../../img/section-content.svg)

Follow a mapped VAD to its section backing where symbols permit. A shared backing control area can explain corresponding views at different virtual addresses. A private copy-on-write page can diverge even while the VAD still identifies the original mapping.

### When an image mapping fails

In the .NET Framework 4 loader path James Forshaw examined, the runtime first requested an image section for an assembly file. When that mapping failed with `ERROR_BAD_EXE_FORMAT` and the applicable policy check allowed the load to continue, the runtime constructed a `FlatImageLayout`. It requested a read-only data mapping of the file and checked the PE format. In a trace, follow both mapping requests for that file: the first return explains why the loader took the fallback, while the second tells you whether the runtime obtained a view of the bytes. Execution of managed code is a later observation. [Forshaw’s loader analysis](https://projectzero.google/2026/11/virtualbox-process-hardening.html)

### What the Secure Kernel keeps for an image

In Connor McGarr’s analysis of secure image creation, the normal kernel supplies the image’s prototype PTEs. As the Secure Kernel processes the PE sections, `securekernel!SkmiPopulateImagePrototypes` records references to those prototypes. The secure image also retains section information used to locate relocation data when present. The PE header describes the image layout, the prototypes describe the shared image pages, and the secure image ties that information to the Secure Kernel’s processing of the image.

A stop in that initialization path establishes that the Secure Kernel is preparing image metadata. To determine whether a particular address was resident in a process at capture time, inspect the process mapping and its PTE. Evidence of execution requires a separate observation, such as an instruction pointer in that mapped range. [McGarr’s secure image analysis](https://connormcgarr.github.io/secure-images/)

[^sym-14]: Implementation entry point — `nt!NtCreateSection`, line 1,549,709 in `ntoskrnl.26200.8737.c`.

[^nt-evidence-2]: `ntoskrnl.26200.8737.c`, `nt!MmMapViewOfSection` (line 1,451,686), `nt!MmUnmapViewOfSection` (line 1,393,235). See also `ntoskrnl.exe.26300.10075.c`, `nt!MmUnmapViewOfSection` (lines 1,486,461–1,486,464).
