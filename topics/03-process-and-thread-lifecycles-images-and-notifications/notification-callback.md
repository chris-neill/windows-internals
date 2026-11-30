# Notification callback

[Chapter 03 — Process and Thread Lifecycles, Images, and Notifications](../../03-process-and-thread-lifecycles-images-and-notifications.md)

[Executive](../01-windows-architecture-and-the-system-call-path/executive.md) components publish different observation points. The event that triggered a callback determines which objects exist, which thread is executing, and whether the caller can affect the operation. A process-create notification, an image mapping, and a registry preoperation callback each answer a different question even when they arise during a single launch.[^sym-13]

Identify the registration family and event arguments before interpreting a callback stack. A single operation can generate process, thread and image events, each describing a different milestone.

[^sym-13]: Implementation entry point — `nt!ExReferenceCallBackBlock`, line 87,863 in `ntoskrnl.26200.8737.c`.
