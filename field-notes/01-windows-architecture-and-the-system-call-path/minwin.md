# Walking an API-set namespace

[Field notes — Windows Architecture and the System Call Path](../01-windows-architecture-and-the-system-call-path.md)

The listing starts at the PEB and uses offsets relative to the schema base to find names and host entries. Check the schema version before applying these structure definitions.

```
  peb = NtCurrentTeb()->ProcessEnvironmentBlock;
  ApiSetMap = peb->Reserved9[0]; // ApiSetMap
  nsEntry = (PAPI_SET_NAMESPACE_ENTRY)(ApiSetMap->EntryOffset + (ULONG_PTR)ApiSetMap);
  for (i = 0; i < ApiSetMap->Count; i++)
  {
      nameString.Length = (USHORT)nsEntry->NameLength;
      nameString.Buffer = (PWCHAR)((ULONG_PTR)ApiSetMap + nsEntry->NameOffset);
      valueEntry = (PAPI_SET_VALUE_ENTRY)((ULONG_PTR)ApiSetMap + nsEntry->ValueOffset);
      for (j = 0; j < nsEntry->ValueCount; j++)
      {
          valueString.Buffer = (PWCHAR)((ULONG_PTR)ApiSetMap + valueEntry->ValueOffset);
          valueString.Length = (USHORT)valueEntry->ValueLength;
          nameString.Length = (USHORT)valueEntry->NameLength;
          nameString.Buffer = (PWCHAR)((ULONG_PTR)ApiSetMap + valueEntry->NameOffset);
          valueEntry++;
      }
      nsEntry++;
  }
```

[Chapter discussion — MinWin](../../topics/01-windows-architecture-and-the-system-call-path/minwin.md)

**Build and component scope.** The x64 kernel provides the service and exception paths and maps the API-set schema. User-mode import resolution belongs to the loader. The Windows 7 loader example and the x86 service-entry details apply to those environments.
