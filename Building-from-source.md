Run the app:

```bash
dotnet run --project src/PoorMansFeed
```

Build and test:

```bash
dotnet build
dotnet test
```

Build the release files with the publish script (PowerShell 7 on Windows, `build/publish.ps1`):

```bash
./build/publish.sh                  # win-x64 and osx-arm64
./build/publish.sh osx-arm64        # one runtime
```

Outputs, in `artifacts/` (git-ignored):

- `artifacts/win-x64/PoorMansFeed.exe`: a self-contained single-file app.
- `artifacts/osx-arm64/PoorMansFeed.app`: a self-contained single-file app in a macOS bundle, with the app icon. It is built on a Mac.

The version number comes from `<Version>` in `Directory.Build.props`.

## Project structure

```
PoorMansFeed/
├── PoorMansFeed.slnx
├── Directory.Build.props        # shared settings and the version number
├── global.json                  # SDK version
├── nuget.config                 # package source
├── build/                       # publish.sh and publish.ps1
├── src/
│   ├── PoorMansFeed.Core/   # dataset, database, search, export, exceptions, the cloud range tools and AbuseIPDB (no UI)
│   └── PoorMansFeed/        # Avalonia desktop app
├── tests/
│   └── PoorMansFeed.Tests/
├── LICENSE                      # MIT licence
└── THIRD-PARTY-NOTICES.txt      # licences of the components in the release builds
```
