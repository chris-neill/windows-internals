# Token

[Chapter 10 — Access Tokens, Integrity Policy, and Platform Protection](../../10-access-tokens-integrity-policy-and-platform-protection.md)

An access token identifies the user, group memberships, privileges, and other attributes of a security subject. It also carries defaults used when new objects are created, including a default DACL. A process has a primary token. A thread serving a client can acquire an [impersonation](impersonation.md) token, so the process account displayed by a tool may differ from the identity used for a particular access check.[^sym-2]

The subject context can hold two tokens at once. `SeCaptureSubjectContext` records a referenced process primary token and, when the thread is impersonating, a client token and impersonation level. `SeReleaseSubjectContext` releases the captured references. When attributing a server operation, inspect the client-token member as well as the process token in the captured context.[^nt-evidence-1]

Consider a service that has already opened a file for a client and returned to its request loop. Its thread may have reverted to the process identity before the dump was taken. To reconstruct the access check, look for the subject context captured during the open, then inspect which groups and privileges were enabled in the effective token at that point.

[^sym-2]: Implementation entry point — `nt!NtOpenProcessTokenEx`, line 1,332,779 in `ntoskrnl.26200.8737.c`.

[^nt-evidence-1]: `ntoskrnl.26200.8737.c`, `nt!SeCaptureSubjectContext` (line 1,327,259), `nt!SeReleaseSubjectContext` (line 1,327,202). See also `ntoskrnl.exe.26300.10075.c`, `nt!SeReleaseSubjectContext` (lines 1,375,462–1,375,513).
