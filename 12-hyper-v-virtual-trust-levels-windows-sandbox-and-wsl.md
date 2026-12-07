# Hyper-V, Virtual Trust Levels, Windows Sandbox, and WSL

[Contents](README.md)

Windows uses hardware virtualization for several distinct isolation boundaries. A guest can run its own kernel. Within a partition, virtual trust levels can protect selected code and data from the ordinary kernel. An isolated user-mode component relies on that trust boundary, while Windows Sandbox provides an environment with a separate kernel.

<a id="interpreting-the-linux-subsystem-diagrams"></a>

### Where did a Linux file read execute?

How much of a Linux file read can you follow from a Windows capture? That depends on which version of WSL the distribution uses. Under WSL 1, a pico thread and its provider’s dispatch routine connect a Linux system call to work in the Windows kernel. For WSL 2, suppose a Linux thread reads `/home/alex/input.dat` on the distribution’s ext4 filesystem. A guest syscall trace can identify the thread, show which file descriptor its open returned, and report how many bytes its subsequent read obtained. If the guest satisfies the read from its page cache, that read needs no virtual-disk I/O. If the guest fetches data from disk, a Windows file-I/O trace may show reads against the distribution’s `ext4.vhdx`. The host record identifies the virtual disk. Its timestamp alone cannot establish which Linux file or syscall caused the read. [WSL 2 virtual disks](https://learn.microsoft.com/en-us/windows/wsl/wsl2-mount-disk)

The [WSL diagrams](topics/12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/wsl.md) show the WSL 1 route.[^nt-evidence-3] [Microsoft’s architecture comparison](https://learn.microsoft.com/en-us/windows/wsl/compare-versions)

## In this chapter

<a id="hypervisor"></a>

- [Hypervisor](topics/12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/hypervisor.md)

<a id="virtual-secure-mode"></a>

- [Virtual secure mode](topics/12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/virtual-secure-mode.md)

<a id="secure-call-dispatch"></a>

- [Following an NT secure call into VTL1](topics/12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/secure-call-dispatch.md)

<a id="trustlet"></a>

- [Trustlet](topics/12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/trustlet.md)

<a id="hypervisor-debug"></a>

- [Hypervisor debug](topics/12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/hypervisor-debug.md)

<a id="windows-sandbox"></a>

- [Windows sandbox](topics/12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/windows-sandbox.md)

<a id="drawbridge"></a>

- [Drawbridge](topics/12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/drawbridge.md)

<a id="pico-process"></a>

- [Pico process](topics/12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/pico-process.md)

<a id="pico-provider"></a>

- [Pico provider](topics/12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/pico-provider.md)

<a id="wsl"></a>

- [WSL](topics/12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/wsl.md)

[Field notes and listings](field-notes/12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl.md)

[^nt-evidence-3]: `ntoskrnl.26200.8737.c`, `nt!PspCreatePicoProcess` (line 1,164,163), `nt!PsRegisterPicoProvider` (line 1,164,122), `nt!PsPicoSystemCallDispatch` (line 1,826,301). See also `ntoskrnl.exe.26300.10075.c`, `nt!PsPicoSystemCallDispatch` (lines 1,865,803–1,865,813).
