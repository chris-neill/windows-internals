# Manifest

[Chapter 11 — Win32k, WOW64, and Side-by-Side Activation](../../11-win32k-wow64-and-side-by-side-activation.md)

An application or assembly manifest supplies XML metadata used to construct an activation context. Its declarations can affect assembly binding and registration-free activation of COM classes and interfaces. When investigating a binding decision, inspect the manifest alongside the context active on the calling thread.

Distinguish an embedded or external manifest's declarations from the binding Windows actually selected. Activation-context tracing can show the requested dependency, search and selected assembly or failure. Finding the manifest proves that the declaration exists.
