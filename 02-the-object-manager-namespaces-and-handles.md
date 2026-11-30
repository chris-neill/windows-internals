# The Object Manager, Namespaces, and Handles

[Contents](README.md)

A name locates an object. A successful open gives the caller a handle in a handle table, with the access granted for that open. Two handles to the same object can therefore authorize different operations. A kernel component that takes a pointer reference also participates in the object's lifetime.

### Following an open

A handle value is local to its process. If two processes both have a handle numbered `0x80`, resolve each value in its owning process’s [handle table](topics/02-the-object-manager-namespaces-and-handles/handle-table.md). Compare the object pointers and the granted access. Matching pointers in that snapshot identify one object, even if one handle permits operations the other does not. If the question is which path each caller opened, look for the names in the original create operations. A name reconstructed later from the object can lose the spelling or symbolic link used during lookup.[^nt-evidence-1]

## In this chapter

<a id="object-manager"></a>

- [Object Manager](topics/02-the-object-manager-namespaces-and-handles/object-manager.md)

<a id="object-namespace"></a>

- [Object namespace](topics/02-the-object-manager-namespaces-and-handles/object-namespace.md)

<a id="object-type"></a>

- [Object type](topics/02-the-object-manager-namespaces-and-handles/object-type.md)

<a id="object-header"></a>

- [Object header](topics/02-the-object-manager-namespaces-and-handles/object-header.md)

<a id="object-subheader"></a>

- [Object subheader](topics/02-the-object-manager-namespaces-and-handles/object-subheader.md)

<a id="handle-table"></a>

- [Handle table](topics/02-the-object-manager-namespaces-and-handles/handle-table.md)

<a id="ex-fast-ref"></a>

- [Ex fast ref](topics/02-the-object-manager-namespaces-and-handles/ex-fast-ref.md)

<a id="object-type-callback"></a>

- [Object type callback](topics/02-the-object-manager-namespaces-and-handles/object-type-callback.md)

<a id="object-filtering"></a>

- [Object filtering](topics/02-the-object-manager-namespaces-and-handles/object-filtering.md)

[Field notes and listings](field-notes/02-the-object-manager-namespaces-and-handles.md)

[^nt-evidence-1]: `ntoskrnl.26200.8737.c`, `nt!ObpLookupObjectName` (line 1,404,413), `nt!ObQueryNameStringMode` (line 1,547,979).
