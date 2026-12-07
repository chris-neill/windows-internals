# HyperGuard

[Chapter 10 — Access Tokens, Integrity Policy, and Platform Protection](../../10-access-tokens-integrity-policy-and-platform-protection.md)

HyperGuard extends kernel integrity protection using the [hypervisor](../12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/hypervisor.md)-backed trust boundary. A secure component can monitor state that the ordinary kernel relies on, and a violation can surface as HYPERGUARD_VIOLATION (0x18C). Interpret the stop in its VBS configuration and build context before attributing it to a specific private check.

[HyperGuard stop parameters](../../field-notes/10-access-tokens-integrity-policy-and-platform-protection/hyperguard.md)

In *HyperGuard – Secure Kernel Patch Guard*, Yarden Shafir identifies the monitor’s `Skpg` routines in `SecureKernel.exe`. A VTL0 dump may contain the kernel state under inspection while omitting the monitor's private VTL1 state.[^source-3]

[^source-3]: Yarden Shafir, *HyperGuard – Secure Kernel Patch Guard*, [part 1, “SKPG Initialization”](https://windows-internals.com/hyperguard-secure-kernel-patch-guard-part-1-skpg-initialization/).
