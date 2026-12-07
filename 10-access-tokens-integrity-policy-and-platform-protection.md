# Access Tokens, Integrity Policy, and Platform Protection

[Contents](README.md)

An access check relates a subject, an object, and requested rights. Start with the thread's effective token and the object's security descriptor. A DACL describes discretionary access, while a mandatory integrity label can impose a further constraint. The resulting handle records the rights granted at open time.

<a id="following-trust-across-boot-and-execution"></a>

### From permission to a completed operation

In Dobin Rutishauser’s [Defender recording](topics/10-access-tokens-integrity-policy-and-platform-protection/defender-process-inspection.md), export record 51 reports a successful open with requested access including `PROCESS_VM_READ`. Record 110 reports that the Defender service successfully read 312 bytes from the target. The recording does not identify which open supplied the handle used for that read. A detection verdict would require evidence from the engine.[^nt-evidence-2]

## In this chapter

<a id="security-reference-monitor"></a>

- [Security reference monitor](topics/10-access-tokens-integrity-policy-and-platform-protection/security-reference-monitor.md)

<a id="token"></a>

- [Token](topics/10-access-tokens-integrity-policy-and-platform-protection/token.md)

<a id="security-descriptor"></a>

- [Security descriptor](topics/10-access-tokens-integrity-policy-and-platform-protection/security-descriptor.md)

<a id="integrity-level"></a>

- [Integrity level](topics/10-access-tokens-integrity-policy-and-platform-protection/integrity-level.md)

<a id="impersonation"></a>

- [Impersonation](topics/10-access-tokens-integrity-policy-and-platform-protection/impersonation.md)

<a id="appcontainer"></a>

- [AppContainer](topics/10-access-tokens-integrity-policy-and-platform-protection/appcontainer.md)

<a id="protected-process"></a>

- [Protected process](topics/10-access-tokens-integrity-policy-and-platform-protection/protected-process.md)

<a id="outside-in"></a>

- [OutsideIn and mandatory access on process opens](topics/10-access-tokens-integrity-policy-and-platform-protection/outside-in.md)

<a id="control-flow-guard"></a>

- [Control flow guard](topics/10-access-tokens-integrity-policy-and-platform-protection/control-flow-guard.md)

<a id="code-integrity"></a>

- [Code integrity](topics/10-access-tokens-integrity-policy-and-platform-protection/code-integrity.md)

<a id="secure-boot"></a>

- [Secure boot](topics/10-access-tokens-integrity-policy-and-platform-protection/secure-boot.md)

<a id="elam"></a>

- [ELAM](topics/10-access-tokens-integrity-policy-and-platform-protection/elam.md)

<a id="patchguard"></a>

- [PatchGuard](topics/10-access-tokens-integrity-policy-and-platform-protection/patchguard.md)

<a id="hyperguard"></a>

- [HyperGuard](topics/10-access-tokens-integrity-policy-and-platform-protection/hyperguard.md)

<a id="windows-endpoint-security-platform"></a>

- [How WESP applies an endpoint security rule](topics/10-access-tokens-integrity-policy-and-platform-protection/windows-endpoint-security-platform.md)

<a id="defender-engine-scan-events"></a>

- [Following a Defender engine scan request](topics/10-access-tokens-integrity-policy-and-platform-protection/defender-engine-scan-events.md)

<a id="defender-telemetry"></a>

- [Interpreting Defender detection and action records](topics/10-access-tokens-integrity-policy-and-platform-protection/defender-telemetry.md)

<a id="defender-process-inspection"></a>

- [Defender process inspection in a recorded trace](topics/10-access-tokens-integrity-policy-and-platform-protection/defender-process-inspection.md)

[Field notes and listings](field-notes/10-access-tokens-integrity-policy-and-platform-protection.md)

[^nt-evidence-2]: `ntoskrnl.26200.8737.c`, `nt!NtOpenProcess_0` (line 1,332,832), `nt!PsOpenProcess` (line 1,332,845), `nt!NtReadVirtualMemory` (line 1,602,196), `nt!MiReadWriteVirtualMemory` (line 1,602,202), `nt!EtwTiLogReadWriteVm` (line 1,602,342). See also `ntoskrnl.exe.26300.10075.c`, `nt!NtReadVirtualMemory` (lines 1,652,876–1,652,879), `nt!EtwTiLogReadWriteVm` (lines 1,653,022–1,653,154).
