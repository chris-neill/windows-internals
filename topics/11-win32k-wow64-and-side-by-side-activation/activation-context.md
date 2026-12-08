# Activation context

[Chapter 11 — Win32k, WOW64, and Side-by-Side Activation](../../11-win32k-wow64-and-side-by-side-activation.md)

An activation context carries manifest-derived bindings for DLL dependencies, COM classes, and window classes. A thread can temporarily activate a context that takes precedence over the process default.

For a binding failure, examine the active context on the thread that performed the lookup. After the thread deactivates that context, the process default alone cannot explain the earlier choice.

![Illustrated states show context A active, context B pushed above A, and A active again after deactivation with the cookie returned when B was activated.](../../img/activation-context-scope.svg)

### Diagnosing a failed deactivation

Suppose A is active, the thread activates B, and the caller then supplies A’s cookie while B is still active. On build 26300.10075, `RtlDeactivateActivationContext` checks the cookie’s stack identifier against the current TEB’s activation stack before searching the frames. For a nonzero cookie of the expected type and a nonempty stack, the point of failure narrows the diagnosis.[^cookie]

| Observation in the deactivation routine | Interpretation |
| --- | --- |
| The stack identifier comparison fails | The cookie identifies a different stack. The routine raises `STATUS_INVALID_PARAMETER` before searching the frames. |
| The stack identifier matches and the search exhausts the frame chain | No eligible frame on this stack has the supplied cookie. The routine raises `0xC0150010`. |
| The search finds the cookie beneath the active frame | A newer activation is above the requested one, as in the A/B example. The routine raises exception `0xC015000F` with the located frame and the active frame in its exception information. |

In WinDbg, select the thread that attempted deactivation. Follow `TEB.ActivationContextStackPointer` and inspect `StackId` before walking from `ActiveFrame` through the previous-frame links. For the ordinary successful pop in the figure, the active frame matches the cookie and its predecessor becomes active again.[^cookie]

[^cookie]: `ntdll.dll.26300.10075.c`, `RtlDeactivateActivationContext`, lines 40,827–40,859 (flags, cookie, and stack identity), 40,860–40,889 (frame search and exception data), and 40,891–40,902 (restoring the previous frame).

[ActivateActCtx](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-activateactctx) · [DeactivateActCtx](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-deactivateactctx)
