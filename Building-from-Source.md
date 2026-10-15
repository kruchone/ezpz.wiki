## Building

No SDK or IDE is needed: Windows includes the C# compiler ezpz uses.

```bat
build.bat
```

This produces `ezpz.exe` in the repository folder. To rebuild while a copy is running, give another name: `build.bat ezpz-new.exe`.

The source is C# 5 and WinForms, in `src\`, compiled for .NET Framework 4.8. The companion mod is Lua, in `mod\` ([EZPZ Server Tools](EZPZ-Server-Tools)).

## Testing tips

- `ezpz.exe --page N` opens on page N.
- Set the `EZPZ_HOME` environment variable to a folder to give ezpz separate settings, so you can test against a throwaway server without touching your real ones.

## Releases and develop builds

| | Where | For |
|---|---|---|
| **Stable** | [Latest release](https://github.com/kruchone/ezpz/releases/latest) | Running your server |
| **Develop** | [Develop build](https://github.com/kruchone/ezpz/releases/tag/develop-build) pre-release | Trying the newest features. May have bugs; keep backups. |

A develop build's version, shown in the title bar, looks like `1.2.0-dev.12+a8414f3`: the upcoming version, the build number and the commit.

## Branches

- `main` holds released code. Releases are tagged `vX.Y.Z` and built automatically.
- `develop` collects work for the next release, and every push updates the Develop build.
- Features are built on `feature/<name>` branches off `develop` and merged back through a pull request.

Every push and pull request is built by GitHub Actions.
