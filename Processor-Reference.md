# Processor Reference

Six processors appear in this repo. Four are stock AutoPkg and behave exactly as they do
in a macOS `.munki` recipe. Two — `CimianInfoCreator` and `CimianImporter` — are supplied
by the [Cimian fork of AutoPkg](https://github.com/rodchristiansen/autopkg/tree/add-cimian-support)
and have no macOS equivalent under those names.

| Processor | Recipes using it | Origin |
|---|---|---|
| `URLDownloader` | 32 | stock AutoPkg |
| `EndOfCheckPhase` | 32 | stock AutoPkg |
| `CimianInfoCreator` | 32 | Cimian fork |
| `CimianImporter` | 32 | Cimian fork |
| `URLTextSearcher` | 13 | stock AutoPkg |
| `GitHubReleasesInfoProvider` | 6 | stock AutoPkg |

The tables below document the arguments **as this repository uses them**. The processors
live in the AutoPkg fork, not in this repo, so for the complete contract of your installed
version — including any input variable no recipe here sets, and the true defaults — run:

```powershell
autopkg processor-info CimianInfoCreator
```

Where a default is not verifiable from this repository, the table says so rather than
guessing.

---

## CimianInfoCreator

Builds the Cimian pkgsinfo item from the downloaded installer plus editorial metadata.
This is the equivalent of the inline `pkginfo` dictionary in a macOS `.munki` recipe, with
the difference that it also *reads* the installer to extract the version and product
identity that Munki's `MunkiImporter` would derive from a `.app` bundle's `Info.plist`.

Every one of the 32 recipes calls it, always immediately after `EndOfCheckPhase`.

### Input variables

| Variable | Type | Required | Used by | Notes |
|---|---|---|---|---|
| `pkg_path` | string (path) | yes | 32/32 | Always `"%pathname%"`, the output of `URLDownloader`. |
| `installer_type` | string | yes | 32/32 | One of `msi`, `exe`, `msix` in this repo. Must match the artefact actually downloaded, and must match the value passed to `CimianImporter`. |
| `cimian_info_name` | string | yes | 32/32 | Always `"%NAME%"`. Becomes the package's `name` — the identity a manifest refers to. |
| `cimian_info_category` | string | yes | 32/32 | Editorial grouping. See [Conventions](Conventions#categories). |
| `cimian_info_developer` | string | yes | 32/32 | Vendor as displayed, e.g. `Blender Foundation`, `Igor Pavlov`. |
| `cimian_info_description` | string | yes | 32/32 | One to three sentences, written as a YAML folded block (`>`). |
| `cimian_info_icon_name` | string | yes | 32/32 | Always `"%NAME%.png"`. Names the icon file in the Cimian repo's icon store; it does not create one. |
| `cimian_info_version` | string | no | 3/32 | Overrides the version the processor would otherwise read from the installer. Set only when that reading is known to be wrong. |

`cimian_info_version` is the important optional one. Three recipes set it, each for a
documented reason:

| Recipe | Value | Reason, from the recipe's own comment |
|---|---|---|
| `Blender-x64` | `"%version%"` | Blender's MSI ships with an empty `ProductVersion` property, so the processor falls back to `0.0.0`. |
| `Blender-arm64` | `"%version%"` | Same defect on the ARM64 MSI. |
| `Firefox-arm64` | `"%version%"` | The Mozilla EXE installer stub reports its own internal `FileVersion` (~18.x), not the real Firefox version. |

Behaviour visible from those comments: for an `msi` the processor reads the MSI
`ProductVersion` property and falls back to `0.0.0` when it is empty; for an `exe` it
reads the binary's `FileVersion` resource. Both are documented in the source recipes and
are the two failure modes you will hit most often when adding a new application. See
[Troubleshooting](Troubleshooting#version-comes-out-wrong).

### Output variables

`CimianInfoCreator` produces the assembled pkgsinfo for `CimianImporter` to consume; the
two are always used as a pair and no recipe in this repo reads an individual output
variable of the info creator by name. Run `autopkg processor-info CimianInfoCreator` for
the exported names on your installation.

---

## CimianImporter

Copies the installer item into the Cimian repo, writes the pkgsinfo item, and records the
installer hash. This is the direct equivalent of `MunkiImporter`.

Every one of the 32 recipes calls it, always as the last processor.

### Input variables

| Variable | Type | Required | Used by | Notes |
|---|---|---|---|---|
| `pkg_path` | string (path) | yes | 32/32 | Always `"%pathname%"`. Repeated from `CimianInfoCreator`; the two are not chained implicitly. |
| `installer_type` | string | yes | 32/32 | Must be the same value passed to `CimianInfoCreator`. |
| `cimian_subdirectory` | string (relative path) | yes | 32/32 | Destination inside the Cimian repo, e.g. `apps/browsers`. The analogue of `MunkiImporter`'s `repo_subdirectory`. Always `apps/<category-slug>` here. |
| `supported_architectures` | list of string | yes | 32/32 | `x64`, `arm64`, or both. A per-architecture recipe passes `["%ARCHITECTURE%"]`; a universal one lists both literally. |
| `catalogs` | list of string | yes | 32/32 | Always `[Development, Testing]` across the whole repo. |
| `unattended_install` | boolean | yes | 32/32 | `true` in all 32 recipes. |
| `unattended_uninstall` | boolean | yes | 32/32 | `true` in 22, `false` in 10. |
| `installer_switches` | list of string | no | 16/32 | Silent-install arguments passed to the installer. Omitted for MSI and MSIX, where Cimian supplies the silent switches itself. |
| `blocking_applications` | list of string | no | 5/32 | Process names, without `.exe`, that must not be running for the install to proceed. |
| `postinstall_script` | string (PowerShell) | no | 2/32 | Inline PowerShell run after a successful install. |

### `installer_switches` by installer family

The values are not arbitrary — they are dictated by the installer framework the vendor
used. All 16 uses in the repo fall into four groups.

| Installer framework | Switches used here | Recipes |
|---|---|---|
| Inno Setup | `VERYSILENT`, `NORESTART`, `SUPPRESSMSGBOXES`, `NOCANCEL`, `SP-`, `DIR="..."`, `MERGETASKS=!runcode` | Git (both), VisualStudioCode (both) |
| NSIS | `/S`, `/NCRC`, `D=...` | 7-Zip-arm64, Firefox-arm64, Krita, Steam, UnityHub (both), VLC (both) |
| .NET bundle | `/install`, `/quiet`, `/norestart` | DotNetRuntime (both), DotNetSDK (both) |
| MSI / MSIX | none — omitted entirely | the remaining 16 recipes |

Two things to note. NSIS takes its install directory as `D=` and it must be the **last**
argument, which is why `VLC` lists `/S`, `/NCRC`, then `D=C:\Program Files\VideoLAN\VLC`
in that order. Inno Setup takes `DIR="..."` and tolerates any position. Never mix the two
conventions; a switch the installer does not recognise is usually ignored silently, and
you get an interactive installer on a fleet endpoint.

The Visual Studio Code recipe illustrates a third category of switch — one that changes
post-install behaviour rather than the install itself. `MERGETASKS=!runcode` suppresses the
"launch VS Code" task so the editor does not open on a machine nobody is sitting at.

### `blocking_applications`

Five recipes set it, all of them browsers or an application that holds file locks:

| Recipe | Value |
|---|---|
| `Chrome` | `chrome` |
| `Edge-x64`, `Edge-arm64` | `msedge` |
| `Firefox-x64`, `Firefox-arm64` | `firefox` |

Same semantics as Munki's `blocking_applications`: the install is deferred rather than
forced while a listed process is running. Names are given without the `.exe` extension.

### `postinstall_script`

Two recipes set it — `VLC-x64` and `VLC-arm64` — both with the same script, and both for
the same reason: the NSIS installer drops a public desktop shortcut with no switch to
suppress it, so the recipe removes it afterwards.

```yaml
postinstall_script: |
  $shortcutPattern = 'C:\Users\Public\Desktop\VLC*.lnk'
  $matchingShortcuts = Get-ChildItem -Path $shortcutPattern -ErrorAction SilentlyContinue
  foreach ($shortcut in $matchingShortcuts) {
    Remove-Item $shortcut.FullName -Force -ErrorAction SilentlyContinue
  }
```

Three properties of that script are worth copying if you write your own. It is idempotent
— running it twice is harmless. It never fails — `-ErrorAction SilentlyContinue` on both
calls means a missing shortcut does not turn a successful install into a failed one. And
it uses a literal single-quoted string so the backslashes in the path survive YAML block
scalar parsing unchanged.

Use a YAML literal block scalar (`|`), not a folded one (`>`). A folded scalar joins lines
and will destroy a PowerShell script.

### Output variables

`CimianImporter` reports what it wrote — the pkgsinfo path and whether the item was
actually new. No recipe in this repo consumes those, since it is always the terminal
processor. Run `autopkg processor-info CimianImporter` for the names on your installation.

---

## URLDownloader (stock)

| Variable | Type | Used by | Notes |
|---|---|---|---|
| `url` | string | 26/32 | Omitted in the six `GitHubReleasesInfoProvider` recipes, which set `url` upstream. |
| `filename` | string | 32/32 | The name the cached download is saved under. |

Key outputs used downstream: `%pathname%` (the path of the downloaded file, passed to both
Cimian processors) and `%download_changed%`.

`URLDownloader` performs conditional requests using ETag and Last-Modified, so an
unchanged vendor artefact is not re-fetched. That is what makes the evergreen-URL recipes
— the ones with no version-discovery stage at all — cheap to run on a schedule.

### `filename` conventions in this repo

| Pattern | Used by | Example |
|---|---|---|
| `"%NAME%-%ARCHITECTURE%.<ext>"` | most per-architecture recipes | `Slack-arm64.msix` |
| `"%NAME%.<ext>"` | universal recipes | `Chrome.msi` |
| `"%NAME%-%ARCHITECTURE%-%version%.<ext>"` | PowerShell (both) | `PowerShell-x64-7.5.0.msi` |

Only the PowerShell recipes put the version in the cached filename. Everything else
overwrites a single cache file per architecture and relies on `URLDownloader`'s
conditional request to decide whether that is a new artefact.

---

## URLTextSearcher (stock)

| Variable | Type | Used by | Notes |
|---|---|---|---|
| `url` | string | 13/13 | The page, feed or JSON endpoint to fetch. |
| `re_pattern` | string (Python regex) | 13/13 | Must match, or the recipe fails. |
| `result_output_var_name` | string | 13/13 | Names the output variable that receives the `match` group. |

The output variable names chosen across the repo are `msi_url`, `exe_url`,
`cyberduck_msi_url`, `relative_url`, `vlc_filename`, `version`, and `VERSION`. There is no
enforced convention; name it for what it holds.

Named groups other than `match` become output variables under their own name. Blender
relies on this, capturing `match` (the URL) and `version` (the version) from one pattern:

```yaml
re_pattern: '(?P<match>https://[^"]*/blender-(?P<version>[0-9]+\.[0-9]+(?:\.[0-9]+)?)-windows-x64\.msi)'
```

Two recipes use the searcher to produce a *fragment* rather than a whole URL, then compose
the download URL by concatenation. 7-Zip-arm64 captures a relative href and prefixes the
host; VLC captures a bare filename and appends it to the directory URL it was scraped
from:

```yaml
- Processor: URLDownloader
  Arguments:
    url: "%DOWNLOAD_URL%%vlc_filename%"
    filename: "%NAME%-%ARCHITECTURE%.exe"
```

---

## GitHubReleasesInfoProvider (stock)

| Variable | Type | Used by | Notes |
|---|---|---|---|
| `github_repo` | string `owner/name` | 6/6 | `ip7z/7zip`, `git-for-windows/git`, `osquery/osquery`, `PowerShell/PowerShell`. |
| `asset_regex` | string (Python regex) | 6/6 | Selects one asset from the release. Anchor it. |
| `include_prereleases` | boolean | 6/6 | `false` in all six recipes. |

It sets `url` and `version` for the following `URLDownloader`, which is why those six
recipes give `URLDownloader` only a `filename`.

Anchoring matters. Compare `'^7z[\d]+-x64\.msi$'` (fully anchored, 7-Zip) with
`'Git-[\d.]+-64-bit\.exe$'` (end-anchored, Git). An unanchored pattern will happily match
a `.sha256` sidecar or a portable archive and import the wrong artefact.

---

## Processors this repo does not use

Worth knowing about, since they are common in Munki recipes and their absence here is
informative.

| Processor | Why it is absent |
|---|---|
| `CodeSignatureVerifier` | No recipe in this repo verifies a code signature. See [Troubleshooting](Troubleshooting#code-signature-and-hash-verification). |
| `Unarchiver`, `DmgCreator`, `PkgCreator`, `AppDmgVersioner` | macOS packaging steps with no Windows analogue. |
| `Versioner`, `PlistReader` | Version extraction is done inside `CimianInfoCreator`, or scraped by `URLTextSearcher`. |
| `MunkiImporter`, `MunkiCatalogBuilder` | Replaced by `CimianImporter`. |
| `StopProcessingIf` | Not used; no recipe in this repo has a conditional stop. |
