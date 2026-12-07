# Protected process

[Chapter 10 — Access Tokens, Integrity Policy, and Platform Protection](../../10-access-tokens-integrity-policy-and-platform-protection.md)

Protected [processes](../03-process-and-thread-lifecycles-images-and-notifications/process.md) constrain operations that other processes can perform on them and restrict the code that can be loaded. Protected Process Light extends the model with protection and signer distinctions. A request for process access can therefore lose rights or fail even when the user's ordinary permissions would otherwise allow it. The source and target protection levels belong in the access analysis.

[Inspecting process protection](../../field-notes/10-access-tokens-integrity-policy-and-platform-protection/protected-process.md)

On build 26300.10075, `PsIsProtectedProcessLight` masks the protection byte to its low three type bits and tests for type 1. A true result identifies PPL. To identify the signer or explain a particular access decision, examine those separately.[^sym-7]

Decode the process's protection type and signer using matching symbols, then correlate them with requested handle rights and the resulting status or granted mask. An access denial by itself does not identify protected-process policy as the cause.

On build 26300.10075, the process open procedure also checks [OutsideIn mandatory access](outside-in.md). The PPL type and signer alone cannot account for that decision.

[^sym-7]: Implementation entry point — `nt!PsIsProtectedProcessLight`, line 556,944 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!PsIsProtectedProcessLight` (lines 574,164–574,167).
