# Looking up a kernel integrity stop

[Field notes — Access Tokens, Integrity Policy, and Platform Protection](../10-access-tokens-integrity-policy-and-platform-protection.md)

In WinDbg, `!analyze -show 109` displays the documented parameter meanings for CRITICAL_STRUCTURE_CORRUPTION. Use the parameters from the actual stop to select the applicable corruption type. The older initialization sketch mentions `nt!KdDebuggerNotPresent`. That symbol describes debugger state; its value alone cannot identify the cause of a later stop.

[Chapter discussion — PatchGuard](../../topics/10-access-tokens-integrity-policy-and-platform-protection/patchguard.md)

**Build and component scope.** The kernel supplies access checks and emits some operation telemetry. Defender Antivirus owns detection and remediation records. Firmware and the secure kernel own other protection decisions described here.
