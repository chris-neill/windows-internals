# Object Manager

[Chapter 02 — The Object Manager, Namespaces, and Handles](../../02-the-object-manager-namespaces-and-handles.md)

The Object Manager gives [executive](../01-windows-architecture-and-the-system-call-path/executive.md) components a common way to name objects, issue handles, and manage references. An open converts a name or another object reference into a handle carrying granted rights. A later lookup translates that handle back into a referenced object of the expected [type](object-type.md). Closing the handle and releasing that pointer reference are separate ownership operations.[^sym-1]

`PsOpenProcess` can call `ObOpenObjectByPointer` to create a handle. `ObReferenceObjectByHandleWithTag` takes an existing handle, requested access, expected object type and access mode, and returns a referenced pointer on success. The caller can close the handle while kernel code still holds the reference.[^nt-evidence-2]

Start with the handle in its owner's handle table. Follow the entry to the object and inspect its type and granted access. The object address identifies the referent at capture time, while the handle value only identifies a slot in the relevant table.

[^sym-1]: Implementation entry point — `nt!ObReferenceObjectByHandle`, line 1,325,214 in `ntoskrnl.26200.8737.c`.

[^nt-evidence-2]: `ntoskrnl.26200.8737.c`, `nt!ObReferenceObjectByHandleWithTag` (line 1,325,664), `nt!PsOpenProcess` (line 1,332,845).
