# Cimian AutoPkg Recipes

AutoPkg recipes that download the latest Windows installers for common software and
import them into a [Cimian](https://github.com/windowsadmins/cimian) repo.

If you already run AutoPkg on macOS, this repo is the Windows counterpart of a
`*.munki` recipe collection. Where a Munki recipe ends in `MunkiImporter` and writes a
pkginfo plist into a Munki repo, a recipe here ends in `CimianImporter` and writes a
Cimian pkgsinfo item into a Cimian repo. The download half of the pipeline —
`URLDownloader`, `URLTextSearcher`, `GitHubReleasesInfoProvider`, `EndOfCheckPhase` — is
stock AutoPkg and behaves exactly as it does on macOS.

Two things are different, and they are the reason this repo exists:

* **Recipes are YAML, not plist.** Every recipe is a `.cimian.recipe.yaml` file. There
  are no `.plist` or `.recipe` XML files in this repo at all.
* **The import processors are `CimianInfoCreator` and `CimianImporter`**, supplied by
  the [Cimian fork of AutoPkg](https://github.com/rodchristiansen/autopkg/tree/add-cimian-support).
  Stock `autopkg` from `autopkg/autopkg` does not have them and cannot run these recipes.

## Quick start

Add the repo to your AutoPkg recipe search path.

```powershell
autopkg repo-add https://github.com/windowsadmins/autopkg-recipes.git
```

List what is available.

```powershell
autopkg list-recipes --search cimian
```

Run one recipe end to end.

```powershell
autopkg run -v com.github.autopkg.cimian.Chrome
```

The full first-run walkthrough, including what you need installed and where the output
lands, is on [Getting Started](Getting-Started).

## What is in the repo

32 recipes across 19 applications, one directory per application:

| Application | Recipes | Installer type | Cimian subdirectory |
|---|---|---|---|
| 7-Zip | `7-Zip-x64`, `7-Zip-arm64` | msi (x64), exe (arm64) | `apps/utilities` |
| AzureCLI | `AzureCLI` | msi | `apps/dev` |
| Blender | `Blender-x64`, `Blender-arm64` | msi | `apps/modeling` |
| Chrome | `Chrome` | msi | `apps/browsers` |
| Cyberduck | `Cyberduck-x64`, `Cyberduck-arm64` | msi | `apps/utilities` |
| DotNetRuntime | `DotNetRuntime-x64`, `DotNetRuntime-arm64` | exe | `apps/dev` |
| DotNetSDK | `DotNetSDK-x64`, `DotNetSDK-arm64` | exe | `apps/dev` |
| Edge | `Edge-x64`, `Edge-arm64` | msi | `apps/browsers` |
| Firefox | `Firefox-x64`, `Firefox-arm64` | msi (x64), exe (arm64) | `apps/browsers` |
| Git | `Git-x64`, `Git-arm64` | exe | `apps/dev` |
| Krita | `Krita` | exe | `apps/design` |
| osquery | `osquery` | msi | `apps/security` |
| PowerShell | `PowerShell-x64`, `PowerShell-arm64` | msi | `apps/utilities` |
| Slack | `Slack-x64`, `Slack-arm64` | msix | `apps/comms` |
| Steam | `Steam` | exe | `apps/interactive` |
| UnityHub | `UnityHub-x64`, `UnityHub-arm64` | exe | `apps/interactive` |
| VisualStudioCode | `VisualStudioCode-x64`, `VisualStudioCode-arm64` | exe | `apps/dev` |
| VLC | `VLC-x64`, `VLC-arm64` | exe | `apps/video` |
| Zoom | `Zoom-x64` | msi | `apps/comms` |

Applications with a single universal installer (Chrome, AzureCLI, Krita, osquery, Steam)
have no architecture suffix and declare both `x64` and `arm64` as supported. Everything
else ships a per-architecture recipe pair.

## Contents

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Prerequisites, adding the repo, running your first recipe, reading the output |
| [Recipe Types](Recipe-Types) | The download → info → import chain, and why this repo does not split it across files |
| [Processor Reference](Processor-Reference) | `CimianInfoCreator` and `CimianImporter` arguments, plus the stock processors used here |
| [Writing A New Recipe](Writing-A-New-Recipe) | Step-by-step for adding an application, worked on a real recipe |
| [Recipe Overrides](Recipe-Overrides) | What belongs in an override, and what must never be hand-edited in generated pkgsinfo |
| [Cimian Import Keys](Cimian-Import-Keys) | The pkgsinfo keys a recipe controls — the equivalent of a Munki recipe's `pkginfo` dict |
| [Conventions](Conventions) | Naming, identifiers, versions, categories, subdirectories, catalogs |
| [Coming From AutoPkg For Munki](Coming-From-AutoPkg-For-Munki) | Side-by-side translation of every Munki habit |
| [Troubleshooting](Troubleshooting) | URL rot, wrong versions, versions that sort above real releases, hash and signature failures |
| [Contributing](Contributing) | Pull request expectations for a new recipe |
| [FAQ](FAQ) | Short answers to the questions a Munki admin asks first |

## License

Apache License 2.0.
