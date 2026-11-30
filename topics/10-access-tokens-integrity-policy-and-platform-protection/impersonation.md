# Impersonation

[Chapter 10 — Access Tokens, Integrity Policy, and Platform Protection](../../10-access-tokens-integrity-policy-and-platform-protection.md)

Impersonation gives a [thread](../03-process-and-thread-lifecycles-images-and-notifications/thread.md) a client security context. For an operation such as opening a file on the client's behalf, Windows uses the thread's effective token for the access check. Reverting restores use of the process primary token.[^sym-5]

`ImpersonateLoggedOnUser` accepts either a primary token or an impersonation token. An impersonation token must be at least `SecurityImpersonation`. The caller can qualify by holding `SeImpersonatePrivilege`, by representing the same authenticated identity as the token, or by using a token created with explicit credentials by a process in the caller's logon session. A service must check the call's result before performing the client's operation. [ImpersonateLoggedOnUser](https://learn.microsoft.com/en-us/windows/win32/api/securitybaseapi/nf-securitybaseapi-impersonateloggedonuser)

Consider a service that first references `HKEY_CURRENT_USER` while impersonating Alice, whose hive is loaded. That first access establishes the process-wide predefined-key mapping. A later request impersonating Bob can still reach Alice's hive through that mapping. Call `RegOpenCurrentUser` while impersonating Bob to open the current-user key for his context. [Predefined registry keys](https://learn.microsoft.com/en-us/windows/win32/sysinfo/predefined-keys)

Follow the effective token on the specific worker thread during the operation, including its impersonation level. A sample taken after reversion shows the service identity and can miss the client identity used for the earlier access check.

[^sym-5]: Implementation entry point — `nt!PsImpersonateClient`, line 1,459,386 in `ntoskrnl.26200.8737.c`.
