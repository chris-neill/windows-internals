# Identifying package-specific access

[Field notes — Access Tokens, Integrity Policy, and Platform Protection](../10-access-tokens-integrity-policy-and-platform-protection.md)

When inspecting a lowbox token, record the package SID and capability SIDs separately. A grant to the package identifies a particular application; a grant to a capability may be shared by several applications.

[Chapter discussion — AppContainer](../../topics/10-access-tokens-integrity-policy-and-platform-protection/appcontainer.md)

**Build and component scope.** The kernel supplies access checks and emits some operation telemetry. Defender Antivirus owns detection and remediation records. Firmware and the secure kernel own other protection decisions described here.
