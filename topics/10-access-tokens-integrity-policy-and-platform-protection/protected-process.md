# Protected process

[Chapter 10 — Access Tokens, Integrity Policy, and Platform Protection](../../10-access-tokens-integrity-policy-and-platform-protection.md)

Protected [processes](../03-process-and-thread-lifecycles-images-and-notifications/process.md) constrain operations that other processes can perform on them and restrict the code that can be loaded. Protected Process Light extends the model with protection and signer distinctions. A request for process access can therefore lose rights or fail even when the user's ordinary permissions would otherwise allow it. The source and target protection levels belong in the access analysis.[^sym-7]

[Inspecting process protection](../../field-notes/10-access-tokens-integrity-policy-and-platform-protection/protected-process.md)

Decode the process's protection type and signer using matching symbols, then correlate them with requested handle rights and the resulting status or granted mask. An access denial by itself does not identify protected-process policy as the cause.

[^sym-7]: Implementation entry point — `nt!PsIsProtectedProcessLight`, line 556,944 in `ntoskrnl.26200.8737.c`.
