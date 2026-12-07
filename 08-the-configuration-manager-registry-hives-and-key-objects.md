# The Configuration Manager, Registry Hives, and Key Objects

[Contents](README.md)

A path in the registry names a key in a logical tree. Following it into the kernel crosses several representations. A handle refers to a key object, the Configuration Manager uses a key control block to share lookup state, and the hive stores persistent key and value data in cells. These representations have different lifetimes.

<a id="interpreting-a-registry-trace"></a>

### Did the value reach the hive file?

In a registry callback for `RegNtPostSetValueKey`, a successful `REG_POST_OPERATION_INFORMATION.Status` means the Configuration Manager reports that the value write succeeded. Identify the key and the value name in that request. To locate the data, follow the key’s control block to its hive and the key node’s value list to the matching value cell. Writing the hive file is a separate operation. Look for a flush of that hive or examine its recovery data. In an explicit flush, the thread may be attached to the registry process when it calls `nt!CmpFlushHive`. Its address-space context at that instant can therefore differ from the process that requested the flush.[^nt-evidence-1][^kernel-build-1]

## In this chapter

<a id="configuration-manager"></a>

- [Configuration manager](topics/08-the-configuration-manager-registry-hives-and-key-objects/configuration-manager.md)

<a id="registry-structure-logical"></a>

- [Logical registry structure](topics/08-the-configuration-manager-registry-hives-and-key-objects/registry-structure-logical.md)

<a id="registry-views-and-virtualization"></a>

- [Registry views and virtualization](topics/08-the-configuration-manager-registry-hives-and-key-objects/registry-views-and-virtualization.md)

<a id="registry-structure-physical"></a>

- [Registry backing files](topics/08-the-configuration-manager-registry-hives-and-key-objects/registry-structure-physical.md)

<a id="hive-structure"></a>

- [Hive structure](topics/08-the-configuration-manager-registry-hives-and-key-objects/hive-structure.md)

<a id="hive-tracking"></a>

- [Hive tracking](topics/08-the-configuration-manager-registry-hives-and-key-objects/hive-tracking.md)

<a id="key-control-block"></a>

- [Key control block](topics/08-the-configuration-manager-registry-hives-and-key-objects/key-control-block.md)

<a id="cm-callback"></a>

- [CM callback](topics/08-the-configuration-manager-registry-hives-and-key-objects/cm-callback.md)

[Field notes and listings](field-notes/08-the-configuration-manager-registry-hives-and-key-objects.md)

[^nt-evidence-1]: `ntoskrnl.26200.8737.c`, `nt!CmpFindValueByName` (line 1,358,791), `nt!CmpFindNameInListWithStatus` (line 1,360,342). See also `ntoskrnl.exe.26300.10075.c`, `nt!CmpFindValueByName` (lines 1,422,248–1,422,261).

[^kernel-build-1]: Windows 11 x64 decompilation, `ntoskrnl.26200.8737.c`, `nt!NtFlushKey` (line 1,789,314).
