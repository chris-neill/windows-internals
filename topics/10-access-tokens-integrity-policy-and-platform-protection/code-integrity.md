# Code integrity

[Chapter 10 — Access Tokens, Integrity Policy, and Platform Protection](../../10-access-tokens-integrity-policy-and-platform-protection.md)

Code Integrity evaluates executable [images](../03-process-and-thread-lifecycles-images-and-notifications/image-file-format.md) against applicable signing and policy requirements. For kernel images, architecture, boot configuration, and Windows policy affect admission. A successful image mapping and approval to execute as kernel code are distinct decisions. Memory integrity can further isolate enforcement using virtualization-based security.[^sym-9]

Code-integrity policy and credential isolation protect different operations even when both use virtualization-based security. The first concerns whether code is admitted to execute. Credential Guard places selected credential material and operations behind an isolated LSA component. The ordinary LSA process can request an operation across that boundary while the isolated component retains the protected material. When interpreting telemetry, distinguish a code admission decision from a request serviced by isolated LSA.[^source-1]

For an image admission failure, correlate the image identity, policy decision and Code Integrity event at load time. The module's absence from a later module list also fits unload or a load that was never attempted.

### Reconstructing a historical signature decision

Some Flame components carried signatures whose certificate chain reached the Microsoft Root Authority through the Terminal Server licensing hierarchy. Microsoft traced the MD5 collision to the certificate used to sign code. This distinction matters when examining the executable: its signature could verify using the public key in that certificate. The trust question then turns on why the verifier accepted the certificate for code signing. [Microsoft’s Flame certificate analysis](https://www.microsoft.com/en-us/msrc/blog/2012/06/flame-malware-collision-attack-explained/)

Microsoft found that the licensing certificates could be used for code signing on pre-Vista systems. Vista and later enforced a restriction in the original certificates that was absent from the forged certificate. Microsoft subsequently invalidated the licensing hierarchy. Record the certificate chain, its usage restrictions, the Windows version and the trust updates in effect when reconstructing a 2012 verification decision. A present-day check uses a different trust state. Establishing that a particular kernel driver was admitted would additionally require the policy and load evidence for that driver. [Microsoft Security Advisory 2718704, collision details and update rollout](https://www.microsoft.com/en-us/msrc/blog/2012/06/security-advisory-2718704-collision-attack-details-wu-update-rollout/)

The [secure image initialization path](../05-virtual-address-spaces-paging-and-memory-allocation/section-object.md#what-the-secure-kernel-keeps-for-an-image) shows how the Secure Kernel associates PE section metadata with the image’s prototype PTEs.

[^sym-9]: Memory Manager section-signing policy check — `nt!MiValidateSectionSigningPolicy`, line 1,529,588 in `ntoskrnl.26200.8737.c`.

[^source-1]: Microsoft, *Windows 10 Device Guard and Credential Guard Demystified*.
