# Key control block

[Chapter 08 — The Configuration Manager, Registry Hives, and Key Objects](../../08-the-configuration-manager-registry-hives-and-key-objects.md)

When the Configuration Manager parses a key name, it can reuse a cached key control block (KCB). The KCB holds lookup information, flags, and the key node's hive and cell index. Individual key-body objects can refer to the same KCB.[^sym-6]

The registry callback helper `CmCallbackGetKeyObjectIDEx` has paths that construct a name using cached KCB name blocks or key nodes. A name delivered to an observer is thus an interpreted registry path. The key object's address, the key identity returned by the helper, and the hive cell index are different values with different uses.[^nt-evidence-2]

```mermaid
flowchart TD
    A["Handle from first open"] --> B["Key body A"]
    D["Handle from second open"] --> E["Key body B"]
    B --> K["Shared key control block"]
    E --> K
    K -->|Hive and cell index| N["Key node in that hive"]
```

The figure follows two independent opens of the same key. The final edge identifies the node by its location within a hive. On build 26200.8737, `CmpCreateKeyControlBlock` and `CmCallbackGetKeyObjectIDEx` are entry points for following the cached identity and name lookup.[^sym-6][^nt-evidence-2]

For two handles to the same key, compare their key bodies and then their KCB pointers. The key bodies may differ while the KCB identifies the same hive and cell.

[^sym-6]: Implementation entry point — `nt!CmpCreateKeyControlBlock`, line 1,365,362 in `ntoskrnl.26200.8737.c`.

[^nt-evidence-2]: `ntoskrnl.26200.8737.c`, `nt!CmCallbackGetKeyObjectIDEx` (line 1,374,597).
