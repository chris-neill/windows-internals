# Hypervisor debug

[Chapter 12 — Hyper-V, Virtual Trust Levels, Windows Sandbox, and WSL](../../12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl.md)

A [hypervisor](hypervisor.md) and its partitions present distinct debugging targets. The historical serial configuration uses a debugger host and a target connected by a null-modem link. On the host, the demultiplexer exposes separate named pipes so the debugger can select the intended target. Transport and tool availability depend on the Windows and debugger versions.

[Historical serial hypervisor debugging setup](../../field-notes/12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/hypervisor-debug.md)

Identify whether the debugger is attached to a guest kernel, the root kernel or the hypervisor. A breakpoint in a guest labels a guest virtual address in that partition. The same address in another target can resolve to unrelated code.
