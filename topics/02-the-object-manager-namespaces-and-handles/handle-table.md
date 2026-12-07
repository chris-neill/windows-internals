# Handle table

[Chapter 02 — The Object Manager, Namespaces, and Handles](../../02-the-object-manager-namespaces-and-handles.md)

A handle value identifies a table entry in the appropriate [process](../03-process-and-thread-lifecycles-images-and-notifications/process.md) or kernel handle table. The entry associates the target [object](object-manager.md) with granted access and handle attributes. Two processes can hold the same numeric value for unrelated objects. Conversely, duplicated handles can refer to one object while differing in attributes or granted rights.[^sym-5]

In *Object Manager*, David Probert traces a handle lookup through a table that grows in levels. A small table needs only a leaf of entries. As the index range grows, additional levels point to leaves, allowing the process to acquire more handles without relocating every entry into a larger contiguous array. Lookup uses portions of the index to select the intermediate page and the final slot. Page size and entry width determine how many slots fit on each leaf page. When examining a dump, recover the level and entry layout from the target before interpreting the index.[^source-2]

For a process open that fails before the caller receives a handle, the requested mask and return status carry the evidence. [OutsideIn process protection](../10-access-tokens-integrity-policy-and-platform-protection/outside-in.md) shows how one denied right can fail the whole request.

To check whether two live handles refer to the same object, resolve each in its owning table and compare the resulting object pointers.

- [ ] **TODO** Add a cited kernel-debugger reading of `!handle` for two handles in identified process contexts. Annotate the object address, type and granted access from the capture so the reader can test identity and compare rights separately.

![Two process-local handle entries grant different rights to the same event object.](../../img/handle-duplication.svg)

[Object duplication](https://learn.microsoft.com/en-us/windows/win32/sync/object-duplication)

[^sym-5]: Implementation entry point — `nt!ExMapHandleToPointer`, line 1,325,110 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!ExMapHandleToPointer` (lines 1,373,338–1,373,363).

[^source-2]: David Probert, *Object Manager*, “Process Handle Tables” through “Three levels”.
