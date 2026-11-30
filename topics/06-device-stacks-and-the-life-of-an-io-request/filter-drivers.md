# Filter drivers

[Chapter 06 — Device Stacks and the Life of an I/O Request](../../06-device-stacks-and-the-life-of-an-io-request.md)

A filter participates in the stack to observe or modify selected operations. Placement determines what the filter sees: a request may already have been translated by a higher layer. For operations it passes through, the filter must preserve the lower driver's parameter and completion contract.[^sym-9]

The Windows Endpoint Security Platform preview shows how a minifilter appears in a dump. In Elastic’s inspection of `wesp.sys`, the driver object had no device objects and its major-function slots pointed to `nt!IopInvalidDeviceRequest`. Filter Manager nevertheless listed seven instances of `wesp` at altitude 329500. The driver imported `FLTMGR!FltCreateCommunicationPort`, and the Object Manager namespace contained the connection port `\ESPFilterPort`. These observations identify the filter’s position and its user-mode connection mechanism. To attribute an individual I/O to the filter, look for its callback on the request’s stack or a matching operation record. [Elastic’s preview driver inspection](https://www.elastic.co/security-labs/blog/windows-endpoint-security-platform-wesp)

[Attaching a device under the I/O database lock](../../field-notes/06-device-stacks-and-the-life-of-an-io-request/filter-drivers.md)

Locate each filter relative to the function driver and PDO, then check the major function it handles. Attachment proves the filter is on this stack. An operation trace distinguishes observation, modification and simple forwarding.

[^sym-9]: Referencing the top device in an attached stack — `nt!IoGetAttachedDeviceReference`, line 477,455 in `ntoskrnl.26200.8737.c`.
