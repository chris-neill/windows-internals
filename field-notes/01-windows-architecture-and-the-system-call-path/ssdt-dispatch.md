# Service entry registers on x86 and x64

[Field notes — Windows Architecture and the System Call Path](../01-windows-architecture-and-the-system-call-path.md)

On the x64 path, MSR 0xC0000082 holds the system-call entry address. The older x86 SYSENTER path uses MSR 0x176 for its instruction pointer. An x86 INT 2E path instead uses entry 0x2E in the IDT. Match the disassembly and symbols to the entry selected on that system.

[Chapter discussion — SSDT dispatch](../../topics/01-windows-architecture-and-the-system-call-path/ssdt-dispatch.md)

**Build and component scope.** The x64 kernel provides the service and exception paths and maps the API-set schema. User-mode import resolution belongs to the loader. The Windows 7 loader example and the x86 service-entry details apply to those environments.
