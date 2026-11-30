# Security descriptor

[Chapter 10 — Access Tokens, Integrity Policy, and Platform Protection](../../10-access-tokens-integrity-policy-and-platform-protection.md)

A security descriptor records ownership, primary group, control flags, and any discretionary and system ACLs. The DACL governs discretionary access through its ACEs. The SACL can hold audit entries and a mandatory-label ACE used by integrity policy. Reading the DACL alone can therefore leave a denied access request unexplained.[^sym-3]

Distinguish an absent or null DACL from a present, empty DACL when reading the descriptor. The former permits discretionary access and the latter grants none through its ACE list. Other access-control mechanisms may still affect the final result.

[^sym-3]: Implementation entry point — `nt!SeQuerySecurityDescriptorInfo`, line 1,371,547 in `ntoskrnl.26200.8737.c`.
