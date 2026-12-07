# Finding the hive behind a registry path

[Field notes — The Configuration Manager, Registry Hives, and Key Objects](../08-the-configuration-manager-registry-hives-and-key-objects.md)

The loaded-hive list is available under `HKLM\SYSTEM\CurrentControlSet\Control\hivelist`. Compare its backing path with the hive identified by the live key. Unloading a hive removes its entry from this list.

[Chapter discussion — Registry backing files](../../topics/08-the-configuration-manager-registry-hives-and-key-objects/registry-structure-physical.md)

**Build and component scope.** The cited kernel build supplies live key, notification and flush paths. The log replay algorithm below describes an older hive format. To identify the recovery format for a particular hive, examine its files.
