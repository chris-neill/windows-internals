# Process callback

[Chapter 03 — Process and Thread Lifecycles, Images, and Notifications](../../03-process-and-thread-lifecycles-images-and-notifications.md)

PsSetCreateProcessNotifyRoutine registers for [process](process.md) [creation](process-creation.md) and exit. The extended interface supplies creation information such as the image name and command line when available. At creation, the callback runs before the new process's initial [thread](thread.md) starts executing application code. An extended callback can return a creation failure through PS_CREATE_NOTIFY_INFO.CreationStatus.[^sym-14]

For an extended process-create callback, inspect the presence and contents of PS_CREATE_NOTIFY_INFO. The create notification can represent an attempt whose CreationStatus later indicates failure. Correlate it with the eventual outcome before counting a successful launch.

[^sym-14]: Implementation entry point — `nt!PsSetCreateProcessNotifyRoutineEx`, line 1,164,343 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!PsSetCreateProcessNotifyRoutineEx` (lines 1,190,353–1,190,356).
