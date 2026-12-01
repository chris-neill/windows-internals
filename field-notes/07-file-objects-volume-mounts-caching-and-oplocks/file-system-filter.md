# Recursive I/O on a file-system stack

[Field notes — File Objects, Volume Mounts, Caching, and Oplocks](../07-file-objects-volume-mounts-caching-and-oplocks.md)

A cached operation may enter the file system again for paging I/O. When interpreting nested frames on one thread, check the file object and byte range on each IRP. A lower storage request may describe activity generated while servicing the outer request.

### Which callbacks see a filter-generated read?

A [snapshot filter](../../topics/07-file-objects-volume-mounts-caching-and-oplocks/reading-a-volume-snapshot.md) can generate a read while handling a write. A driver that manages its own ordered callback list can start the generated read at the slot after the filter that requested it. The example shows a synchronous callback walk. A callback returns true when it has handled the read and filled in its result. The final argument supplies the routine that reads from the lower device.

```c
#include <stdbool.h>
#include <stddef.h>

typedef struct {
    unsigned long long offset;
    void *buffer;
    size_t length;
    size_t transferred;
    int status;
} READ_REQUEST;

typedef bool (*READ_CALLBACK)(READ_REQUEST *);
typedef int (*LOWER_READ)(READ_REQUEST *);

int RouteGeneratedRead(READ_REQUEST *read, const READ_CALLBACK *slots,
                       size_t count, size_t origin, LOWER_READ lower)
{
    if (origin >= count)
        return -1;
    for (size_t i = origin + 1; i < count; ++i) {
        if (slots[i] != NULL && slots[i](read))
            return read->status;
    }
    return lower(read);
}
```

The first possible callback index is `origin + 1`. A breakpoint in the originating callback will miss this read. A breakpoint in a later callback can see it, and a breakpoint in the lower read routine fires only if the walk reaches `lower(read)`. That ordering follows from this driver’s loop.

[Chapter discussion — File system filter](../../topics/07-file-objects-volume-mounts-caching-and-oplocks/file-system-filter.md)

**Build and component scope.** The kernel provides Cache Manager, file-system runtime and I/O routing support. NTFS on-disk allocation and file-system-specific state require the corresponding file-system evidence.
