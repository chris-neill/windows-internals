# Win32k interfaces

[Chapter 11 — Win32k, WOW64, and Side-by-Side Activation](../../11-win32k-wow64-and-side-by-side-activation.md)

Window management, drawing, composition, and display-driver operations cross different interfaces. The historical path through the canonical display driver illustrates one arrangement used with desktop composition. When reading a graphics stack, locate the boundary between constructing a drawing operation, composing surfaces, and submitting work to the graphics device.[^sym-3]

Distinguish a USER/GDI service entry from compositor or graphics submission events. A draw request, DWM composition and presentation can involve different processes or threads. To tell when the result became visible, follow it through presentation.

[Historical display-driver interface](../../field-notes/11-win32k-wow64-and-side-by-side-activation/win32k-interfaces.md)

[^sym-3]: Retrieving GUI process state from NT — `nt!PsGetProcessWin32Process`, line 532,894 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!PsGetProcessWin32Process` (lines 552,273–552,276).
