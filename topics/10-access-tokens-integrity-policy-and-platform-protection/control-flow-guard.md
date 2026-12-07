# Control flow guard

[Chapter 10 — Access Tokens, Integrity Policy, and Platform Protection](../../10-access-tokens-integrity-policy-and-platform-protection.md)

With Control Flow Guard instrumentation, an indirect call is checked against the process's valid-target information before control transfers. The compiler emits the check, the image supplies metadata, and the loader and operating system maintain the runtime view of eligible targets.[^sym-8]

![Checking an indirect call target](../../img/code-flow-guard.svg)


Distinguish image load-configuration metadata, process mitigation policy and the indirect call that failed. The presence of CFG metadata in an image establishes instrumentation information. Inspect the exception context to attribute a particular failure.

[^sym-8]: Marking a kernel call target — `nt!MiMarkKernelCfgTarget`, line 574,342 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!MiMarkKernelCfgTarget` (lines 589,062–589,067).
