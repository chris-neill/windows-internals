# Power manager

[Chapter 06 — Device Stacks and the Life of an I/O Request](../../06-device-stacks-and-the-life-of-an-io-request.md)

System and device power states describe different scopes. The Power Manager coordinates transitions, while drivers translate a requested device state into hardware actions and account for pending I/O. A device can enter a low-power state while the rest of the system remains active. The power-state diagram is most useful when read with the scope of each transition in mind.[^sym-6]

![System power states](../../img/power-state.svg)

Decode the IRP's power minor function and distinguish system power state from device power state. One system transition can generate multiple device requests. Pending completion in one stack location identifies where to inspect next.

[^sym-6]: Implementation entry point — `nt!PoRequestPowerIrp`, line 390,698 in `ntoskrnl.26200.8737.c`.
