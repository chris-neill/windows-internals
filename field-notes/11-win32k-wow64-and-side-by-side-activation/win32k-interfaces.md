# Historical display-driver interface

[Field notes — Win32k, WOW64, and Side-by-Side Activation](../11-win32k-wow64-and-side-by-side-activation.md)

In the CDD path, `EngQueryW32kCddInterface` obtains the `W32KKCDD_INTERFACE`. The presentation worker handles operations such as dirty-region updates and GDI flushing. Use the display-driver generation when identifying this path in a stack.

[Chapter discussion — Win32k interfaces](../../topics/11-win32k-wow64-and-side-by-side-activation/win32k-interfaces.md)

**Build and component scope.** The kernel exposes Win32 callout and callback boundaries. Win32k, WOW64 user-mode components, the loader and COM implement different portions of the chapter. Earlier x86 conversion details are historical.
