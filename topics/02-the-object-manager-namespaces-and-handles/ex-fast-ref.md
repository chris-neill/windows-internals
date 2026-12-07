# Ex fast ref

[Chapter 02 — The Object Manager, Namespaces, and Handles](../../02-the-object-manager-namespaces-and-handles.md)

An EX_FAST_REF combines an aligned object pointer with a small reserve of references in the otherwise unused low-order bits. The layouts in these notes reserve three bits on x86 and four on x64. Operations such as ObFastDereferenceObject can replenish that local reserve without updating the object's shared reference count on every release.[^sym-6]

The low-bit count belongs to this slot. The object's overall pointer count is in the object header.

[^sym-6]: Implementation entry point — `nt!ObFastReferenceObject`, line 460,652 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!ObFastReferenceObject` (lines 471,368–471,419).
