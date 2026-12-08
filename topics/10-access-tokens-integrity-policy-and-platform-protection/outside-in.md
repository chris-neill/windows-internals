# OutsideIn and mandatory access on process opens

[Chapter 10 — Access Tokens, Integrity Policy, and Platform Protection](../../10-access-tokens-integrity-policy-and-platform-protection.md)

Samuel Vespalec ran System Informer elevated against a Notepad++ process with OutsideIn protection. System Informer could list the process’s memory regions, but an attempt to inspect their contents failed. Enumerating regions and reading their bytes require different process rights. The reported failure occurred while opening the process for the requested access. [Published System Informer screenshot](https://vespalec.com/_astro/no-access.3ggE2PZZ_ZfiG3o.webp) · [Vespalec’s account of the test](https://vespalec.com/blog/outside-in/)

### Which identity does the policy use?

OutsideIn associates application and instance security identifiers (SIDs) with the process token. Vespalec traces the process and thread access policies to `PspSetProcessObjectTypePolicy` and `PspSetThreadObjectTypePolicy`. These policies can distinguish callers running under the same user account. In his test, the administrator’s permitted process rights included querying the target and omitted reading its memory. [Policy construction and access masks](https://vespalec.com/blog/outside-in/#2-it-decides-who-gets-in)

Build 26300.10075 qualifies the meaning of both identities. `SeSetTokenTamperProtection` tries package information first and can derive the application SID from the image hash when the package lookup succeeds without supplying a SID. The routine can copy an existing instance SID from a parent token when its inheritance conditions hold. Otherwise it calls `SepAllocateInstanceSid`. Two launches of one executable can therefore have different instance SIDs, while related processes can share one.[^identity]

### Where the open fails

On build 26300.10075, `nt!PspProcessOpen` checks [protected-process compatibility](protected-process.md) before the feature-gated mandatory access check. For a user-mode open, `SeComputeMandatoryDeniedAccess` obtains the target’s security descriptor and evaluates it against the caller’s security subject context. The following pseudocode shows how the open procedure consumes the resulting mask.[^open]

```text
if mandatory access checking is enabled:
    status, denied = compute mandatory denied access(target, caller mode, requested)
    if status indicates failure or (requested & denied) != 0:
        return 0xC00001C0
continue with the remaining process-open checks
```

A single denied bit fails the whole open. This differs from the [WESP handle callback](windows-endpoint-security-platform.md), which can remove rights and let the open proceed with a smaller mask. When investigating the failure, record the requested mask and the native status before the Win32 error translation. [The TEB status-conversion example](../03-process-and-thread-lifecycles-images-and-notifications/teb.md) shows where Ntdll can preserve the incoming status on the calling thread. Vespalec reports that `OpenProcess` exposes `ERROR_ACCESS_DENIED` for this path. The native status narrows the failure to mandatory access control, but the same branch also handles a failure to compute the denied mask. [Annotated process-open disassembly](https://vespalec.com/_astro/process-open.DEstgqRO_Z2hvSET.webp)

[^identity]: `ntoskrnl.exe.26300.10075.c`, `nt!SeSetTokenTamperProtection`, lines 923,930–923,969.
[^open]: `ntoskrnl.exe.26300.10075.c`, `nt!PspProcessOpen`, lines 1,494,449–1,494,459, and `nt!SeComputeMandatoryDeniedAccess`, lines 922,259–922,276. The corresponding `nt!PspProcessOpen` in `ntoskrnl.26200.8737.c` (starting at line 1,668,243) lacks this call to `SeComputeMandatoryDeniedAccess`.
