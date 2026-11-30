# Code integrity

[Chapter 10 — Access Tokens, Integrity Policy, and Platform Protection](../../10-access-tokens-integrity-policy-and-platform-protection.md)

Code Integrity evaluates executable [images](../03-process-and-thread-lifecycles-images-and-notifications/image-file-format.md) against applicable signing and policy requirements. For kernel images, architecture, boot configuration, and Windows policy affect admission. A successful image mapping and approval to execute as kernel code are distinct decisions. Memory integrity can further isolate enforcement using virtualization-based security.[^sym-9]

Code-integrity policy and credential isolation protect different operations even when both use virtualization-based security. The first concerns whether code is admitted to execute. Credential Guard places selected credential material and operations behind an isolated LSA component. The ordinary LSA process can request an operation across that boundary while the isolated component retains the protected material. When interpreting telemetry, distinguish a code admission decision from a request serviced by isolated LSA.[^source-1]

For an image admission failure, correlate the image identity, policy decision and Code Integrity event at load time. The module's absence from a later module list also fits unload or a load that was never attempted.

[^sym-9]: Memory Manager section-signing policy check — `nt!MiValidateSectionSigningPolicy`, line 1,529,588 in `ntoskrnl.26200.8737.c`.

[^source-1]: Microsoft, *Windows 10 Device Guard and Credential Guard Demystified*.
