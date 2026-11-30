# Shared-data addresses on x64

[Field notes — Windows Architecture and the System Call Path](../01-windows-architecture-and-the-system-call-path.md)

The user mapping of `KUSER_SHARED_DATA` is at `0x000000007FFE0000`. The familiar kernel mapping is at `0xFFFFF78000000000`. On a build with a separate writable alias, a read from the familiar address does not identify the address used for the update.

[Chapter discussion — KUSER_SHARED_DATA](../../topics/01-windows-architecture-and-the-system-call-path/kuser-shared-data.md)

**Build and component scope.** The x64 kernel provides the service and exception paths and maps the API-set schema. User-mode import resolution belongs to the loader. The Windows 7 loader example and the x86 service-entry details apply to those environments.
