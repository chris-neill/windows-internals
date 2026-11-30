# WSL

[Chapter 12 — Hyper-V, Virtual Trust Levels, Windows Sandbox, and WSL](../../12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl.md)

In WSL 1, Linux binaries run in [pico processes](pico-process.md) and the provider translates Linux system-call semantics into [Windows](../01-windows-architecture-and-the-system-call-path/windows-overview.md) mechanisms. Its filesystem and interoperability paths bridge two environments with different path, metadata, and process conventions. The diagrams below describe that design. WSL 2 instead runs a Linux kernel inside a managed virtual machine. A Linux system call ordinarily enters that guest kernel, while access to host files or host applications crosses additional interfaces.

The pico-provider and filesystem diagrams describe WSL 1. For WSL 2, use guest instrumentation to observe Linux syscall entry. Host traces can then account for VM scheduling or a subsequent host-facing I/O operation. [Compare WSL versions](https://learn.microsoft.com/en-us/windows/wsl/compare-versions)

![WSL 1 launch and service paths](../../img/wsl-arch.svg)

![Filesystem paths in WSL 1](../../img/wsl-file-system.svg)

![WSL 1 instance control and IPC](../../img/wsl-interop-ipc.svg)

A Linux guest's synthetic device path illustrates what happens after a guest system call has already entered the Linux kernel. A guest storage or network driver can submit a request on a VMBus channel to a service in the root partition. Shared memory carries channel data, while notification tells the receiver to inspect the channel. This gives the host and guest separate points at which to observe the same I/O. The guest's request submission, host-side device work and guest completion can each account for a different part of the elapsed time.[^source-4]

[Identifying a WSL 1 trace](../../field-notes/12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/wsl.md)

[^source-4]: *Hyper-V Internals and LIS*, “LIS Core”.
