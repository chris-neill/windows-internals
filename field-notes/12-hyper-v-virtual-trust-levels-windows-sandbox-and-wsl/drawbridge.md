# Drawbridge bootstrap sequence

[Field notes — Hyper-V, Virtual Trust Levels, Windows Sandbox, and WSL](../12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl.md)

In the historical design, the security monitor started a suspended process containing the bootstrap loader and supplied a parameter block with communication-pipe information. After resume, the library OS initialized its own Win32 environment. A host process stack from this sequence therefore includes work done on behalf of the library OS.

[Chapter discussion — Drawbridge](../../topics/12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/drawbridge.md)

**Build and component scope.** The normal kernel exposes Hyper-V discovery, VTL transitions and the pico-provider interface. The secure kernel, hypervisor, Sandbox host components and WSL 2 guest require their own evidence.
