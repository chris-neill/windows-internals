# Hive tracking

[Chapter 08 — The Configuration Manager, Registry Hives, and Key Objects](../../08-the-configuration-manager-registry-hives-and-key-objects.md)

CMHIVE brings together the [hive](hive-structure.md)'s backing files, root key control block, cached [security](../10-access-tokens-integrity-policy-and-platform-protection/security-reference-monitor.md) information, and synchronization state. Dirty tracking identifies data that still needs to be flushed. In WinDbg, `!reg hivelist` supplies a starting point for associating a logical key with the live hive and its backing path.[^sym-5]

David Probert’s *NT Registry Implementation* describes an earlier flush protocol. Its dirty map identifies which portions of the primary hive need updating. The log preserves the data needed for recovery before the primary update is completed. Two sequence fields in the primary header bracket the update. If a crash leaves them unequal, the loader can recognize an interrupted write and consult the log. A base block with a valid signature can therefore belong to an inconsistent primary image. Check the hive and log versions before applying that recovery sequence to a particular set of files.[^source-2]

An explicit key flush also illustrates process attachment. On the ordinary hive path in `NtFlushKey`, the kernel obtains hive rundown protection, drops the KCB and registry locks, attaches to the registry process, calls `CmpFlushHive`, and then detaches and releases rundown protection. Rundown protects the hive's lifetime while the locks are released. A stack sampled in `CmpFlushHive` can therefore show registry-process address-space context even though another process initiated the request. The master-hive branch takes a separate flush-all path. The newer export shows both branches in `nt!NtFlushKey` (`ntoskrnl.exe.26300.10075.c`, lines 1,682,805–1,682,835).[^kernel-build-1]

[Inspecting live hives](../../field-notes/08-the-configuration-manager-registry-hives-and-key-objects/hive-tracking.md)

[^sym-5]: Implementation entry point — `nt!CmpMachineHiveListInitialize`, line 1,851,536 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!CmpMachineHiveListInitialize` (lines 1,893,865–1,893,900).

[^source-2]: David Probert, *NT Registry Implementation*, “Dirty Data” through “Loading (Mounting) a Hive”.

[^kernel-build-1]: Windows 11 x64 decompilation, `ntoskrnl.26200.8737.c`, `nt!NtFlushKey` (line 1,789,314).
