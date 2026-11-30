# Object type

[Chapter 02 — The Object Manager, Namespaces, and Handles](../../02-the-object-manager-namespaces-and-handles.md)

An object type records the behavior and accounting shared by instances of that type. Its initializer can supply methods for operations such as parsing a name, closing a handle, or deleting an object. The Object Manager can therefore enforce a common handle protocol while the component that owns a type supplies its resource-specific behavior.[^sym-2]

Resolve the object's type using the debugger's object display and matching type metadata. Two handles with identical access masks can have different meanings because the target types define different type-specific rights.

[Accounting on an object type](../../field-notes/02-the-object-manager-namespaces-and-handles/object-type.md)

[^sym-2]: Implementation entry point — `nt!ObCreateObjectTypeEx`, line 1,826,644 in `ntoskrnl.26200.8737.c`.
