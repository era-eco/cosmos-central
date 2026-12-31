# ERA Cosmos Central

Versioned ERA Nebula packages for ERA 0.3.0 beta. These ERA implementations expose selected APIs and do not execute Python libraries. Experimental flags are recorded in catalog.v2.json. Archives contain portable ERA facades without native binaries.

Configure the registry in PowerShell and load a package in a fresh project.

```powershell
$env:ERA_COSMOS_REGISTRY_URL = 'https://raw.githubusercontent.com/era-eco/cosmos-central/main/catalog.v2.json'
era load pandas as pd
```

On Linux and macOS use `export ERA_COSMOS_REGISTRY_URL=https://raw.githubusercontent.com/era-eco/cosmos-central/main/catalog.v2.json`.

Use `use pd` in your ERA source. Exported types retain their names, such as `Pandas`. Commit the generated project manifest and lockfile. Use `era cosmos sync --frozen` for repeatable installation.

Each package release has its archive hash in the release notes and catalog. Never replace an existing version with different bytes. Report issues at https://github.com/era-eco/era/issues.
