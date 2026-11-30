# AppContainer

[Chapter 10 — Access Tokens, Integrity Policy, and Platform Protection](../../10-access-tokens-integrity-policy-and-platform-protection.md)

An AppContainer [process](../03-process-and-thread-lifecycles-images-and-notifications/process.md) runs with a token identifying its container and capabilities. Resources can grant access to that container or to a capability SID. Some operations are mediated by a broker. When diagnosing an access failure, examine the package or container identity, the requested capability, and the resource's ACL alongside the ordinary user identity.[^sym-6]

[Identifying package-specific access](../../field-notes/10-access-tokens-integrity-policy-and-platform-protection/appcontainer.md)

[^sym-6]: Implementation entry point — `nt!NtCreateLowBoxToken`, line 1,874,866 in `ntoskrnl.26200.8737.c`.
