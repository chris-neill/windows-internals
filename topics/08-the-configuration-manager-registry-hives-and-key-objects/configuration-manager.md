# Configuration manager

[Chapter 08 — The Configuration Manager, Registry Hives, and Key Objects](../../08-the-configuration-manager-registry-hives-and-key-objects.md)

The Configuration Manager implements the registry's key and value operations. An application opens a key through a logical path; the [executive](../01-windows-architecture-and-the-system-call-path/executive.md) resolves the name and returns a handle whose access governs subsequent operations. Persistent data ultimately resides in a hive, but the live registry also contains volatile state. An operation observed in a registry [callback](cm-callback.md) need not correspond immediately to a disk write.[^sym-1]

A query and a set can name the same key and value. Use the callback’s notification class to identify the operation and the postoperation status to learn how it ended. For a persistent key, the [hive layout](hive-structure.md) supplies the next step from that logical name to the stored value.

[^sym-1]: Implementation entry point — `nt!NtOpenKey`, line 1,746,784 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!NtOpenKey` (lines 1,759,822–1,759,825).
