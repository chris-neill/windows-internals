# PatchGuard

[Chapter 10 — Access Tokens, Integrity Policy, and Platform Protection](../../10-access-tokens-integrity-policy-and-platform-protection.md)

[Kernel](../01-windows-architecture-and-the-system-call-path/kernel-overview.md) Patch Protection checks selected kernel code and critical data for unexpected modification on supported systems. Detected corruption can lead to bug check 0x109. The protected set and implementation are private and build-dependent, so a crash analysis should begin with the bug-check parameters, symbols, and observed corruption on the affected system.

For a reported integrity failure, retain the bugcheck code, parameters, build and dump context. The detection stack records where Windows noticed the inconsistency. It generally cannot identify the earlier writer or the time the state first changed.

[Looking up a kernel integrity stop](../../field-notes/10-access-tokens-integrity-policy-and-platform-protection/patchguard.md)
