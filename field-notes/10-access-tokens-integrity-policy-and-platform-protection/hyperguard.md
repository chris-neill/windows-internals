# HyperGuard stop parameters

[Field notes — Access Tokens, Integrity Policy, and Platform Protection](../10-access-tokens-integrity-policy-and-platform-protection.md)

For a stop of 0x18C, record all four parameters before decoding the failure. The historical parameter descriptions below identify the scope of each value.

```
HYPERGUARD_VIOLATION Parameters

Parameter	Description
1			Type of corrupted region - values listed below.
2			Failure type dependent information.
3			Reserved.
4			Reserved.

Type of corrupted region

1001 : A generic data region
1002 : A page hash mismatch
1004 : A processor IDT
1005 : A processor GDT
1007 : Debug routine modification
1008 : A dynamic code region
1009 : A generic shareable data region
100a : A hypervisor overlay region
100b : A processor mode misconfiguration
100c : An extended processor control register
100d : A secure memory region
100e : A loaded module
100f : A processor state region
1010 : The kernel CFG bitmap
1011 : The virtual address 0 page
1012 : The alternate inverted function table
1013 : An on-demand page verification failed
1016 : A secure image region
1017 : Kernel virtual address protection inconsistency
1101 : Internal context corruption
1102 : IDTR modification
1103 : GDTR modification
```

[Chapter discussion — HyperGuard](../../topics/10-access-tokens-integrity-policy-and-platform-protection/hyperguard.md)

**Build and component scope.** The kernel supplies access checks and emits some operation telemetry. Defender Antivirus owns detection and remediation records. Firmware and the secure kernel own other protection decisions described here.
