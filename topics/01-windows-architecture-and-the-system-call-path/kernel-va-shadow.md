# Kernel virtual address shadow

[Chapter 01 — Windows Architecture and the System Call Path](../../01-windows-architecture-and-the-system-call-path.md)

On an x64 system using kernel virtual address (KVA) shadow, a system call from a process with a shadowed address space involves two transitions. The CPU enters kernel mode when it executes `SYSCALL`. The entry code then changes which page tables the CPU uses. Between those steps the CPU already has kernel privilege, but most kernel addresses still have no translation. Removing those mappings while user code runs is how Windows mitigates Meltdown.[^design]

| Point on the x64 entry path | CPU privilege | Active page-table root | Example of reachable code |
| --- | --- | --- | --- |
| Immediately before `SYSCALL` | User | User | The caller’s system-call stub |
| First instruction at `KiSystemCall64Shadow` | Kernel | User | The supervisor-only entry code mapped under the user root |
| After the entry code loads the kernel root into `CR3` | Kernel | Kernel | The transition code continues at the same virtual address. The ordinary service dispatcher is now reachable. |

### Following a system call across the switch

The process has two page-table roots. The user root maps its user pages and a small set of supervisor-only pages needed to enter and leave the kernel. The kernel root also maps the rest of kernel space. Both roots describe the same process. Loading a different root into `CR3` can therefore change what an instruction can address while the same thread continues running.[^design]

For a 64-bit system call, the CPU takes its entry address from `IA32_LSTAR`. The shadow entry code must already be mapped under the user root for the first instruction fetch to succeed. On entry, `SWAPGS` makes kernel per-processor data addressable through GS. The entry code obtains the kernel root from data mapped in the restricted view and loads `CR3`. The next instruction still executes because the transition code occupies the same virtual address in both views. The thread’s kernel stack and the ordinary service dispatcher are now accessible. On return to user mode, the exit code restores the user root while still executing in the shared transition mapping.[^tran][^design]

Interrupt entry has a related stack constraint. For an interrupt from user mode where hardware pushes a machine frame, a mapped per-processor transition stack can receive that frame. After switching roots, the entry code can copy it to the current thread’s kernel stack. The x64 `SYSCALL` instruction does not push that frame. Its entry code establishes the kernel stack explicitly.[^design]

### Reading the mappings and entry symbols

Minh Tran compared the two views on Windows 7 x64 kernel **6.1.7601.24000**. In his debugger readings, the page containing `nt!KiSystemCall64Shadow` was mapped through `UserDirectoryTableBase`, while the page containing the service implementation `nt!NtOpenProcess` had no translation through that root. The comparison explains how the processor can enter the kernel before it can fetch instructions from the requested service. When interpreting a [page-table walk](../05-virtual-address-spaces-paging-and-memory-allocation/virtual-address-translation.md), record the process and the root used for the walk. A symbol can resolve to a virtual address in either view.[^tran]

In the Windows 11 x64 build 26200.8737 decompilation, `nt!KiInitializeBootStructures` selects `KiSystemCall64Shadow` when `KiKvaShadow` is set and writes the selected address to `IA32_LSTAR` (MSR `0xC0000082`). That write identifies the configured entry. To follow the instructions executed on a particular machine, resolve that processor’s LSTAR value with symbols for its kernel build.[^build]

**Pseudocode** · `nt!KiInitializeBootStructures`, `ntoskrnl.26200.8737.c`, lines 1,902,885–1,902,912

```text
entry64 = KiSystemCall64
if processor.Number == 0:
    KiEnableKvaShadowing(...)
if KiKvaShadow:
    entry64 = KiSystemCall64Shadow
write_msr(IA32_LSTAR, address(entry64))
```

Changing roots also affects the translation lookaside buffer (TLB), which caches address translations. Where Windows enables the process-context identifier (PCID) optimization, tagged translations can survive a root switch. To check a running system, Microsoft’s SpeculationControl report exposes `KVAShadowWindowsSupportEnabled` for the mitigation and `KVAShadowPcidEnabled` for the optimization. [Microsoft’s guide to the reported fields](https://support.microsoft.com/help/4074629)

[^tran]: Minh Tran, [A Deep Dive Analysis of Microsoft’s Kernel Virtual Address Shadow Feature](https://www.fortinet.com/blog/threat-research/a-deep-dive-analysis-of-microsoft-s-kernel-virtual-address-shadow-feature), especially figures 3, 8, and 11–14.

[^design]: Ken Johnson, [KVA Shadow: Mitigating Meltdown on Windows](https://www.microsoft.com/en-us/msrc/blog/2018/03/kva-shadow-mitigating-meltdown-on-windows), sections on address spaces and trap handling.

[^build]: `ntoskrnl.26200.8737.c`, `nt!KiInitializeBootStructures`, shadow-entry selection and MSR writes at lines 1,902,892–1,902,912. See also `nt!KiEnableKvaShadowing` at line 1,904,778.
