# Windows Architecture and the System Call Path

[Contents](README.md)

Follow a call from an application into the executive. A Win32 function can finish in user mode, call a subsystem server, or invoke a native system service. In the last case, the transition changes the privilege of the executing thread. The same thread can enter the kernel, block there, and eventually return to its caller.

### Reading a service transition

An application thread can be several calls into the kernel and still be partway through opening a file. If you break there, read its stack from caller to callee. The native service identifies the operation the application requested. An Object Manager lookup accounts for the name, and the I/O Manager’s device parser can take over partway through that lookup. Several kernel components can therefore appear on the stack of the original application thread. The saved [trap frame](topics/01-windows-architecture-and-the-system-call-path/trap-frame.md) helps recover the interrupted execution context. To learn whether the caller obtained a handle, follow the service to its return and inspect its status and output.

## In this chapter

<a id="windows-overview"></a>

- [Windows overview](topics/01-windows-architecture-and-the-system-call-path/windows-overview.md)

<a id="minwin"></a>

- [MinWin](topics/01-windows-architecture-and-the-system-call-path/minwin.md)

<a id="kernel-overview"></a>

- [Kernel overview](topics/01-windows-architecture-and-the-system-call-path/kernel-overview.md)

<a id="executive"></a>

- [Executive](topics/01-windows-architecture-and-the-system-call-path/executive.md)

<a id="windows-api"></a>

- [Windows API](topics/01-windows-architecture-and-the-system-call-path/windows-api.md)

<a id="native-api"></a>

- [Native API](topics/01-windows-architecture-and-the-system-call-path/native-api.md)

<a id="user-vs-kernel"></a>

- [User vs kernel](topics/01-windows-architecture-and-the-system-call-path/user-vs-kernel.md)

<a id="system-call"></a>

- [System call](topics/01-windows-architecture-and-the-system-call-path/system-call.md)

<a id="kernel-va-shadow"></a>

- [Kernel virtual address shadow](topics/01-windows-architecture-and-the-system-call-path/kernel-va-shadow.md)

<a id="ssdt-dispatch"></a>

- [SSDT dispatch](topics/01-windows-architecture-and-the-system-call-path/ssdt-dispatch.md)

<a id="trap-frame"></a>

- [Trap frame](topics/01-windows-architecture-and-the-system-call-path/trap-frame.md)

<a id="exception-handling"></a>

- [Exception handling](topics/01-windows-architecture-and-the-system-call-path/exception-handling.md)

<a id="kpcr"></a>

- [KPCR](topics/01-windows-architecture-and-the-system-call-path/kpcr.md)

<a id="kuser-shared-data"></a>

- [KUSER_SHARED_DATA](topics/01-windows-architecture-and-the-system-call-path/kuser-shared-data.md)

<a id="event-tracing"></a>

- [From an ETW provider to a decoded record](topics/01-windows-architecture-and-the-system-call-path/event-tracing.md)

[Field notes and listings](field-notes/01-windows-architecture-and-the-system-call-path.md)
