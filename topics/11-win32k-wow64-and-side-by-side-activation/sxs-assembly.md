# SxS assembly

[Chapter 11 — Win32k, WOW64, and Side-by-Side Activation](../../11-win32k-wow64-and-side-by-side-activation.md)

Side-by-side assemblies give a dependency an identity that can include version, architecture, and publisher information. A shared assembly can serve several applications, while a private assembly accompanies its application. [Manifest](manifest.md)-based binding lets applications with different dependencies coexist on one installation.

If two installations contain the same DLL basename, compare the requested assembly version and architecture with the selection in the binding trace. Then match that selection to the path in the image-load record for this process.
