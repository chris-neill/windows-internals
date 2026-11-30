# CM callback

[Chapter 08 — The Configuration Manager, Registry Hives, and Key Objects](../../08-the-configuration-manager-registry-hives-and-key-objects.md)

CmRegisterCallbackEx registers a driver for [registry](configuration-manager.md) operation notifications. The notification class identifies the operation and whether the callback runs before or after it. A preoperation callback can influence supported operations, while a postoperation callback can inspect the result. Interpreting the argument block requires using the structure associated with that notification class.[^sym-7]

The query, set and explicit-flush services each have paths through the Configuration Manager callback dispatcher. A frame in that common routine therefore identifies neither a write nor a flush by itself. Decode the notification class and the enclosing service before attributing a change to a hive or a write to its backing file.[^nt-evidence-3]

For a value write, decode `Argument1` as a `REG_NOTIFY_CLASS`. With `RegNtPreSetValueKey`, `Argument2` points to a `REG_SET_VALUE_KEY_INFORMATION` whose `ValueName` identifies the value. With `RegNtPostSetValueKey`, it points to a `REG_POST_OPERATION_INFORMATION`. Its `Status` gives the operation result presented to that callback.

[Microsoft Learn — Registry notification classes and argument structures](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nc-wdm-ex_callback_function)

[^sym-7]: Implementation entry point — `nt!CmRegisterCallbackEx`, line 1,822,532 in `ntoskrnl.26200.8737.c`.

[^nt-evidence-3]: `ntoskrnl.26200.8737.c`, `nt!NtSetValueKey` (line 1,358,835), `nt!NtQueryValueKey` (line 1,886,693), `nt!NtFlushKey` (line 1,789,314).
