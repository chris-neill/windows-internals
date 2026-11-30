# Drawbridge

[Chapter 12 — Hyper-V, Virtual Trust Levels, Windows Sandbox, and WSL](../../12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl.md)

Microsoft's Drawbridge research explored how much of an application's expected operating-system environment could run in a library OS behind a small host interface. The application and library OS execute together in an isolated environment, while the host provides a limited set of underlying services. This work provides historical context for Windows pico processes.

![Drawbridge library OS architecture](../../img/db-architecture.svg)

A host trace sees requests that cross the Drawbridge interface. Calls handled entirely by the library OS require observation inside the isolated environment.

[Drawbridge bootstrap sequence](../../field-notes/12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/drawbridge.md)
