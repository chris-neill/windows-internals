# Reading a volume snapshot

[Chapter 07 — File Objects, Volume Mounts, Caching, and Oplocks](../../07-file-objects-volume-mounts-caching-and-oplocks.md)

Suppose a block contains A when a snapshot is taken. A write to the live volume replaces A with B. To return A on a later snapshot read, the driver can save the block’s old contents before forwarding the write. The C below models a single block in memory. The caller serializes operations on the block and splits a write that spans blocks into separate byte ranges.

### Before the live write

The live and saved buffers each hold a full block. The caller supplies the bytes for the portion being changed and their offset within the block. If that portion is already identical, the block can still be reconstructed from the live data. On the first change, both copies must happen in the order shown.

```c
#include <stdbool.h>
#include <stddef.h>
#include <string.h>

enum { BLOCK_BYTES = 4096 };

typedef struct {
    bool present;
    unsigned char bytes[BLOCK_BYTES];
} BLOCK_COPY;

bool WriteLiveBlock(unsigned char live[BLOCK_BYTES], BLOCK_COPY *saved,
                    size_t offset, const unsigned char *input, size_t length)
{
    if (offset > BLOCK_BYTES || length > BLOCK_BYTES - offset)
        return false;
    if (length == 0 || memcmp(live + offset, input, length) == 0)
        return true;

    if (!saved->present) {
        memcpy(saved->bytes, live, BLOCK_BYTES);
        saved->present = true;
    }
    memcpy(live + offset, input, length);
    return true;
}
```

Even a one-byte change saves the whole block. Once `saved->present` is set, subsequent live writes leave that first copy intact. In a driver that obtains `live` through a volume read, the read must succeed and return the full block before this function can use its contents. Here the complete resident buffer is an input.

### Reading through the snapshot device

For a writable snapshot, a write made through the snapshot device can supply a third version of the block. The reader below starts with the live bytes, gives that snapshot-specific write first priority, then searches the saved copies in the order supplied by the caller. For a single snapshot, `stores` contains the one `BLOCK_COPY` used by `WriteLiveBlock`.

```c
void ReadSnapshotBlock(unsigned char result[BLOCK_BYTES],
                       const unsigned char live[BLOCK_BYTES],
                       const BLOCK_COPY *snapshot_write,
                       const BLOCK_COPY *stores, size_t store_count)
{
    memcpy(result, live, BLOCK_BYTES);
    if (snapshot_write != NULL && snapshot_write->present) {
        memcpy(result, snapshot_write->bytes, BLOCK_BYTES);
        return;
    }
    for (size_t i = 0; i < store_count; ++i) {
        if (stores[i].present) {
            memcpy(result, stores[i].bytes, BLOCK_BYTES);
            return;
        }
    }
}
```

In the A-to-B example, follow the same byte in `result` after each copy. The initial copy supplies B. With no snapshot-specific write, the matching saved block supplies A. If neither lookup finds a copy, the live bytes remain in the result.

Now suppose the live byte changes back from B to A. The first write saved A and set `saved->present`. The second write leaves that copy intact. Both reads now return A, just as they would if the live byte had stayed A throughout. For a snapshot that began with an empty store, inspecting `saved->present` distinguishes those two histories in this example. Comparing the final bytes alone cannot.

The `present` flag answers whether a store can supply this block. The [volume allocation bitmap](volume-allocation-bitmap.md) answers whether a cluster was allocated when queried.

[Which callbacks see a filter-generated read?](../../field-notes/07-file-objects-volume-mounts-caching-and-oplocks/file-system-filter.md)

