# Windows sandbox

[Chapter 12 — Hyper-V, Virtual Trust Levels, Windows Sandbox, and WSL](../../12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl.md)

Windows Sandbox runs a separate kernel in a lightweight virtual machine. Its dynamic base image combines reusable host operating-system content with sandbox-specific writable state. Sharing eligible immutable pages reduces physical-memory use while preserving a distinct guest environment. The figures illustrate how that separation extends to resource management and graphics virtualization.

![Constructing the sandbox image](../../img/dynamic-host.svg)

![Sandbox memory sharing](../../img/sb-memory-mgmt.svg)

[A Sandbox configuration example](../../field-notes/12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/windows-sandbox.md)

![GPU sharing in Windows Sandbox](../../img/sb-gpu-virt.svg)

Correlate guest and host activity through an explicitly shared resource such as a mapped folder. Guest PIDs and paths are scoped to the guest. A host file event alone does not identify the guest process responsible.
