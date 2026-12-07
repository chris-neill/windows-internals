# Virtual secure mode

[Chapter 12 — Hyper-V, Virtual Trust Levels, Windows Sandbox, and WSL](../../12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl.md)

Virtual secure mode uses virtual trust levels to create an isolation boundary within a partition. Ordinary Windows kernel execution occurs in VTL0, while VTL1 can host the secure kernel and isolated services. [Hypervisor](hypervisor.md)-enforced memory access rules allow the higher trust level to protect selected pages even from the ordinary kernel.[^sym-2] [Hypervisor specification, Virtual Secure Mode](https://learn.microsoft.com/en-us/virtualization/hyper-v-on-windows/tlfs/vsm)

`VslQueryVirtualMemory` builds a request for `VslpEnterIumSecureMode`. The latter contains the normal-kernel transition into VTL1 and return-side processing. A stack at this boundary identifies a request into the secure environment. Verification of the service's internal decisions requires the secure kernel or evidence from that trust level.[^nt-evidence-2]

In build 26300.10075, `nt!VslIsSecureKernelRunning` returns the kernel’s `VslVsmEnabled` flag (`ntoskrnl.exe.26300.10075.c`, lines 641,837–641,840). The flag describes system state. To place a specific operation at the trust boundary, inspect the transition on that thread.

Memory integrity uses virtualization-based security to isolate kernel code-integrity checks. Executable kernel pages must pass those checks before becoming executable and are protected against writes. [Memory integrity](https://learn.microsoft.com/en-us/windows/security/hardware-security/enable-virtualization-based-protection-of-code-integrity)

![Virtual trust levels within a partition](../../img/vsm-arch.svg)

When reading a stack from an isolated user-mode component, ask two questions about each frame. Which trust level owns the memory, and at what processor privilege did the code run? A call from an isolated application into the secure kernel changes privilege within VTL1. A request from ordinary Windows into the secure kernel crosses from VTL0 to VTL1. A normal-kernel dump can expose the caller of the latter while leaving the secure side unobserved.

[Following an LSA host call into a VBS enclave](../../field-notes/12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/sfape-enclave.md)

[Interpreting firmware verification, TPM measurements and Windows VBS status](../10-access-tokens-integrity-policy-and-platform-protection/secure-boot.md#what-the-running-system-can-report-about-boot)

[Following an NT secure call into VTL1](secure-call-dispatch.md)

[^sym-2]: Checking secure-kernel presence from NT — `nt!VslIsSecureKernelRunning`, line 625,835 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!VslIsSecureKernelRunning` (lines 641,837–641,840).

[^nt-evidence-2]: `ntoskrnl.26200.8737.c`, `nt!VslQueryVirtualMemory` (line 615,790), `nt!VslpEnterIumSecureMode` (line 392,903). See also `ntoskrnl.exe.26300.10075.c`, `nt!VslQueryVirtualMemory` (lines 631,156–631,176).
