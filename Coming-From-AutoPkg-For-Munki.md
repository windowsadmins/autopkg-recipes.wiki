# Coming From AutoPkg For Munki

Everything you know about AutoPkg still applies. The recipe format, processor model,
`%VARIABLE%` substitution, the download cache, `--check`, overrides and trust info are
unchanged — they are the same AutoPkg. What changes is the tail end of the chain and the
shape of the artefact being handled.

## The one-line translation

A `.munki` recipe ends in `MunkiImporter` and writes a pkginfo plist into a Munki repo.
A `.cimian.recipe.yaml` ends in `CimianImporter` and writes a pkgsinfo item into a Cimian
repo. Everything before that is stock AutoPkg on both platforms.

## Side-by-side

| macOS / Munki | Windows / Cimian |
|---|---|
| `Foo.munki.recipe` (plist XML) | `Foo.cimian.recipe.yaml` (YAML) |
| `.download` + `.pkg` + `.munki` chain | one self-contained recipe |
| `ParentRecipe` | not used — no recipe in this repo has one |
| `MunkiImporter` | `CimianImporter` |
| inline `pkginfo` dict | `CimianInfoCreator` processor arguments |
| `repo_subdirectory` | `cimian_subdirectory` |
| `MUNKI_REPO` preference | the equivalent repo preference on the Cimian fork — check `autopkg processor-info CimianImporter` |
| `makecatalogs` | catalog rebuild in your Cimian repo tooling |
| DMG or ZIP holding a `.app` | MSI, MSIX, or silent-capable EXE |
| version from `Info.plist` `CFBundleShortVersionString` | version from MSI `ProductVersion` or EXE `FileVersion` |
| `CodeSignatureVerifier` | not used by any recipe here |
| `AppDmgVersioner`, `Versioner`, `Unarchiver` | not applicable |
| `blocking_applications` | `blocking_applications` — same key, same meaning |
| `unattended_install` | `unattended_install` — same |
| `postinstall_script` (bash/python) | `postinstall_script` (PowerShell) |
| `installs` array from the `.app` bundle | product code / registry detection done by Cimian |

## Five differences that will actually catch you out

### 1. There is no repackaging step

You are used to a `.pkg` recipe existing because Munki cannot install a `.app` out of a
DMG. On Windows the vendor artefact is already the installable unit. There is no
`PkgCreator` equivalent in this workflow, no `.pkg` recipe layer, and no build step — the
bytes you download are the bytes Cimian installs. This collapses the classic three-recipe
chain into one file. See [Recipe Types](Recipe-Types).

### 2. Silent installation is your problem, not the format's

A macOS flat package installs silently by definition. A Windows EXE installs silently only
if you pass the switch its particular installer framework expects, and there is no way to
discover that from the file. Inno Setup wants `VERYSILENT`; NSIS wants `/S`; a .NET bundle
wants `/install /quiet /norestart`; a vendor's own bootstrapper wants whatever they chose.

Get it wrong and the installer usually does not fail — it opens a window on a machine
nobody is sitting at and waits. Sixteen of the 32 recipes here carry
`installer_switches` — precisely the sixteen whose `installer_type` is `exe` — and the
values were established by testing,
not by inference. MSI and MSIX need none, which is the strongest practical argument for
preferring an MSI whenever the vendor ships one.

### 3. Version extraction is much less reliable

`CFBundleShortVersionString` is right essentially always. Its Windows counterparts are
right most of the time, and the exceptions are nasty.

An MSI can ship with an empty `ProductVersion` — Blender does — and the processor falls
back to `0.0.0`. An EXE can be a small stub whose `FileVersion` describes the stub rather
than the payload; Mozilla's ARM64 installer reports about `18.x` while Firefox itself is
in the 140s.

Both cases are handled the same way, by scraping the real version and passing
`cimian_info_version` explicitly. Three of the 32 recipes do this, each with a comment
saying why. Always check the version on a recipe's first real run. On macOS you would not
bother; here it is the single highest-value check you can make.

### 4. No icon extraction

AutoPkg on macOS can pull an icon straight out of the `.app` bundle it just downloaded.
No recipe here does that. Every recipe sets `cimian_info_icon_name: "%NAME%.png"`, which
*names* an icon file — it does not produce one. You supply the PNG in the Cimian repo's
`icons/` directory yourself, or the software catalog shows a placeholder.

### 5. Architecture is explicit

Universal binaries removed architecture from macOS packaging as a day-to-day concern. On
Windows, x64 and ARM64 are separate artefacts from separate URLs, and sometimes in
different formats from the same vendor — 7-Zip and Firefox are both MSI on x64 and EXE on
ARM64 in this repo, and Firefox's ARM64 build additionally needs a version override that
the x64 build does not.

Every recipe declares `supported_architectures`. Applications with one universal installer
list both and have no architecture suffix in the filename; the rest ship as a `-x64` /
`-arm64` pair.

## The same recipe, both worlds

A `.munki` recipe for a browser reads roughly like this in shape: a `ParentRecipe`
pointing at the `.download` recipe, then a single `MunkiImporter` step carrying an inline
`pkginfo` dictionary with `catalogs`, `description`, `display_name`, `name` and
`unattended_install`, plus a `repo_subdirectory`.

Here the same intent is expressed with the download inlined and the pkginfo dictionary
split across two processors:

```yaml
  - Processor: URLDownloader
    Arguments:
      url: "%DOWNLOAD_URL%"
      filename: "%NAME%.msi"

  - Processor: EndOfCheckPhase

  - Processor: CimianInfoCreator
    Arguments:
      pkg_path: "%pathname%"
      installer_type: msi
      cimian_info_name: "%NAME%"
      cimian_info_category: Browsers
      cimian_info_developer: Google LLC
      cimian_info_icon_name: "%NAME%.png"
      cimian_info_description: >
        Google Chrome is a fast, secure web browser built for the modern web.
        Enterprise MSI supports machine-wide installation and policy management.

  - Processor: CimianImporter
    Arguments:
      pkg_path: "%pathname%"
      installer_type: msi
      cimian_subdirectory: apps/browsers
      supported_architectures:
        - x64
        - arm64
      catalogs:
        - Development
        - Testing
      blocking_applications:
        - chrome
      unattended_install: true
      unattended_uninstall: false
```

The split is the one structural surprise. Descriptive metadata — name, version, category,
developer, description, icon — goes to `CimianInfoCreator`. Deployment behaviour —
destination, catalogs, architectures, switches, blocking applications, unattended flags,
scripts — goes to `CimianImporter`. `pkg_path` and `installer_type` are passed to *both*,
and must agree.

## Habits to keep

* Run `--check` before a real run. `EndOfCheckPhase` is in every recipe here and works
  exactly as it does on macOS.
* Use overrides for anything site-specific. Same command, same reasoning, same benefit.
  See [Recipe Overrides](Recipe-Overrides).
* Never hand-edit generated package info. This was true of Munki pkginfo and it is true of
  Cimian pkgsinfo, for exactly the same reason: the next run regenerates it and your change
  vanishes without a trace.
* Import to a non-production catalog and promote separately. Every recipe here imports to
  `Development` and `Testing` only.

## Habits to drop

* Looking for the `.download` recipe. There isn't one.
* Assuming the version is right. Check it.
* Assuming a downloaded artefact is verified. No recipe in this repo runs
  `CodeSignatureVerifier` or checks a published checksum; the only integrity control
  available to you is override trust info. See
  [Troubleshooting](Troubleshooting#code-signature-and-hash-verification).
* Reaching for `Unarchiver` when the download is a ZIP. If a vendor only ships a portable
  ZIP, that application is not a good fit for this pipeline as it stands.
