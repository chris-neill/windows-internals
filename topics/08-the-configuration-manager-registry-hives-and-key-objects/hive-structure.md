# Hive structure

[Chapter 08 — The Configuration Manager, Registry Hives, and Key Objects](../../08-the-configuration-manager-registry-hives-and-key-objects.md)

A hive's base block begins with the regf signature and contains versioning and recovery information. Bins follow the base block. Each bin occupies a multiple of the allocation granularity and contains cells of varying sizes. Key nodes, key values, security records, and subkey indexes refer to one another through cell indexes. Following a subkey thus requires interpreting a cell according to its record type.[^sym-4]

For the live lookup, `CmpFindValueByName` delegates the key's value list and the requested name to a lookup helper. The helper has distinct paths for obtaining flat or paged cells and comparing names. This is the in-memory counterpart of the on-disk walk below: an index identifies a hive cell, and the hive implementation supplies access to its current contents.[^nt-evidence-1]

**Pseudocode** · `nt!CmpFindNameInListWithStatus`, `ntoskrnl.26200.8737.c`, lines 1,360,401–1,360,522

```text
for each cell_index in the key’s value list:
    if hive uses flat cells:
        value = HvpGetCellFlat(hive, cell_index)
    else:
        value = HvpGetCellPaged(hive, cell_index)
    match = compare stored and requested names using their respective encodings
    release the cell using the corresponding flat or paged path
    if match:
        output_cell = cell_index
        return STATUS_SUCCESS
output_cell = invalid_cell_index
return STATUS_OBJECT_NAME_NOT_FOUND
```

The in-memory hive descriptor distinguishes stable storage from volatile storage. When a cell is freed, its space can be reused or split to satisfy another allocation. Logs associated with a persistent hive support recovery across interrupted writes. The presence of a key in live memory alone says little about which version of it has reached the primary file.

A named value lookup illustrates the on-disk references. Starting at the key-node cell, the reader obtains the number of values and the index of the value-list cell. That list contains cell indexes for value records. Matching a record's name selects its type, length and data representation. Small payloads can reside in the value record itself, whereas others require a separate data cell. A cell index identifies a location in hive storage, so dereferencing it as a kernel pointer skips the hive's mapping step.[^source-1]

| Question during value lookup | Representation to examine |
| --- | --- |
| Which persistent image and bin contain the record? | Hive base block (`HBASE_BLOCK`), bin header (`HBIN`) and cell index (`HCELL_INDEX`) |
| Which value records belong to this key? | The `CM_KEY_NODE` value count and list of value-cell indexes |
| How are these bytes represented? | The selected `CM_KEY_VALUE` type, encoded length and inline or external data representation |

![A key node points to a list of value-cell indexes. The selected vk record carries inline bytes or refers to separately stored data.](../../img/hive-value-storage.svg)

[REGF format, value key and data](https://github.com/libyal/libregf/blob/main/documentation/Windows%20NT%20Registry%20File%20%28REGF%29%20format.asciidoc)

[Stable and volatile hive storage](../../field-notes/08-the-configuration-manager-registry-hives-and-key-objects/hive-structure.md)

[^sym-4]: Implementation entry point — `nt!HvpGetCellPaged`, line 1,367,820 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!HvpGetCellPaged` (lines 1,360,696–1,360,715).

[^nt-evidence-1]: `ntoskrnl.26200.8737.c`, `nt!CmpFindValueByName` (line 1,358,791), `nt!CmpFindNameInListWithStatus` (line 1,360,342). See also `ntoskrnl.exe.26300.10075.c`, `nt!CmpFindValueByName` (lines 1,422,248–1,422,261).

[^source-1]: David Probert, *NT Registry Implementation*, “Cell” and “Example – value lookup”.
