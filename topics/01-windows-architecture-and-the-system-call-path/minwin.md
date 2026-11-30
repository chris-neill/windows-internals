# MinWin

[Chapter 01 — Windows Architecture and the System Call Path](../../01-windows-architecture-and-the-system-call-path.md)

MinWin was an effort to identify a core of Windows components that could operate with a well-defined set of dependencies. That work helps explain why the DLL named in an application's import table can differ from the DLL that supplies the implementation. KernelBase hosts many base API implementations, while API sets give callers logical contracts that the loader resolves to host modules.

In the 26200.8737 kernel, mapping the schema is a process-creation responsibility. `MmMapApiSetView` selects a section using the destination process's server silo, maps a read-only view into that process and publishes the base in its process environment. The kernel supplies the map. The subsequent choice of a host for an individual import belongs to the user-mode loader. The Windows 7 mapping example describes that older loader and schema.[^nt-evidence-1]

[Walking an API-set namespace](../../field-notes/01-windows-architecture-and-the-system-call-path/minwin.md)

Consider an import of `CloseHandle` on Windows 7. An application can import it from Kernel32, yet the implementation resides in KernelBase. The handle API set in that release has a default host of Kernel32 and an importer-specific mapping to KernelBase for Kernel32 itself. Resolving that second import gets the caller to the implementation without sending Kernel32 back to its own stub. To reconstruct the call from an import table, keep the importing module alongside the contract name when consulting the schema.[^source-1]

The import descriptor identifies the contract. On builds that expose it in symbols, `PEB.ApiSetMap` identifies the process's schema. The module list shows the host after loading.

[^nt-evidence-1]: `ntoskrnl.26200.8737.c`, `nt!MmMapApiSetView` (line 1,451,394).

[^source-1]: Geoff Chappell, *API-MS-Win-Core-Handle-L1-1-0*, “Schema Redirection”.
