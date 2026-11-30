# Historical serial hypervisor debugging setup

[Field notes — Hyper-V, Virtual Trust Levels, Windows Sandbox, and WSL](../12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl.md)

The first block runs on the target. The second starts the demultiplexer on the host. The last block gives the named pipes used by the debugger in this configuration.

Target boot configuration

```
  bcdedit /set dbgtransport kdhvcom.dll

  bcdedit /dbgsettings serial debugport:1 baudrate:115200
  bcdedit /debug on

  bcdedit /hypervisorsettings serial debugport:1 baudrate:115200
  bcdedit /set hypervisorlaunchtype auto
  bcdedit /set hypervisordebug on
```

Host demultiplexer

```
  vmdemux -src com:port=com1 baudrate=115200
```

Debugger pipe names

```
  \\.\pipe\vm1
  \\.\pipe\vm0
```

[Chapter discussion — Hypervisor debug](../../topics/12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/hypervisor-debug.md)

**Build and component scope.** The normal kernel exposes Hyper-V discovery, VTL transitions and the pico-provider interface. The secure kernel, hypervisor, Sandbox host components and WSL 2 guest require their own evidence.
