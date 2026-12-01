# Following an ARM64 interrupt from the controller to the ISR

[Interrupts, Deferred Execution, and Synchronization](../../04-interrupts-deferred-execution-and-synchronization.md)

On the Windows ARM64 system Connor McGarr examined, an interrupt from the Arm Generic Interrupt Controller (GICv3) enters a common exception path. At entry Windows still has to determine which source signaled and locate its interrupt service routine (ISR). McGarr follows that decision through the controller registers and the Windows interrupt-line data.

| Observation in McGarr’s disassembly | What it establishes |
| --- | --- |
| Read of `ICC_IAR1_EL1` | The read acknowledges the interrupt and returns its hardware interrupt ID (INTID). That value identifies the source at the controller. |
| Interrupt-line lookup followed by `nt!KiPlayInterrupt` | Windows obtains the software vector from its line state and dispatches at the target IRQL. The vector identifies the Windows interrupt object; IRQL describes the priority at which the processor handles the interrupt. |
| Dispatch through the selected `KINTERRUPT` | Its `ServiceRoutine` identifies the registered handler. If the current stack has insufficient space, the path through `KxSwitchStackAndPlayInterrupt` uses the processor’s ISR stack. |
| Write to `ICC_EOIR1_EL1` on return | Windows reports end of interrupt to the controller for the INTID it handled. |

When examining a stack in `KiPlayInterrupt`, use the vector and interrupt object to identify the handler. To correlate it with the signal at the controller, follow the earlier INTID lookup. The ISR stack switch explains how an interrupt can be handled on the same processor even though its handler’s stack pointer falls outside the interrupted thread’s stack. [McGarr’s GICv3 dispatch reading](https://connormcgarr.github.io/windows-arm64-interrupts/)
