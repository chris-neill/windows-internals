# Subsystem

[Chapter 11 — Win32k, WOW64, and Side-by-Side Activation](../../11-win32k-wow64-and-side-by-side-activation.md)

Windows divides environment-specific services among user-mode libraries, subsystem servers, and kernel components. A Win32 application can use the Client/Server Runtime Subsystem for some operations and Win32k for GUI services. A Linux workload follows a different route depending on its WSL generation. The interface the application calls is the starting point for identifying the responsible component.

The PE subsystem field identifies the environment the image requests. To determine whether a specific operation reached a subsystem server, follow the calling thread's IPC activity.
