# Architecture-specific exception data

[Field notes — Windows Architecture and the System Call Path](../01-windows-architecture-and-the-system-call-path.md)

For an x64 image, the exception directory typically points into `.pdata`, where `RUNTIME_FUNCTION` entries locate unwind information. In older x86 images built with SafeSEH, inspect the load-configuration directory for the exception-handler table instead.

[Chapter discussion — Exception handling](../../topics/01-windows-architecture-and-the-system-call-path/exception-handling.md)

**Build and component scope.** The x64 kernel provides the service and exception paths and maps the API-set schema. User-mode import resolution belongs to the loader. The Windows 7 loader example and the x86 service-entry details apply to those environments.
