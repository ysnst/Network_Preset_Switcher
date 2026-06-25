# 2026-06-25 dotnet test runtime

## Context

This workstation resolves `dotnet` to `C:\Program Files (x86)\dotnet\dotnet.exe` by default, which has no SDK. The 64-bit SDK exists at `C:\Program Files\dotnet\dotnet.exe`, but the 64-bit .NET 8 runtime is not installed.

## Next Action

Use the 64-bit SDK explicitly and run tests with x86 architecture:

```powershell
& 'C:\Program Files\dotnet\dotnet.exe' test .\NetworkPresetSwitcher.sln --arch x86
```

If NuGet packages or the x86 host package are not cached yet, the command needs network access for restore.
