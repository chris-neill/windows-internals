# A WOW64 return sequence on x64

[Field notes — Win32k, WOW64, and Side-by-Side Activation](../11-win32k-wow64-and-side-by-side-activation.md)

The two instructions below are from an older return sequence. They copy the data-segment selector into the stack-segment register. Check the actual transition stub before interpreting the segment state on another system.

```
mov ecx, ds
mov ss, ecx
```

[Chapter discussion — WOW64](../../topics/11-win32k-wow64-and-side-by-side-activation/wow64.md)

**Build and component scope.** The kernel exposes Win32 callout and callback boundaries. Win32k, WOW64 user-mode components, the loader and COM implement different portions of the chapter. Earlier x86 conversion details are historical.
