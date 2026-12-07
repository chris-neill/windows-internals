# ELAM

[Chapter 10 — Access Tokens, Integrity Policy, and Platform Protection](../../10-access-tokens-integrity-policy-and-platform-protection.md)

Early Launch Antimalware gives a qualifying antimalware driver an early opportunity to classify boot-start [drivers](../06-device-stacks-and-the-life-of-an-io-request/driver-types.md). Windows applies boot policy to those classifications when deciding which drivers to initialize. Classification, signature validation, and the subsequent runtime behavior of a driver are distinct sources of information.[^sym-11]

To explain why a boot driver ran, correlate its ELAM classification with the configured boot policy and the eventual load event.

[^sym-11]: Registration for boot-driver notifications — `nt!IoRegisterBootDriverCallback`, line 1,091,698 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!IoRegisterBootDriverCallback` (lines 1,114,525–1,114,550).
