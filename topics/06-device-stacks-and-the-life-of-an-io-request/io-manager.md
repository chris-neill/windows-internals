# I/O Manager

[Chapter 06 — Device Stacks and the Life of an I/O Request](../../06-device-stacks-and-the-life-of-an-io-request.md)

The I/O Manager translates requests into operations that participating drivers understand. A request can start with a user handle, resolve to a file object, and reach the device stack through that open instance. The manager supplies shared representations for the request and its completion, while the file system or device driver supplies the operation's meaning.[^sym-1]

Begin with the request's file object, target device and operation. When an IRP exists, its stack locations connect the operation to participating drivers. Cached or fast I/O can satisfy some operations without a matching ordinary IRP.

[^sym-1]: Implementation entry point — `nt!IopCreateFile`, line 1,550,496 in `ntoskrnl.26200.8737.c`.
