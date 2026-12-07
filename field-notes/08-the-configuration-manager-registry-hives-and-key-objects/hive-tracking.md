# Inspecting live hives

[Field notes — The Configuration Manager, Registry Hives, and Key Objects](../08-the-configuration-manager-registry-hives-and-key-objects.md)

Use `!reg hivelist` to identify a loaded hive. With matching symbols, `CmpHiveListHead` is an entry point into the kernel list. In the corresponding `CMHIVE`, the backing file handles, dirty state and view counts answer different questions about the same hive. The dirty bitmap and flush state can still describe outstanding work while a live key lookup already sees the new value.

[Chapter discussion — Hive tracking](../../topics/08-the-configuration-manager-registry-hives-and-key-objects/hive-tracking.md)

**Build and component scope.** The cited kernel build supplies live key, notification and flush paths. The log replay algorithm below describes an older hive format. To identify the recovery format for a particular hive, examine its files.
