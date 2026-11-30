# Identifying a WSL 1 trace

[Field notes — Hyper-V, Virtual Trust Levels, Windows Sandbox, and WSL](../12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl.md)

`LxssManager`, `\Device\lxss` and `lxcore.sys` belong to the historical WSL 1 path described here. `LxpTraceSyscall` is a provider-side trace landmark in that implementation. A WSL 2 guest syscall has a different dispatch path.

[Chapter discussion — WSL](../../topics/12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/wsl.md)

**Build and component scope.** The normal kernel exposes Hyper-V discovery, VTL transitions and the pico-provider interface. The secure kernel, hypervisor, Sandbox host components and WSL 2 guest require their own evidence.
