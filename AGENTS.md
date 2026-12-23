# Reown .NET

The code in `src/` ships twice: as NuGet packages for .NET and as Unity (UPM) packages. Unity compiles the same source files, so a change in `Reown.Core*`, `Reown.Sign*` or `Reown.WalletKit` reaches both. Only `Reown.Core.Network.WebSocket` is NuGet-only.

## Build and test

```bash
dotnet build Reown.NoUnity.slnf
dotnet test Reown.NoUnity.slnf --filter Category=unit
dotnet test -m:1 Reown.NoUnity.slnf --filter Category=integration
```

- Add `--framework net9.0` to run one target. CI runs net8.0, net9.0 and net10.0.
- Integration tests talk to the live relay, so run them one project at a time (`-m:1`). Set `PROJECT_ID` to use your own project instead of the default one.
- Give every test `[Trait("Category", "unit")]` or `[Trait("Category", "integration")]`. CI filters on it, so a test without one never runs.
- `Reown.NoUnity.slnf` leaves out the `*.Unity` packages, so a passing .NET build says nothing about them. Unity CI compiles them, except `Reown.AppKit.Solana.Unity`, which no CI job compiles.
- Unity playmode tests need a desktop build target, because they use the desktop AppKit layout.

## Constraints

- Keep `src/` on C# 9, WalletKit included, because Unity compiles it. Test projects can use C# 12.
- Commit a `.meta` file with every new file or folder in a Unity package. Unity ignores files without one when the package is installed.
- `Directory.Packages.props` covers only the .NET build. If Unity also compiles the code that uses a new dependency, add its DLL to `src/Reown.Unity.Dependencies` or the UPM package to `package.json`.
- In WebGL builds AppKit creates no sign client. It drives the web AppKit through `AppKit.jslib`, so Core and Sign changes do not affect it, and a new AppKit feature needs its own WebGL implementation.
- Write concise XML docs on client-facing SDK types and members, because they are the API reference users see in their editor. Skip them on internal members whose purpose is obvious.

## Versions and releases

- Change the version only in `<DefaultVersion>` in `src/Directory.Build.props`. CI copies it to the Unity packages and version constants.
- Open PRs against `develop`, with a conventional commit title.
- Merging a new version into `main` publishes it to NuGet and creates the Unity tags. A published version cannot be replaced.
