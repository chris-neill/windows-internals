# Stable and volatile hive storage

[Field notes — The Configuration Manager, Registry Hives, and Key Objects](../08-the-configuration-manager-registry-hives-and-key-objects.md)

In the in-memory `HHIVE`, stable and volatile storage have separate mappings. Inspect the storage selection in a cell index before calculating an offset in the hive file. A volatile cell has no corresponding cell in that file. In a base block, the sequence numbers, timestamp and checksum are useful recovery landmarks. In a bin, a cell’s signed size distinguishes allocated and free cells. Inspect the cell signature before treating its body as a key, value or security record.

[Chapter discussion — Hive structure](../../topics/08-the-configuration-manager-registry-hives-and-key-objects/hive-structure.md)

**Build and component scope.** The cited kernel build supplies live key, notification and flush paths. The log replay algorithm below describes an older hive format. To identify the recovery format for a particular hive, examine its files.
