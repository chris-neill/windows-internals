# COM activation and class factories

[Chapter 11 — Win32k, WOW64, and Side-by-Side Activation](../../11-win32k-wow64-and-side-by-side-activation.md)

COM activation introduces another name-resolution step. For an ordinary class, a client can ask COM for the class object and then ask its factory to create an instance. With the class moniker, the client passes a display name beginning with `clsid:` to `CoGetObject` and can request `IClassFactory` as the result of binding. A later `CreateInstance` on that factory creates the application object.[^source-3]

If binding returns a factory and `CreateInstance` then fails, class-object resolution succeeded. Inspect the status from instance creation.

[^source-3]: *Creating COM Objects with the Class Moniker (CoGetObject)*, “The Class Moniker and CoGetObject”.
