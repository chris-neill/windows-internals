# Integrity level

[Chapter 10 — Access Tokens, Integrity Policy, and Platform Protection](../../10-access-tokens-integrity-policy-and-platform-protection.md)

Mandatory integrity control compares the subject's integrity level in its [token](token.md) with the object's integrity label. The object label is stored in a `SYSTEM_MANDATORY_LABEL_ACE` in the SACL of its [security descriptor](security-descriptor.md). Windows treats an unlabeled object as medium integrity. The usual mandatory policy prevents a lower-integrity subject from writing to a higher-integrity object.[^sym-4]

| Requested operation | Result |
| --- | --- |
| Low-integrity process requests write access to a medium-integrity file with no-write-up policy | The mandatory check denies the write even if the DACL would allow it. |
| High-integrity process requests write access to a medium-integrity file | The integrity comparison permits the request to proceed. A DACL denying the requested write can still cause access denial. |

| Integrity level | Typical subject | Default write-up policy |
| --- | --- | --- |
| System | System service | Subject to discretionary access checks |
| High | Elevated administrator | Writes to system-integrity objects restricted |
| Medium | Ordinary desktop process | Writes to high-integrity objects restricted |
| Low | Restricted process | Writes to medium-integrity objects restricted |

[Mandatory integrity control](https://learn.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control)

[^sym-4]: Object Manager query for token integrity — `nt!ObpGetIntegrityLevel`, line 1,716,821 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!ObpGetIntegrityLevel` (lines 1,749,942–1,749,974).
