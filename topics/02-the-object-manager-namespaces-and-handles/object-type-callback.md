# Object type callback

[Chapter 02 — The Object Manager, Namespaces, and Handles](../../02-the-object-manager-namespaces-and-handles.md)

A [type](object-type.md) creator supplies procedures through the type initializer. During lookup a parse procedure can continue resolution inside a component's own namespace. Later, a close procedure can react to a handle being closed, while a delete procedure releases the object's type-specific resources at the end of its lifetime. Those two events can be separated by outstanding pointer references.[^sym-7]

In a trace, the type's parse procedure receives name-lookup arguments. A callback registered through `ObRegisterCallbacks` receives handle-operation information. The argument type distinguishes these paths even when both involve the same object.

The [Windows endpoint security platform](../10-access-tokens-integrity-policy-and-platform-protection/windows-endpoint-security-platform.md) uses a pre-operation callback to remove selected rights when a caller opens or duplicates a process handle.

[Type initializer routines](../../field-notes/02-the-object-manager-namespaces-and-handles/object-type-callback.md)

[^sym-7]: Implementation entry point — `nt!ObRegisterCallbacks`, line 1,644,442 in `ntoskrnl.26200.8737.c`.
