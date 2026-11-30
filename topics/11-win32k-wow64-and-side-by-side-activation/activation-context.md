# Activation context

[Chapter 11 — Win32k, WOW64, and Side-by-Side Activation](../../11-win32k-wow64-and-side-by-side-activation.md)

An activation context carries manifest-derived bindings for DLL dependencies, COM classes, and window classes. A thread can temporarily activate a context that takes precedence over the process default.

For a binding failure, examine the active context on the thread that performed the lookup. After the thread deactivates that context, the process default alone cannot explain the earlier choice.

![Illustrated states show context A active, context B pushed above A, and A active again after deactivation with the cookie returned when B was activated.](../../img/activation-context-scope.svg)

[ActivateActCtx](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-activateactctx) · [DeactivateActCtx](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-deactivateactctx)
