# Working-set structures in older symbols

[Field notes — Virtual Address Spaces, Paging, and Memory Allocation](../05-virtual-address-spaces-paging-and-memory-allocation.md)

Start at `EPROCESS.Vm` in a process dump with matching types. Historical symbols include `MMSUPPORT` for working-set management and `MMWSL` for the working-set list. Session working sets have their own session-space context.

[Chapter discussion — Working set](../../topics/05-virtual-address-spaces-paging-and-memory-allocation/working-set.md)

**Build and component scope.** Kernel routines can establish fault handling, mapping and MDL behavior. The depicted x86 address splits, earlier PFN encodings and classic user-mode heap belong to their respective architectures or implementations.
