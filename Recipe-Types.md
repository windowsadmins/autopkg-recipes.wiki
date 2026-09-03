# Recipe Types

## One recipe type, one file

On macOS an application usually spreads across three or four recipes: a `.download`
recipe that fetches and verifies the installer, a `.pkg` recipe that repackages it, and a
`.munki` recipe that calls `MunkiImporter`. Each is a separate file with a `ParentRecipe`
key pointing at the one before it.

This repo does not do that. Every application is **one self-contained
`.cimian.recipe.yaml` file** that runs the whole chain in a single `Process` list. There
are no `ParentRecipe` keys anywhere in the repo, and no `.download`, `.pkg` or `.install`
recipes.

The reason is that the repackaging stage does not exist on Windows in the way it does on
macOS. A macOS `.pkg` recipe is there because the downloaded artefact is usually a DMG or
a ZIP holding a `.app` bundle that Munki cannot install directly, so AutoPkg has to build
a flat package around it. A Windows vendor artefact — MSI, MSIX, or a silent-capable EXE
— is already the installable unit. Cimian installs it as delivered. There is nothing to
repackage, so the middle recipe in the classic chain has nothing to do and is omitted.

## The chain that is actually run

Every recipe in this repo is the same four or five stages in the same order.

```text
[version discovery]  ->  URLDownloader  ->  EndOfCheckPhase  ->  CimianInfoCreator  ->  CimianImporter
   (optional)              download          check-mode gate       build pkgsinfo        write to repo
```

| Stage | Processor | Present in | Purpose |
|---|---|---|---|
| Version discovery | `URLTextSearcher` or `GitHubReleasesInfoProvider` | 19 of 32 recipes | Resolve the current version or the current download URL |
| Download | `URLDownloader` | 32 of 32 | Fetch the installer, honouring ETag / Last-Modified caching |
| Check gate | `EndOfCheckPhase` | 32 of 32 | Stop here when the run is `autopkg run --check` |
| Info | `CimianInfoCreator` | 32 of 32 | Inspect the installer and assemble the pkgsinfo item |
| Import | `CimianImporter` | 32 of 32 | Copy the installer into the Cimian repo and write the pkgsinfo |

`CimianInfoCreator` is the analogue of the `pkginfo` dictionary you would inline in a
`.munki` recipe, promoted to a real processor. `CimianImporter` is the analogue of
`MunkiImporter`.

## Version discovery variants

Three patterns cover the whole repo. Which one a recipe uses is decided entirely by what
the vendor publishes.

### No discovery — an evergreen URL

Used where the vendor serves a stable "latest" URL and lets the CDN handle redirection.
`URLDownloader` follows the redirect and its conditional-request handling means nothing
is re-downloaded when the artefact has not changed.

```yaml
- Processor: URLDownloader
  Arguments:
    url: "https://aka.ms/dotnet/%CHANNEL%/dotnet-runtime-win-x64.exe"
    filename: "%NAME%-%ARCHITECTURE%.exe"
```

Recipes using this: AzureCLI, Chrome, DotNetRuntime (both), DotNetSDK (both), Firefox-x64,
Steam, UnityHub (both), VisualStudioCode (both), Zoom-x64.

### `GitHubReleasesInfoProvider`

Used where the vendor's canonical distribution point is GitHub releases. The processor
resolves the newest non-prerelease and sets `url` (and `version`) for the downloader, so
`URLDownloader` is called with only a `filename`.

```yaml
- Processor: GitHubReleasesInfoProvider
  Arguments:
    github_repo: PowerShell/PowerShell
    asset_regex: 'PowerShell-[\d.]+-win-x64\.msi$'
    include_prereleases: false

- Processor: URLDownloader
  Arguments:
    filename: "%NAME%-%ARCHITECTURE%-%version%.msi"
```

Recipes using this: 7-Zip-x64, Git (both), osquery, PowerShell (both).

### `URLTextSearcher`

Used where the download URL or the version has to be scraped out of a page, an RSS feed,
or a JSON endpoint. The `re_pattern` either captures the URL into `%match%` or captures a
version into a named group.

```yaml
- Processor: URLTextSearcher
  Arguments:
    url: https://edgeupdates.microsoft.com/api/products?view=enterprise
    re_pattern: '"Location":"(?P<match>https://[^"]*MicrosoftEdgeEnterpriseX64\.msi)"'
    result_output_var_name: msi_url
```

Recipes using this: 7-Zip-arm64, Blender (both), Cyberduck (both), Edge (both),
Firefox-arm64, Krita, Slack (both), VLC (both).

Note the two distinct shapes. A pattern with a `(?P<match>...)` group produces a URL that
is then handed to `URLDownloader` as `url:`. A pattern with a `(?P<version>...)` group —
as in Firefox-arm64 and Cyberduck-arm64 — produces a version string used either to build
the download URL or to override what `CimianInfoCreator` would otherwise read out of the
binary. Blender's pattern does both at once: it captures the URL as `match` and the
version as `version` from the same regex.

## `EndOfCheckPhase`

Identical in role to macOS. It marks the boundary between "work out whether there is
anything new" and "do the import". `autopkg run --check` stops at this processor, which
makes it safe to poll for new versions without touching the Cimian repo. Every recipe in
this repo places it immediately after `URLDownloader` and immediately before
`CimianInfoCreator`.

## A worked end-to-end example

`Blender/Blender-x64.cimian.recipe.yaml` is the most instructive recipe in the repo
because it exercises every stage and works around a real vendor defect.

```yaml
Description: Downloads the latest Blender MSI installer (x64) and imports into Cimian.
Identifier: com.github.autopkg.cimian.Blender-x64
MinimumVersion: "2.7.0"
Input:
  NAME: Blender
  ARCHITECTURE: x64

Process:
  - Processor: URLTextSearcher
    Arguments:
      url: https://www.blender.org/download/
      re_pattern: '(?P<match>https://[^"]*/blender-(?P<version>[0-9]+\.[0-9]+(?:\.[0-9]+)?)-windows-x64\.msi)'
      result_output_var_name: msi_url

  - Processor: URLDownloader
    Arguments:
      url: "%msi_url%"
      filename: "%NAME%-%ARCHITECTURE%.msi"

  - Processor: EndOfCheckPhase

  - Processor: CimianInfoCreator
    Arguments:
      pkg_path: "%pathname%"
      installer_type: msi
      cimian_info_name: "%NAME%"
      cimian_info_version: "%version%"
      cimian_info_category: Modeling
      cimian_info_developer: Blender Foundation
      cimian_info_icon_name: "%NAME%.png"
      cimian_info_description: >
        Blender is a free and open source 3D creation suite supporting the
        entirety of the 3D pipeline — modelling, rigging, animation,
        simulation, rendering, compositing and motion tracking.

  - Processor: CimianImporter
    Arguments:
      pkg_path: "%pathname%"
      installer_type: msi
      cimian_subdirectory: apps/modeling
      supported_architectures:
        - "%ARCHITECTURE%"
      catalogs:
        - Development
        - Testing
      unattended_install: true
      unattended_uninstall: true
```

Reading it stage by stage:

1. `URLTextSearcher` fetches `blender.org/download` and applies the regex. The
   `(?P<match>...)` group becomes `%msi_url%` because that is what
   `result_output_var_name` names. The nested `(?P<version>...)` group becomes `%version%`
   as a side effect — named groups other than `match` are published as output variables
   under their own names.
2. `URLDownloader` fetches `%msi_url%` and saves it as `Blender-x64.msi` in the recipe's
   download cache. It sets `%pathname%` to the file it wrote and `%download_changed%` to
   whether anything was actually fetched.
3. `EndOfCheckPhase` ends a `--check` run here.
4. `CimianInfoCreator` opens the MSI at `%pathname%` and builds the pkgsinfo. Blender's
   MSI ships with an empty `ProductVersion` property, so without intervention the version
   would come out as `0.0.0`; `cimian_info_version: "%version%"` overrides it with the
   4.5.1-style version scraped in step 1. The remaining `cimian_info_*` arguments are
   editorial metadata that no installer carries.
5. `CimianImporter` copies the MSI into the Cimian repo under `apps/modeling`, computes
   the installer item hash, writes the pkgsinfo YAML alongside it, and stamps it into the
   `Development` and `Testing` catalogs.

The same read applies to every other recipe; only the discovery stage differs.

## Recipe types this repo deliberately does not have

| Munki-world recipe type | Status here |
|---|---|
| `.download` | Not used. Download steps are inlined in the single recipe. |
| `.pkg` | Not applicable. Windows vendor artefacts are already installable. |
| `.munki` | Replaced by `.cimian.recipe.yaml`. |
| `.install` | Not present. |
| `.jss` / `.intune` / other endpoints | Not present. |
| `.recipe` (plist XML) | Not present. YAML only. |

See [Recipe Overrides](Recipe-Overrides) for the one file type that lives *outside* this
repo and is the correct place for site-specific values.
