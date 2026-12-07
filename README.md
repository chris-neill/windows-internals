# Windows Internals

I compiled these chapters from published work, my course notes, and observations from reverse engineering and debugging the Windows kernel. Where I extend a published analysis, I identify the code or debugger observation behind that conclusion. The chapters follow requests through the system, identify the structures involved, and explain what you can see in a trace or kernel dump. The named-object and device-routing examples come from my [Texas Cyber Summit 2023 presentation](https://github.com/chris-neill/txcyber2023).

Chris Neill

Selected implementation notes include pseudocode beside the behavior it explains. The filename identifies the module and build I decompiled. Line ranges refer to that export. Where two builds are cited, each has its own location. Descriptive names stand in for decompiler temporaries, and each excerpt follows the branches relevant to the paragraph.

For two worked examples, see [how Windows selects the device that receives an I/O request](topics/06-device-stacks-and-the-life-of-an-io-request/device-object.md#which-device-received-the-irp) and [how a same-volume move resolves its source and destination](topics/07-file-objects-volume-mounts-caching-and-oplocks/file-names-hard-links-and-junctions.md#how-a-same-volume-move-uses-both-paths).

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

## Authors and sources

| Author or group | Contribution or cited work |
| --- | --- |
| Igor Bogdanov | [The Intel and Windows secure boot process](https://igor-blue.github.io/2021/02/04/secure-boot.html) |
| Geoff Chappell | Studies of the API-set schema and kernel structures, including KPRCB, KUSER_SHARED_DATA, and MMPFN |
| Bill Demirkapi | [Demystifying Modern Windows Rootkits (file-object device selection, slide 36)](https://i.blackhat.com/USA-20/Wednesday/us-20-Demirkapi-Demystifying-Modern-Windows-Rootkits.pdf#page=36) |
| Adrian Denkiewicz (Doyensec) | [SFAPE enclave analysis](https://blog.doyensec.com/2026/10/13/Sfape.html) |
| Alisa Esage | [Hyper-V Internals and LIS](https://re.alisa.sh/notes/Hyper-V-LIS.html) |
| ESET Research | [LoJax](https://web-assets.esetstatic.com/wls/2018/09/ESET-LoJax-1.pdf), the UEFI rootkit investigation led by Jean-Ian Boutin |
| James Forshaw | [Win32k font lookup and oplock observations](https://projectzero.google/2016/08/a-shadow-of-our-former-self.html), [VirtualBox process hardening and the .NET Framework loader](https://projectzero.google/2026/11/virtualbox-process-hardening.html) |
| gengstah | [Windows I/O Ring architecture overview](https://gengstah.github.io/wiki/kernel/ioring/#architecture-overview) |
| Juan Andrés Guerrero-Saade (SentinelLabs) | [HermeticWiper analysis](https://www.sentinelone.com/labs/hermetic-wiper-ukraine-under-attack/) |
| Jori Huisman | [Windows Containers issue 646, wcifs context retention](https://github.com/microsoft/Windows-Containers/issues/646) |
| Alex Ionescu | *Intel SGX Enclave Support in Windows 10 Fall Update (Threshold 2)* |
| Ken Johnson | [KVA Shadow: Mitigating Meltdown on Windows](https://www.microsoft.com/en-us/msrc/blog/2018/03/kva-shadow-mitigating-meltdown-on-windows) |
| Kaspersky Global Research and Analysis Team (GReAT) | [Lotus Wiper analysis](https://securelist.com/tr/lotus-wiper/119472/) |
| Kaspersky Lab | [The Slingshot APT](https://media.kasperskycontenthub.com/wp-content/uploads/sites/43/2018/03/09133534/The-Slingshot-APT_report_ENG_final.pdf#page=7) |
| Kimmo Kasslin (F-Secure) | [Kernel Malware: The Attack from Within](https://archive.f-secure.com/weblog/archives/kasslin_AVAR2006_KernelMalware_paper.pdf) (AVAR 2006) |
| Xusheng Li | [MissionControlAggregator and Windows diagnostic ETW reports](https://xusheng.dev/posts/windows-coding-agent-telemetry/) |
| Michael Ligh, Steven Adair, Blake Hartstein, and Matthew Richard | [Malware Analyst’s Cookbook and DVD](https://www.wiley.com/en-us/malware-analyst%27s-cookbook-and-dvd-tools-and-techniques-for-fighting-malicious-code-p-9781118008294) |
| Aleksandr Matrosov, Eugene Rodionov, David Harley, and Juraj Malcho (ESET) | [Stuxnet Under the Microscope](https://web-assets.esetstatic.com/wls/2017/12/Stuxnet_Under_the_Microscope-2.pdf#page=56) |
| Kazuki Matsuo | [Shade Core, CODE BLUE 2026](https://www.ffri.jp/wp-content/uploads/2026/11/Kazuki_Shade_Core_Bringing_UEFI_Attacks_Back_to_Hypervisor-Protected_Modern_PCs.pdf) |
| Olaf Hartong | [ETWtop session and buffer statistics](https://github.com/olafhartong/ETWtop) |
| Adrián Antón | [EtwTiViewer live ETW-TI viewer](https://github.com/adanto/EtwTiViewer) |
| Prelude | [ThreatIntelligenceConsumer](https://github.com/preludeorg/ThreatIntelligenceConsumer) |
| Connor McGarr | [Windows on Arm64](https://connormcgarr.github.io/arm64-windows-internals-basics/), [Arm64 interrupt handling](https://connormcgarr.github.io/windows-arm64-interrupts/), [secure calls and SKBridge](https://connormcgarr.github.io/secure-calls-and-skbridge/), [secure images](https://connormcgarr.github.io/secure-images/), [SecurityTrace ETW and protected processes](https://connormcgarr.github.io/securitytrace-etw-ppl/) |
| Joachim Metz | [Windows NT Registry File (REGF) format](https://github.com/libyal/libregf/blob/main/documentation/Windows%20NT%20Registry%20File%20%28REGF%29%20format.asciidoc) |
| Microsoft | Windows API and driver documentation, the Fastfat and SFilter driver samples, Windows security and support articles, and the Hyper-V Top Level Functional Specification |
| Aleksandar Milenkoski | [Virtual Secure Mode: Communication Interfaces](https://hal.science/hal-03117362) |
| Rajeev Nagar | *Windows NT File System Internals*, including the cached-read and mapped-file discussion in chapter 9, p. 436 |
| OSR | [The Isolation Driver (Part II), byte-range locking and paging I/O](https://www.osr.com/nt-insider/2011-issue1/isolation-driver-part-ii/) |
| Chris Neill | Compilation and analysis, including observations on VPB selection and oplock retries. The namespace and device-routing demonstrations come from my [Texas Cyber Summit 2023 presentation](https://github.com/chris-neill/txcyber2023) |
| Jonathan Ness (Microsoft) | [Flame malware collision attack explained](https://www.microsoft.com/en-us/msrc/blog/2012/06/flame-malware-collision-attack-explained/) |
| Marcin Noga (Cisco Talos) | [Cloud Files stream-request completion](https://www.talosintelligence.com/vulnerability_reports/TALOS-2026-2426) |
| Ace Portuguez (F-Secure) | [The Case of Trojan DownLoader “TDL3”](https://archive.f-secure.com/weblog/archives/The_Case_of_TDL3.pdf) |
| David B. Probert | *Windows Kernel Internals* lectures on the Object Manager, scheduling, memory management, I/O, file systems, the registry, LPC, and Win32k |
| Mike Reavey (Microsoft) | [Security Advisory 2718704 follow-up on the collision attack and Windows Update rollout](https://www.microsoft.com/en-us/msrc/blog/2012/06/security-advisory-2718704-collision-attack-details-wu-update-rollout/) |
| Mark Russinovich | [Inside Sony’s rootkit](https://virusbulletin.com/virusbulletin/2005/12/inside-sony-s-rootkit/) and the Sysinternals RootkitRevealer documentation |
| Eugene Rodionov and Aleksandr Matrosov (ESET) | [The Evolution of TDL: Conquering x64](https://web-assets.esetstatic.com/wls/200x/white-papers/The_Evolution_of_TDL.pdf) |
| Dobin Rutishauser | [Defender internals](https://blog.deeb.ch/posts/defender-ai-introspection/), [published ETW recording](https://blog.deeb.ch/defender/rededr-redtest.json), [Defender engine ETW events](https://blog.deeb.ch/posts/defender-am-events/), and [scan-request schemas](https://blog.deeb.ch/posts/defender-details/#scanrequest) |
| Yarden Shafir | [HyperGuard, part 1 — SKPG initialization](https://windows-internals.com/hyperguard-secure-kernel-patch-guard-part-1-skpg-initialization/), [PreviousMode mitigation](https://windows-internals.com/random-windows-things-part-1-previousmode-mitigation/), [I/O rings](https://windows-internals.com/i-o-rings-when-one-i-o-operation-is-not-enough/), and [I/O ring implementation changes](https://windows-internals.com/one-year-to-i-o-ring-what-changed/) |
| sKyWIper Analysis Team (CrySyS Lab and anonymous contributors) | [sKyWIper (Flame) technical report](https://icscsi.org/library/Documents/Cyber_Events/CrySys%20Lab%20-%20Flame%20v1.05.pdf#page=21) |
| Martin Smolár and Anton Cherepanov (ESET) | [ESPecter bootkit analysis](https://www.eset.com/blog/en/research/uefi-threats-moving-esp-introducing-especter-bootkit/) |
| Minh Tran | [Analysis of Microsoft’s Kernel Virtual Address Shadow Feature](https://www.fortinet.com/blog/threat-research/a-deep-dive-analysis-of-microsoft-s-kernel-virtual-address-shadow-feature) |
| volcanohatred | [SFilter walkthrough and reproduced sample listing](https://volcanohatred.github.io/2018/10/01/%E6%96%87%E4%BB%B6%E8%BF%87%E6%BB%A4%E9%A9%B1%E5%8A%A81/) |
| WindowsBBS contributors | [Published debugger stack from an NTFS crash discussion](https://www.windowsbbs.com/threads/bsod-probably-caused-by-ntfs-sys.97416/) |
| Pavel Yosifovich | [Creating COM Objects with the Class Moniker](https://trainsec.net/library/windows-internals/creating-com-objects-with-the-class-moniker-cogetobject/) and [Windows Endpoint Security Platform analysis](https://www.elastic.co/security-labs/blog/windows-endpoint-security-platform-wesp) |
