# Querying the secure-process flag

[Field notes — Hyper-V, Virtual Trust Levels, Windows Sandbox, and WSL](../12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl.md)

The example sets `PROCESS_EXTENDED_BASIC_INFORMATION.Size`, calls `ZwQueryInformationProcess` with `ProcessBasicInformation`, and reads `IsSecureProcess` on success. The result describes the target process. The query itself does not show a transition into VTL1.

```
NTSTATUS
IsSecureProcess(
   _In_ HANDLE ProcessHandle,
   _Out_ BOOLEAN *SecureProcess
   )
{
   NTSTATUS status;

   PROCESS_EXTENDED_BASIC_INFORMATION extendedInfo = {0};
 
   PAGED_CODE(); 
  
   extendedInfo.Size = sizeof(extendedInfo);

   status = ZwQueryInformationProcess(
                  ProcessHandle, ProcessBasicInformation, &extendedInfo,
                  sizeof(extendedInfo), NULL);

   if (NT_SUCCESS(status)) {
      *SecureProcess = (BOOLEAN)(extendedInfo.IsSecureProcess != 0);
   }
 
   return status;
}
```

[Chapter discussion — Trustlet](../../topics/12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl/trustlet.md)

**Build and component scope.** The normal kernel exposes Hyper-V discovery, VTL transitions and the pico-provider interface. The secure kernel, hypervisor, Sandbox host components and WSL 2 guest require their own evidence.
