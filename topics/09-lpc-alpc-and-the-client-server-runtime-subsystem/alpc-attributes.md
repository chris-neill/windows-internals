# ALPC attributes

[Chapter 09 — LPC, ALPC, and the Client/Server Runtime Subsystem](../../09-lpc-alpc-and-the-client-server-runtime-subsystem.md)

ALPC_MESSAGE_ATTRIBUTES describes the attribute area supplied with a message. Attributes carry resources or context alongside the inline payload. Decode them in the address space and direction of the operation.

| Message attribute | Structure | Evidence at the receiver |
| --- | --- | --- |
| Context | `ALPC_CONTEXT_ATTR` | Port and message context can correlate a receive with endpoint-specific state. Interpret context values within the endpoint that owns them. |
| Data view | `ALPC_DATA_VIEW_ATTR` | ViewBase and ViewSize describe the local mapping. The inline message can be small even when the view exposes a large range. |
| Security | `ALPC_SECURITY_ATTR` | The message carries security-context information. Inspect the receiving thread separately to establish whether it impersonated. |
| Handle | `ALPC_HANDLE_ATTR` | A handle received by the peer belongs to its handle table. Compare the resolved object and granted access across endpoints. |

In `ALPC_MESSAGE_ATTRIBUTES`, `AllocatedAttributes` describes the available slots and `ValidAttributes` identifies the attributes supplied for this message. An allocated slot may be empty. Check its valid bit for this message.

Allocation and validity are separate even in the helper implementations. `AlpcInitializeMessageAttribute` reports the required buffer size and, for a supplied buffer of sufficient size, writes the requested allocation mask and clears the valid mask. `AlpcGetMessageAttribute` locates a single requested slot from the allocation mask and layout. It does not consult the valid mask. Immediately after initialization a lookup can therefore return a non-null slot pointer even though no attribute is valid yet. On a received message, check the valid bit before interpreting the slot as a delivered resource.[^kernel-build-1]

**Pseudocode** · `nt!AlpcGetMessageAttribute`, `ntoskrnl.26200.8737.c`, lines 518,900–518,903

```text
allocated = header.AllocatedAttributes
if (allocated & requested_bit) == 0 or requested_bit has multiple bits set:
    return NULL
preceding_slots = allocated & mask_of_bits_above(requested_bit)
return address(header) + AlpcGetHeaderSize(preceding_slots)
```

[^kernel-build-1]: Windows 11 x64 decompilation, `ntoskrnl.26200.8737.c`, `nt!AlpcInitializeMessageAttribute` (line 518,907), `nt!AlpcGetMessageAttribute` (line 518,898). See also `ntoskrnl.exe.26300.10075.c`, `nt!AlpcGetMessageAttribute` (lines 534,021–534,027).
