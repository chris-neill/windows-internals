# Object namespace

[Chapter 02 — The Object Manager, Namespaces, and Handles](../../02-the-object-manager-namespaces-and-handles.md)

Object directories organize names hierarchically. A symbolic link can redirect lookup, and a type's parse procedure can consume the rest of a path. A drive-letter path illustrates both mechanisms: a DOS-device link selects a device, after which the [file system](../07-file-objects-volume-mounts-caching-and-oplocks/file-system.md) interprets directories and filenames on its volume. The volume's directories belong to a different namespace from the Object Manager directory containing the link.

Lookup and name reconstruction run in opposite directions. During lookup, `ObpLookupObjectName` can follow a symbolic link or enter the I/O Manager's device parser. Given an existing object, `ObQueryNameStringMode` can instead invoke a type-specific name query, including a registry-key or file-object query. Consequently the name reported for an existing object need not preserve the symbolic link or spelling the opener used.[^nt-evidence-1]

**Does an existing handle still identify the object currently bound to its name?** In my Texas Cyber Summit 2023 demonstration, I used a named section. To reason about the demonstration, call the section referenced by the old handle A. Call the section reached by a later lookup in the same namespace B. These labels leave open whether the two references identify the same object. Inspect the old handle in its owning process and compare its referenced section object with the object reached by the fresh lookup. Equal pointers identify one live section. Different pointers establish that the old handle and the fresh lookup identify distinct sections. Dating the change requires an earlier observation that ties A to that name. [Texas Cyber Summit 2023, slides 19–26](https://github.com/chris-neill/txcyber2023/blob/3887e45b7bd7a567b01493cae1d9d54a33d6462e/slides/presentation.pdf#page=19)

The object type matters when applying this test. Independent opens of two [hard-link names](../07-file-objects-volume-mounts-caching-and-oplocks/file-names-hard-links-and-junctions.md) can produce distinct `FILE_OBJECT` instances for the same file. Comparing those pointers alone would therefore give a misleading answer about a pathname change. For a device open, follow the [named device, file object and create request](../07-file-objects-volume-mounts-caching-and-oplocks/vpb.md) separately.

Opening a path such as `\Device\HarddiskVolume1\logs\boot.txt` crosses a naming boundary. The Object Manager walks directory entries until it reaches the named device. The device type's parse procedure receives the remaining name and the open context. I/O processing then asks the mounted file system to resolve the directories and file on the volume. This explains why the volume device can appear in an Object Manager directory listing even though its files are visible only through file-system enumeration.[^source-1]

At a device name, separate the object-directory prefix from the suffix passed to the device parse procedure. An object-directory listing can confirm the named device. A file-system create trace supplies the later result for the suffix.

[Directories to inspect in the Object Manager namespace](../../field-notes/02-the-object-manager-namespaces-and-handles/object-namespace.md)

A program can encode a PID in an object name. The [Flame mutex example](../04-interrupts-deferred-execution-and-synchronization/mutex.md#what-a-pid-in-a-mutex-name-identifies) shows how to distinguish that label from the processes holding handles and the thread owning the mutex.

[^nt-evidence-1]: `ntoskrnl.26200.8737.c`, `nt!ObpLookupObjectName` (line 1,404,413), `nt!ObQueryNameStringMode` (line 1,547,979).

[^source-1]: David Probert, *Object Manager*, “Object Manager lookups” and “IopParseDevice”.
