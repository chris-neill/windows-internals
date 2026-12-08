# ELAM

[Chapter 10 — Access Tokens, Integrity Policy, and Platform Protection](../../10-access-tokens-integrity-policy-and-platform-protection.md)

Early Launch Antimalware gives a qualifying antimalware driver an early opportunity to classify boot-start [drivers](../06-device-stacks-and-the-life-of-an-io-request/driver-types.md). Windows applies boot policy to those classifications when deciding which drivers to initialize. Classification, signature validation, and the subsequent runtime behavior of a driver are distinct sources of information.[^sym-11]

To explain why a boot driver ran, correlate its ELAM classification with the configured boot policy and the eventual load event.

[^sym-11]: Registration for boot-driver notifications — `nt!IoRegisterBootDriverCallback`, line 1,091,698 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!IoRegisterBootDriverCallback` (lines 1,114,525–1,114,550).

### WESP during early boot

On build 26300.10075, `wesp_elam.sys` registers a boot-driver callback with `IoRegisterBootDriverCallback`. A separate registration through `CmRegisterCallbackEx` supplies a registry callback. A stack in the latter places the driver on a registry operation. Establishing a boot-driver classification requires evidence from the boot-driver callback.[^early]

The runtime driver, `wesp.sys`, calls `wait_for_elam_cm_stop` on registry callback paths. The helper checks shared state before waiting. Once initialization reaches the expected state, it can acquire rundown protection and inspect the event state under a shared lock. Only the branch with the event enabled calls `ZwWaitForSingleObject`. In a dump, that wait frame inside the helper distinguishes a thread waiting on the event from one still waiting for initialization. A frame in the helper alone leaves both possibilities open.[^early]

[^early]: `wesp_elam.sys.26300.10075.c`, boot callback registration, lines 6,969–6,981, and registry callback registration, lines 14,877–14,887. `wesp.sys.26300.10075.c`, `wesp::elam::elam_sync::wait_for_elam_cm_stop`, lines 71,157–71,183, and registry callback call site, lines 76,108–76,119.
