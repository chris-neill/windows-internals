# Logical registry structure

[Chapter 08 — The Configuration Manager, Registry Hives, and Key Objects](../../08-the-configuration-manager-registry-hives-and-key-objects.md)

A key names a node in the [registry](configuration-manager.md) hierarchy. It can contain subkeys and named values, each with a type and payload. A path identifies a key, while a value name selects data within it. Predefined HKEY roots present views into this hierarchy, so the name visible to an application can differ from a key's native namespace path.[^sym-2]

Resolve a predefined root in the caller's user and access context, then identify the native key path and value name separately. Two traces containing HKCU can refer to different users' hive data.

[^sym-2]: Implementation entry point — `nt!CmpParseKey`, line 1,406,048 in `ntoskrnl.26200.8737.c`.
