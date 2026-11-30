# Window subsystem

[Chapter 11 — Win32k, WOW64, and Side-by-Side Activation](../../11-win32k-wow64-and-side-by-side-activation.md)

The kernel-side windowing [subsystem](subsystem.md) implements USER and GDI services for window management, input, and graphics. [Session](../05-virtual-address-spaces-paging-and-memory-allocation/session-space.md)-specific objects give applications in a session a shared desktop environment. The division among Win32k modules, the compositor, and the graphics kernel varies across Windows generations; identify the target build when following a graphics call beyond the service boundary.[^sym-1]

Correlate a GUI thread's session, window station or desktop where available, and the USER or GDI routine on its stack. A window handle belongs to the windowing object model and cannot be interpreted as an ordinary executive handle-table slot.

[^sym-1]: Implementation entry point — `nt!PsConvertToGuiThread`, line 1,866,843 in `ntoskrnl.26200.8737.c`.
