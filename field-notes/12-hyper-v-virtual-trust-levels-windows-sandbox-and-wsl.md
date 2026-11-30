# Field notes — Hyper-V, Virtual Trust Levels, Windows Sandbox, and WSL

[Read the chapter](../12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl.md)

**Build and component scope.** The normal kernel exposes Hyper-V discovery, VTL transitions and the pico-provider interface. The secure kernel, hypervisor, Sandbox host components and WSL 2 guest require their own evidence.

## Field notes

<a id="trustlet"></a>

- [Querying the secure-process flag](12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/trustlet.md)

<a id="hypervisor-debug"></a>

- [Historical serial hypervisor debugging setup](12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/hypervisor-debug.md)

<a id="windows-sandbox"></a>

- [A Sandbox configuration example](12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/windows-sandbox.md)

<a id="drawbridge"></a>

- [Drawbridge bootstrap sequence](12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/drawbridge.md)

<a id="wsl"></a>

- [Identifying a WSL 1 trace](12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/wsl.md)

<a id="sfape-enclave"></a>

- [Following an LSA host call into a VBS enclave](12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/sfape-enclave.md)
