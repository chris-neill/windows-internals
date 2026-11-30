# Windows Internals

This is a work-in-progress from my Windows internals notes, kernel driver course material, and reverse engineering and debugging work. Published sources are cited where I use them, and include my own Windows kernel decompilations as supporting evidence. Each decompiled source file includes the kernel build number in its filename. The chapters follow requests through the system, identify the structures involved, and explain what you can see in a trace or kernel dump. The named-object and device-routing examples come from my [Texas Cyber Summit 2023 presentation](https://github.com/chris-neill/txcyber2023).

## Chapters

1. [Windows Architecture and the System Call Path](01-windows-architecture-and-the-system-call-path.md)
2. [The Object Manager, Namespaces, and Handles](02-the-object-manager-namespaces-and-handles.md)
3. [Process and Thread Lifecycles, Images, and Notifications](03-process-and-thread-lifecycles-images-and-notifications.md)
4. [Interrupts, Deferred Execution, and Synchronization](04-interrupts-deferred-execution-and-synchronization.md)
5. [Virtual Address Spaces, Paging, and Memory Allocation](05-virtual-address-spaces-paging-and-memory-allocation.md)
6. [Device Stacks and the Life of an I/O Request](06-device-stacks-and-the-life-of-an-io-request.md)
7. [File Objects, Volume Mounts, Caching, and Oplocks](07-file-objects-volume-mounts-caching-and-oplocks.md)
8. [The Configuration Manager, Registry Hives, and Key Objects](08-the-configuration-manager-registry-hives-and-key-objects.md)
9. [LPC, ALPC, and the Client/Server Runtime Subsystem](09-lpc-alpc-and-the-client-server-runtime-subsystem.md)
10. [Access Tokens, Integrity Policy, and Platform Protection](10-access-tokens-integrity-policy-and-platform-protection.md)
11. [Win32k, WOW64, and Side-by-Side Activation](11-win32k-wow64-and-side-by-side-activation.md)
12. [Hyper-V, Virtual Trust Levels, Windows Sandbox, and WSL](12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl.md)

## Authors of cited work

| Author | Work used in these notes |
| --- | --- |
| Igor Bogdanov | [The Intel and Windows secure boot process](https://igor-blue.github.io/2021/02/04/secure-boot.html) |
| Geoff Chappell | Studies of the API-set schema and kernel structures, including KPRCB, KUSER_SHARED_DATA, and MMPFN |
| Adrian Denkiewicz (Doyensec) | [SFAPE enclave analysis](https://blog.doyensec.com/2026/10/13/Sfape.html) |
| Alisa Esage | [Hyper-V Internals and LIS](https://re.alisa.sh/notes/Hyper-V-LIS.html) |
| James Forshaw | [VirtualBox process hardening and the .NET Framework loader](https://projectzero.google/2026/11/virtualbox-process-hardening.html) |
| gengstah | [Windows I/O Ring architecture overview](https://gengstah.github.io/wiki/kernel/ioring/#architecture-overview) |
| Jori Huisman | [Windows Containers issue 646, wcifs context retention](https://github.com/microsoft/Windows-Containers/issues/646) |
| Alex Ionescu | *Intel SGX Enclave Support in Windows 10 Fall Update (Threshold 2)* |
| Ken Johnson | [KVA Shadow: Mitigating Meltdown on Windows](https://www.microsoft.com/en-us/msrc/blog/2018/03/kva-shadow-mitigating-meltdown-on-windows) |
| Xusheng Li | [MissionControlAggregator and Windows diagnostic ETW reports](https://xusheng.dev/posts/windows-coding-agent-telemetry/) |
| Kazuki Matsuo | [Shade Core](https://www.ffri.jp/research) |
| Joachim Metz | [Windows NT Registry File (REGF) format](https://github.com/libyal/libregf/blob/main/documentation/Windows%20NT%20Registry%20File%20%28REGF%29%20format.asciidoc) |
| Aleksandar Milenkoski | [Virtual Secure Mode: Communication Interfaces](https://hal.science/hal-03117362) |
| Rajeev Nagar | *Windows NT File System Internals* |
| Marcin Noga (Cisco Talos) | [Cloud Files stream-request completion](https://www.talosintelligence.com/vulnerability_reports/TALOS-2026-2426) |
| David B. Probert | *Windows Kernel Internals* lectures on the Object Manager, scheduling, memory management, I/O, file systems, the registry, LPC, and Win32k |
| Dobin Rutishauser | [Defender internals and the accompanying ETW recording](https://blog.deeb.ch/posts/defender-ai-introspection/) and [Defender engine ETW events](https://blog.deeb.ch/posts/defender-am-events/) |
| Yarden Shafir | *HyperGuard – Secure Kernel Patch Guard*, [PreviousMode mitigation](https://windows-internals.com/random-windows-things-part-1-previousmode-mitigation/), [I/O rings](https://windows-internals.com/i-o-rings-when-one-i-o-operation-is-not-enough/), and [I/O ring implementation changes](https://windows-internals.com/one-year-to-i-o-ring-what-changed/) |
| Minh Tran | [Analysis of Microsoft’s Kernel Virtual Address Shadow Feature](https://www.fortinet.com/blog/threat-research/a-deep-dive-analysis-of-microsoft-s-kernel-virtual-address-shadow-feature) |
| Pavel Yosifovich | [Creating COM Objects with the Class Moniker](https://trainsec.net/library/windows-internals/creating-com-objects-with-the-class-moniker-cogetobject/) and [Windows Endpoint Security Platform analysis](https://www.elastic.co/security-labs/blog/windows-endpoint-security-platform-wesp) |

The chapters also cite Microsoft’s Windows documentation, driver samples, and Hyper-V specifications.
