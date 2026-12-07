# Hypervisor

[Chapter 12 — Hyper-V, Virtual Trust Levels, Windows Sandbox, and WSL](../../12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl.md)

Hyper-V places a hypervisor beneath [Windows](../01-windows-architecture-and-the-system-call-path/windows-overview.md) partitions. The root partition provides management and much of the physical-device infrastructure, while child partitions run guest operating systems. Enlightened kernels can cooperate with the hypervisor for operations such as interrupt handling and timing. A guest kernel transition stays within the guest unless the operation also requires hypervisor intervention.[^sym-1]

In the 26200.8737 x64 export, the kernel’s interface query first tests for a hypervisor. When the test succeeds, `HviGetHypervisorInterface` reads CPUID leaf 0x40000001; otherwise it clears the output. The returned value identifies the interface exposed to the guest. Which physical CPU actually ran a virtual processor during an interval requires scheduler evidence from the appropriate partition or hypervisor.[^nt-evidence-1]

**Pseudocode** · `nt!HviGetHypervisorInterface`, `ntoskrnl.26200.8737.c`, lines 985,834–985,847

```text
if HviIsAnyHypervisorPresent():
    registers = cpuid(0x40000001)
    output = [registers.eax, registers.ebx, registers.ecx, registers.edx]
else:
    output = [0, 0, 0, 0]
```

In the 26300.10075 export, the recovered body for `HviGetHypervisorInterface` shows a call to the presence helper but no output stores. The helper shows the CPUID instructions, and the decompiler marks both routines as nonreturning. This export alone cannot verify the returned registers or the failure output for that build. See `ntoskrnl.exe.26300.10075.c`, `nt!HviIsAnyHypervisorPresent` (lines 618,659–618,669) and `nt!HviGetHypervisorInterface` (lines 1,003,112–1,003,115).

![Hyper-V partitions and device services](../../img/hv_architecture.svg)

A partition has its own guest-physical address space and virtual processors. The hypervisor schedules each virtual processor on a logical processor. Hyper-V also exposes a synthetic interrupt controller (SynIC) per virtual processor. A synthetic interrupt can notify the guest that a message or event is available, after which the guest handler consumes the corresponding state. This gives a trace three separate identities to track during notification delivery: the target partition, the target virtual processor and the logical processor executing it at that instant.[^source-1]

On x64, discovering the hypervisor and discovering a particular interface are separate steps. The hypervisor-present CPUID bit tells a guest to look for hypervisor leaves. The interface leaf can then advertise the Microsoft-compatible `Hv#1` contract, and feature leaves describe available capabilities. A guest that uses a SynIC event flag should treat it as a pending indication. Repeated signals can set an already-set bit, so the event flag cannot count outstanding work. The shared queue or protocol state must supply that information.[^source-3]

Record partition and virtual-processor identity alongside any host logical processor reported by the trace. A VP can execute on different logical processors over time. A guest stack alone does not account for intervals when that VP was unscheduled.

[^sym-1]: NT initialization of boot-processor hypercall pages — `nt!HvlpSetupBootProcessorEarlyHypercallPages`, line 797,169 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!HvlpSetupBootProcessorEarlyHypercallPages` (lines 804,691–804,719).

[^nt-evidence-1]: `ntoskrnl.26200.8737.c`, `nt!HviGetHypervisorInterface` (line 985,832), `nt!HviIsAnyHypervisorPresent` (line 603,284).

[^source-1]: Microsoft, *Hypervisor Top-Level Functional Specification*, v6.0b, “Virtual Processors” and “Synthetic Interrupt Controller”.

[^source-3]: Microsoft, *Requirements for Implementing the Microsoft Hypervisor Interface*, “Hypervisor and Microsoft Hypervisor Interface Discovery”; *Hypervisor Top-Level Functional Specification*, v6.0b, §11.5.
