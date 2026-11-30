# Object filtering

[Chapter 02 — The Object Manager, Namespaces, and Handles](../../02-the-object-manager-namespaces-and-handles.md)

Registered [Object Manager](object-manager.md) [callbacks](../03-process-and-thread-lifecycles-images-and-notifications/notification-callback.md) observe selected handle operations on supported object types. A preoperation callback can restrict certain requested rights during handle creation or duplication. The postoperation notification describes the outcome. When interpreting a reduced-access process handle, inspect both the original request and the rights available after callback processing.

Registration, preoperation processing and postoperation processing appear as distinct routines in the Windows 11 build 26200.8737 decompilation. Registration inserts entries by altitude on the object type. A registered callback can receive matching operations. To attribute an access-mask change to a filter, inspect the preoperation arguments for that handle operation and the eventual granted access.[^nt-evidence-3]

The final handle entry records the rights granted. To attribute a reduction to a particular callback, capture the access mask before and after that callback.

[^nt-evidence-3]: `ntoskrnl.26200.8737.c`, `nt!ObRegisterCallbacks` (line 1,644,442), `nt!ObpCallPreOperationCallbacks` (line 1,578,179), `nt!ObpCallPostOperationCallbacks` (line 1,578,359).
