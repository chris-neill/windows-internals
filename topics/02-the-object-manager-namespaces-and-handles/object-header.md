# Object header

[Chapter 02 — The Object Manager, Namespaces, and Handles](../../02-the-object-manager-namespaces-and-handles.md)

The common object header precedes the type-specific body. Its handle count tracks outstanding handles. The pointer count also accounts for references retained directly by kernel components. If the last handle closes while a driver holds a reference, the object can remain alive until that reference is released.[^sym-3]

A dump gives the counts at capture time. Identifying who retained a reference requires ownership records or reference history.

[Recognizing older object headers](../../field-notes/02-the-object-manager-namespaces-and-handles/object-header.md)

[^sym-3]: Object removal — `nt!ObpRemoveObjectRoutine`, line 1,321,750 in `ntoskrnl.26200.8737.c`.
