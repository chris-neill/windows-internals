# Object subheader

[Chapter 02 — The Object Manager, Namespaces, and Handles](../../02-the-object-manager-namespaces-and-handles.md)

Optional headers preceding the common header hold information such as an object's name, quota charge, or creator. Earlier layouts locate these headers by offset. On builds with `InfoMask`, decode the mask before interpreting adjacent memory as `OBJECT_HEADER_NAME_INFO` or `OBJECT_HEADER_QUOTA_INFO`. An unnamed object may lack a name header.[^sym-4]

**Pseudocode** · `nt!ObQueryNameInfo`, `ntoskrnl.26200.8737.c`, lines 1,624,933–1,624,938

```text
header = common_header_for(object)
mask = header.InfoMask
if (mask & 0x02) == 0:
    return NULL
offset = ObpInfoMaskToOffset[mask & 0x03]
return address(header) - offset
```

[Locating optional header data](../../field-notes/02-the-object-manager-namespaces-and-handles/object-subheader.md)

[^sym-4]: Locating optional name information — `nt!ObQueryNameInfo`, line 1,624,928 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!ObQueryNameInfo` (lines 1,664,663–1,664,674).
