# Security reference monitor

[Chapter 10 — Access Tokens, Integrity Policy, and Platform Protection](../../10-access-tokens-integrity-policy-and-platform-protection.md)

When a caller requests access to a protected object, the Security Reference Monitor evaluates the subject's effective token, the object's security descriptor, and the requested rights under the applicable policies. On a successful open, granted rights are recorded with the handle. A subsequent operation using that handle generally checks its granted rights, which explains why an access trace must distinguish opening a handle from using one.[^sym-1]

![Security components and their roles](../../img/security-components.svg)

![How an access request is evaluated](../../img/access-validation.svg)

Reconstruct an access decision from the requested access, effective token, object security descriptor and returned status. A later handle entry records granted access. It does not preserve the full input to the original check.

[^sym-1]: Implementation entry point — `nt!SeAccessCheck`, line 402,275 in `ntoskrnl.26200.8737.c`.
