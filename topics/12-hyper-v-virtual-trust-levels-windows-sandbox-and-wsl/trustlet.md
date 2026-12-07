# Trustlet

[Chapter 12 — Hyper-V, Virtual Trust Levels, Windows Sandbox, and WSL](../../12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl.md)

A trustlet is an isolated user-mode process supported by the secure kernel. Its sensitive state lives across a trust boundary from ordinary Windows [processes](../03-process-and-thread-lifecycles-images-and-notifications/process.md), although it still needs carefully defined communication with the normal environment. The isolated LSA design in the figure illustrates why the normal-world service and its isolated component appear as separate participants.[^sym-3]

The normal-side transition routine also contains paths that dispatch work back to ordinary Windows. A single cross-VTL stack is therefore only part of a possible round trip. Pair the direction and service identity with the return-side evidence before attributing work to the trustlet, secure kernel or normal kernel.[^nt-evidence-4]

![Isolated user mode](../../img/uim-architecture.svg)

![LSA isolation across virtual trust levels](../../img/lsass-trustlet-design.svg)

[Querying the secure-process flag](../../field-notes/12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/trustlet.md)

The direction of a call determines which dispatcher sees it. In *Virtual Secure Mode: Communication Interfaces*, Aleksandar Milenkoski traces a system call from isolated user mode into the VTL1 secure kernel on Windows 10 version 1607. The secure kernel can service the request there or delegate supported normal-world work to VTL0. Traffic can also travel in the other direction when the ordinary kernel requests a secure service. A VTL transition identifies a change of trust level. It takes the service direction and dispatch context to tell whether that transition represents delegation, a secure-service request or a return.[^source-2]

Identify the isolated process and its normal-world service partner. A request observed in ordinary LSA identifies its side of the exchange. Conclusions about protected data or secure-side processing need evidence from the corresponding boundary.

[An enclave hosted by an LSA package](../../field-notes/12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/sfape-enclave.md)

[^sym-3]: NT side of secure-process creation — `nt!VslCreateSecureProcess`, line 1,803,743 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!VslCreateSecureProcess` (lines 1,843,622–1,843,634).

[^nt-evidence-4]: `ntoskrnl.26200.8737.c`, `nt!VslpEnterIumSecureMode` (line 392,903).

[^source-2]: Aleksandar Milenkoski, *Virtual Secure Mode: Communication Interfaces*, sections 2–5 (Windows 10 version 1607, x64).
