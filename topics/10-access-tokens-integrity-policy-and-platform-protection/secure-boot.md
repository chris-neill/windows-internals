# Secure boot

[Chapter 10 — Access Tokens, Integrity Policy, and Platform Protection](../../10-access-tokens-integrity-policy-and-platform-protection.md)

UEFI firmware uses its trust and revocation databases when deciding whether to transfer control to Windows Boot Manager. Windows boot components then apply their own verification as the loader brings up the kernel and boot-critical drivers. To interpret a rejection in a boot record, establish which component last received control.[^source-2]

Once the Windows kernel is running, `nt!SeQuerySecureBootPolicyValue` provides an entry point for examining how NT queries a Secure Boot policy value. A stack in that routine places the observation on the Windows side of the boot chain.[^sym-10]

If firmware rejects an image before Windows starts, the relevant evidence is in firmware or boot diagnostics. A later Windows kernel dump cannot capture that rejection directly.

### What the running system can report about boot

| Question | Evidence | What the reading establishes |
| --- | --- | --- |
| Did firmware authorize this boot image? | The firmware’s Secure Boot decision, interpreted with the trust and revocation databases in force for that boot | Whether verification admitted the image at that stage. A current policy query alone supplies no historical decision for a particular image. |
| What did the platform measure? | The TCG event log and corresponding TPM platform configuration register (PCR) values | The log identifies measured events and their digests. Replaying the extensions in order lets a verifier compare the result with the PCR value for the same bank and boot. Remote attestation can bind the values to a TPM quote. |
| Is Windows using VBS now? | `Win32_DeviceGuard.VirtualizationBasedSecurityStatus` in `root\Microsoft\Windows\DeviceGuard` | Value 2 reports VBS enabled and running. `SecurityServicesRunning` identifies individual services such as memory integrity. These fields describe the running OS. |

Kazuki Matsuo’s *Shade Core* considers the BIOS as part of the threat model even when the later hypervisor is intact. For a boot investigation, record which component supplied each observation. A running [VBS environment](../12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/virtual-secure-mode.md) can report its own state; evaluating earlier firmware requires evidence rooted in the platform’s measurement and attestation design. [Matsuo’s CODE BLUE slides](https://www.ffri.jp/wp-content/uploads/2026/11/Kazuki_Shade_Core_Bringing_UEFI_Attacks_Back_to_Hypervisor-Protected_Modern_PCs.pdf) · [Measured Boot and device health attestation](https://learn.microsoft.com/en-us/windows/security/operating-system-security/system-security/protect-high-value-assets-by-controlling-the-health-of-windows-10-based-devices) · [Windows VBS status fields](https://learn.microsoft.com/en-us/windows/security/hardware-security/enable-virtualization-based-protection-of-code-integrity)

### Locating a pre-boot component

Two ESET investigations illustrate why the stage at which code executes and the medium from which it loads are separate questions. Before interpreting a clean acquisition, check which medium it actually includes.

| Case | Where ESET found the pre-boot component | What to examine |
| --- | --- | --- |
| LoJax | Motherboard SPI flash | A firmware acquisition that includes the affected flash region. A Windows-side agent can also appear on disk, but its presence alone leaves its source unresolved. [ESET’s LoJax analysis](https://web-assets.esetstatic.com/wls/2018/09/ESET-LoJax-1.pdf) |
| ESPecter | EFI System Partition on disk | An image that includes the EFI System Partition and its boot files. An acquisition limited to the Windows volume omits that partition. [ESET’s ESPecter analysis](https://www.welivesecurity.com/2021/10/05/uefi-threats-moving-esp-introducing-especter-bootkit/) |

[^source-2]: *In-depth dive into the security features of the Intel/Windows platform secure boot process*, “Loading the boot loader” and “Windows Boot”.

[^sym-10]: Reading a Secure Boot policy value from NT — `nt!SeQuerySecureBootPolicyValue`, line 1,185,747 in `ntoskrnl.26200.8737.c`.
