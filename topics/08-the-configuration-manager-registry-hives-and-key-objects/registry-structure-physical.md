# Registry backing files

[Chapter 08 — The Configuration Manager, Registry Hives, and Key Objects](../../08-the-configuration-manager-registry-hives-and-key-objects.md)

A persistent hive supplies storage for a portion of the logical [registry](configuration-manager.md) tree. Loading a hive attaches its root at a point in that tree. Machine-wide [hives](hive-structure.md) and per-user hives can therefore appear under a common naming scheme while having separate backing files, load times, and flush activity.[^sym-3]

Map the native key path to its mounted hive and backing file. A logical alias such as CurrentControlSet can select a numbered control set. The alias alone does not identify the on-disk key path for a particular boot.

[Finding the hive behind a registry path](../../field-notes/08-the-configuration-manager-registry-hives-and-key-objects/registry-structure-physical.md)

[^sym-3]: Implementation entry point — `nt!NtFlushKey`, line 1,789,314 in `ntoskrnl.26200.8737.c`.
