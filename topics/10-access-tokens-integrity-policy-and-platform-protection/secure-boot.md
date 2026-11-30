# Secure boot

[Chapter 10 — Access Tokens, Integrity Policy, and Platform Protection](../../10-access-tokens-integrity-policy-and-platform-protection.md)

UEFI firmware uses its trust and revocation databases when deciding whether to transfer control to Windows Boot Manager. Windows boot components then apply their own verification as the loader brings up the kernel and boot-critical drivers. To interpret a rejection in a boot record, establish which component last received control.[^source-2]

Once the Windows kernel is running, `nt!SeQuerySecureBootPolicyValue` provides an entry point for examining how NT queries a Secure Boot policy value. A stack in that routine places the observation on the Windows side of the boot chain.[^sym-10]

If firmware rejects an image before Windows starts, the relevant evidence is in firmware or boot diagnostics. A later Windows kernel dump cannot capture that rejection directly.

[^source-2]: *In-depth dive into the security features of the Intel/Windows platform secure boot process*, “Loading the boot loader” and “Windows Boot”.

[^sym-10]: Reading a Secure Boot policy value from NT — `nt!SeQuerySecureBootPolicyValue`, line 1,185,747 in `ntoskrnl.26200.8737.c`.
