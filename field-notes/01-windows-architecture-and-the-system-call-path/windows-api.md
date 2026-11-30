# Calling conventions in 32-bit traces

[Field notes — Windows Architecture and the System Call Path](../01-windows-architecture-and-the-system-call-path.md)

On x86, Windows headers typically use `WINAPI` for fixed-argument functions and `WINAPIV` for variadic functions. These expand to different calling conventions on that architecture. Check the prototype before interpreting argument cleanup in a 32-bit trace.

[Chapter discussion — Windows API](../../topics/01-windows-architecture-and-the-system-call-path/windows-api.md)

**Build and component scope.** The x64 kernel provides the service and exception paths and maps the API-set schema. User-mode import resolution belongs to the loader. The Windows 7 loader example and the x86 service-entry details apply to those environments.
