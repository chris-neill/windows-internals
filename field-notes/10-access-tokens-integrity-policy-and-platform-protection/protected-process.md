# Inspecting process protection

[Field notes — Access Tokens, Integrity Policy, and Platform Protection](../10-access-tokens-integrity-policy-and-platform-protection.md)

The WinDbg command reads the protection byte from each process. The following signer values come from the historical type listing. Use the target symbols to decode both the signer and the protection type.

```
!for_each_process "r? @$t0 = (nt!_EPROCESS*) @#Process; .printf /D "%08x <b>[%70msu]</b> level: <b>%02x</b>\n", @@(@$t0->UniqueProcessId), @@(&@$t0->SeAuditProcessCreationInfo.ImageFileName->Name), @@(@$t0->Protection.Level)"
```

Signer values in the historical enumeration

```
PS_PROTECTED_SIGNER
PsProtectedSignerNone = 0n0
PsProtectedSignerAuthenticode = 0n1
PsProtectedSignerCodeGen = 0n2
PsProtectedSignerAntimalware = 0n3
PsProtectedSignerLsa = 0n4
PsProtectedSignerWindows = 0n5
PsProtectedSignerWinTcb = 0n6
PsProtectedSignerMax = 0n7

PS_PROTECTED_TYPE
PsProtectedTypeNone = 0n0
PsProtectedTypeProtectedLight = 0n1
PsProtectedTypeProtected = 0n2
PsProtectedTypeMax = 0n3
```

[Chapter discussion — Protected process](../../topics/10-access-tokens-integrity-policy-and-platform-protection/protected-process.md)

**Build and component scope.** The kernel supplies access checks and emits some operation telemetry. Defender Antivirus owns detection and remediation records. Firmware and the secure kernel own other protection decisions described here.
