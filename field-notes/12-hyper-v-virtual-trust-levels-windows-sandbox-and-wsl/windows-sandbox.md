# A Sandbox configuration example

[Field notes — Hyper-V, Virtual Trust Levels, Windows Sandbox, and WSL](../12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl.md)

The XML below is an example configuration. Its mapped-folder and logon settings apply to the instance launched with that file.

```
<Configuration>
  <VGpu>Disable</VGpu>
  <Networking>Disable</Networking>
  <MappedFolders>
    <MappedFolder>
      <HostFolder>C:\Users\Public\Downloads</HostFolder>
      <SandboxFolder>C:\Users\WDAGUtilityAccount\Downloads</SandboxFolder>
      <ReadOnly>true</ReadOnly>
    </MappedFolder>
  </MappedFolders>
  <LogonCommand>
    <Command>explorer.exe C:\users\WDAGUtilityAccount\Downloads</Command>
  </LogonCommand>
</Configuration>
```

[Chapter discussion — Windows sandbox](../../topics/12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/windows-sandbox.md)

**Build and component scope.** The normal kernel exposes Hyper-V discovery, VTL transitions and the pico-provider interface. The secure kernel, hypervisor, Sandbox host components and WSL 2 guest require their own evidence.
