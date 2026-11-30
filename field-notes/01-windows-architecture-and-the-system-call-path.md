# Field notes — Windows Architecture and the System Call Path

[Read the chapter](../01-windows-architecture-and-the-system-call-path.md)

**Build and component scope.** The x64 kernel provides the service and exception paths and maps the API-set schema. User-mode import resolution belongs to the loader. The Windows 7 loader example and the x86 service-entry details apply to those environments.

## Field notes

<a id="minwin"></a>

- [Walking an API-set namespace](01-windows-architecture-and-the-system-call-path/minwin.md)

<a id="windows-api"></a>

- [Calling conventions in 32-bit traces](01-windows-architecture-and-the-system-call-path/windows-api.md)

<a id="ssdt-dispatch"></a>

- [Service entry registers on x86 and x64](01-windows-architecture-and-the-system-call-path/ssdt-dispatch.md)

<a id="exception-handling"></a>

- [Architecture-specific exception data](01-windows-architecture-and-the-system-call-path/exception-handling.md)

<a id="kuser-shared-data"></a>

- [Shared-data addresses on x64](01-windows-architecture-and-the-system-call-path/kuser-shared-data.md)

<a id="etw-aggregated-report"></a>

- [Following an ETW input into an aggregate report](01-windows-architecture-and-the-system-call-path/etw-aggregated-report.md)
