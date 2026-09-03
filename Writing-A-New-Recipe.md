# Writing A New Recipe

This page builds a recipe from nothing, using `Krita/Krita.cimian.recipe.yaml` as the
worked example. Krita is a good teaching case: the vendor has no GitHub releases feed and
no stable "latest" URL, so the recipe has to scrape; it is an NSIS EXE, so it needs silent
switches; and it is universal, so it exercises the both-architectures form.

The finished file is in the repo. Everything below is the reasoning that produces it.

## Step 1 — Decide what you are actually downloading

Before writing YAML, answer four questions about the vendor.

| Question | Krita's answer |
|---|---|
| What artefact types does the vendor publish for Windows? | An NSIS `-setup.exe` and a portable ZIP. |
| Is there an MSI? | No. Prefer MSI when there is one; there is not. |
| Is there a separate ARM64 build? | No. One x64 installer, which runs on ARM64 under emulation. |
| Where does the download URL come from? | `krita.org/en/download/` links to a versioned URL on `download.kde.org`. |

The first question decides `installer_type`. The third decides whether you write one file
or two. The fourth decides which version-discovery pattern you use.

For Krita: `installer_type: exe`, one universal recipe, `URLTextSearcher` discovery.

Verify the silent switch before you write anything. NSIS installers take `/S`, Inno Setup
takes `VERYSILENT`, and a vendor's custom bootstrapper takes whatever they invented. Run
the installer by hand on a scratch VM with the switch you intend to use and confirm it
completes with no window. A wrong guess here produces a package that hangs on an
interactive prompt on every endpoint in the fleet.

## Step 2 — Create the directory and file

```powershell
New-Item -ItemType Directory C:\CimianAutoPkg\autopkg-recipes\Krita
```

The file is `Krita/Krita.cimian.recipe.yaml` — no architecture suffix, because it is
universal. See [Conventions](Conventions#recipe-filenames).

## Step 3 — Write the header

```yaml
Description: Downloads the latest Krita installer (x64) and imports into Cimian.
Identifier: com.github.autopkg.cimian.Krita
MinimumVersion: "2.7.0"
Input:
  NAME: Krita
  ARCHITECTURE: x64
```

`Description` is one sentence, present tense, naming the artefact and the architecture.
`Identifier` mirrors the filename. `MinimumVersion` is `"2.7.0"` in every recipe here and
must stay quoted.

`Input` holds the values an override may legitimately want to change. Krita needs only
`NAME` and `ARCHITECTURE`. Hoist a `DOWNLOAD_URL` into `Input` as well if your vendor's URL
carries a site-relevant parameter — Firefox does this so that a site can change `lang=en-US`
from an override rather than by forking the recipe.

## Step 4 — Version discovery

Krita's download page links to a fully versioned URL, so a single regex over that page
yields both the URL and, implicitly, the version.

```yaml
Process:
  - Processor: URLTextSearcher
    Arguments:
      url: https://krita.org/en/download/
      re_pattern: '(?P<match>https://download\.kde\.org/stable/krita/[0-9.]+/krita-x64-[0-9.]+-setup\.exe)'
      result_output_var_name: exe_url
```

Three things about that regex are deliberate and worth imitating.

It is **specific to the host and path**, not just the filename. `download\.kde\.org/stable/krita/`
pins it to the stable channel; a looser pattern would happily match a beta link elsewhere
on the same page.

Literal dots are **escaped**. An unescaped `.` matches any character, which is how a
pattern that looks right matches something wrong.

The capture group is named **`match`**, which is what `URLTextSearcher` publishes into the
variable named by `result_output_var_name`. Any *other* named group in the pattern is
published under its own name, which is how Blender gets both a URL and a version out of
one regex.

Test the regex before running the recipe.

```powershell
(Invoke-WebRequest https://krita.org/en/download/).Content -match 'https://download\.kde\.org/stable/krita/[0-9.]+/krita-x64-[0-9.]+-setup\.exe'
```

### Choosing a different discovery pattern

| The vendor... | Use | Example in repo |
|---|---|---|
| publishes on GitHub releases | `GitHubReleasesInfoProvider` | `PowerShell-x64` |
| serves an evergreen "latest" URL | nothing — go straight to `URLDownloader` | `Chrome`, `Steam` |
| links a versioned URL from a page | `URLTextSearcher` with a `match` group | `Krita`, `Edge-x64` |
| publishes the version as data (JSON, RSS) | `URLTextSearcher` with a `version` group | `Firefox-arm64`, `Cyberduck-arm64` |
| serves a directory index | `URLTextSearcher` for the filename, then concatenate | `VLC-x64` |

Prefer a data endpoint over a marketing page whenever one exists. A JSON version feed
changes far less often than a download page's HTML.

## Step 5 — Download

```yaml
  - Processor: URLDownloader
    Arguments:
      url: "%exe_url%"
      filename: "%NAME%-%ARCHITECTURE%.exe"
```

`filename` is what the artefact is called in AutoPkg's download cache, not in the Cimian
repo. Follow `"%NAME%-%ARCHITECTURE%.<ext>"`.

If you used `GitHubReleasesInfoProvider`, omit `url` entirely — the provider already set
it.

## Step 6 — End the check phase

```yaml
  - Processor: EndOfCheckPhase
```

No arguments, always between the download and `CimianInfoCreator`. Without it,
`autopkg run --check` performs a real import.

## Step 7 — Build the pkgsinfo

```yaml
  - Processor: CimianInfoCreator
    Arguments:
      pkg_path: "%pathname%"
      installer_type: exe
      cimian_info_name: "%NAME%"
      cimian_info_category: Design
      cimian_info_developer: KDE
      cimian_info_icon_name: "%NAME%.png"
      cimian_info_description: >
        Krita is a free and open source painting application, designed for
        concept art, illustration, matte and texture painting, and 2D
        animation.
```

`pkg_path` is always `"%pathname%"`. `cimian_info_name` is always `"%NAME%"`.
`cimian_info_icon_name` is always `"%NAME%.png"`.

Pick `cimian_info_category` from the nine already in use before inventing a tenth; see
[Conventions](Conventions#categories). `cimian_info_developer` is the vendor as they write
it themselves — `KDE`, not `KDE e.V.` or `The KDE Project`.

The description uses `>` (folded). Two to three lines. Say what it is, not why it is good.

**Do not add `cimian_info_version` yet.** Let the processor derive the version and check
what it produced. Add the override only if the derived value is wrong, and add a comment
saying why — as Blender and Firefox-arm64 do.

## Step 8 — Import

```yaml
  - Processor: CimianImporter
    Arguments:
      pkg_path: "%pathname%"
      installer_type: exe
      cimian_subdirectory: apps/design
      installer_switches:
        - /S
      supported_architectures:
        - x64
        - arm64
      catalogs:
        - Development
        - Testing
      unattended_install: true
      unattended_uninstall: true
```

`installer_type` is repeated and must match step 7. `cimian_subdirectory` follows the
category: `Design` → `apps/design`.

`supported_architectures` lists both literally because this is the universal case. A
per-architecture recipe writes `- "%ARCHITECTURE%"` instead.

`installer_switches: [/S]` is the NSIS silent switch verified in step 1. An MSI or MSIX
recipe omits this argument entirely.

`catalogs` is always exactly `Development` and `Testing`. Never add `Production`.

`unattended_uninstall` should reflect what you actually tested, not what the neighbouring
recipe says. Ten of the 32 recipes set it `false` because their uninstaller prompts.

## Step 9 — Add a `postinstall_script` only if you must

Krita does not need one. VLC does, because its NSIS installer drops a public desktop
shortcut with no switch to suppress it:

```yaml
      postinstall_script: |
        $shortcutPattern = 'C:\Users\Public\Desktop\VLC*.lnk'
        $matchingShortcuts = Get-ChildItem -Path $shortcutPattern -ErrorAction SilentlyContinue
        foreach ($shortcut in $matchingShortcuts) {
          Remove-Item $shortcut.FullName -Force -ErrorAction SilentlyContinue
        }
```

Use `|`, never `>`. Make it idempotent, and make it incapable of failing — a
postinstall script that throws turns a successful install into a failed one on every
machine.

Before writing a script, check whether an installer switch does the same job. VS Code
suppresses its post-install launch with `MERGETASKS=!runcode` rather than a script.

## Step 10 — Test

Check phase first — this downloads but writes nothing to the repo.

```powershell
autopkg run --check -vv com.github.autopkg.cimian.Krita
```

Then a real run.

```powershell
autopkg run -vv com.github.autopkg.cimian.Krita
```

Read the `CimianInfoCreator` output carefully. The one thing you are looking for is the
version. If it is `0.0.0`, or a number wildly larger than the vendor's real version, stop
and go to [Troubleshooting](Troubleshooting#version-comes-out-wrong) before importing
again.

Then verify on a scratch machine:

* The package appears in the `Development` catalog after the catalogs are rebuilt.
* It installs silently, with no window and no prompt.
* The version Cimian reports afterwards matches what the pkgsinfo claims — this is what
  makes the package converge rather than reinstall on every run.
* The uninstall behaves the way `unattended_uninstall` claims.

## Step 11 — Add the ARM64 sibling, if there is one

If the vendor ships a separate ARM64 build, copy the file to `<Name>-arm64.cimian.recipe.yaml`
and change five things: `Description`, `Identifier`, `ARCHITECTURE`, the download URL or
`asset_regex`, and `supported_architectures`. Everything else stays identical.

Rename the x64 file to `<Name>-x64.cimian.recipe.yaml` at the same time and change its
`Identifier` to match. A universal recipe and a per-architecture pair for the same
application must not coexist.

Beware that the two architectures can differ in more than the URL. 7-Zip is an MSI on x64
and an NSIS EXE on ARM64, so its ARM64 recipe carries an `installer_switches: [/S]` that
the x64 one does not. Firefox is the same shape, with the added twist that its ARM64 EXE
stub reports the wrong `FileVersion` and needs `cimian_info_version`.

## Step 12 — Add the icon

The recipe names `%NAME%.png` but does not create it. Put a PNG of that name in your Cimian
repo's `icons/` directory, or the software catalog shows a placeholder. Unlike macOS, there
is no `.app` bundle for AutoPkg to extract an icon from.

## Complete file

```yaml
Description: Downloads the latest Krita installer (x64) and imports into Cimian.
Identifier: com.github.autopkg.cimian.Krita
MinimumVersion: "2.7.0"
Input:
  NAME: Krita
  ARCHITECTURE: x64

Process:
  - Processor: URLTextSearcher
    Arguments:
      url: https://krita.org/en/download/
      re_pattern: '(?P<match>https://download\.kde\.org/stable/krita/[0-9.]+/krita-x64-[0-9.]+-setup\.exe)'
      result_output_var_name: exe_url

  - Processor: URLDownloader
    Arguments:
      url: "%exe_url%"
      filename: "%NAME%-%ARCHITECTURE%.exe"

  - Processor: EndOfCheckPhase

  - Processor: CimianInfoCreator
    Arguments:
      pkg_path: "%pathname%"
      installer_type: exe
      cimian_info_name: "%NAME%"
      cimian_info_category: Design
      cimian_info_developer: KDE
      cimian_info_icon_name: "%NAME%.png"
      cimian_info_description: >
        Krita is a free and open source painting application, designed for
        concept art, illustration, matte and texture painting, and 2D
        animation.

  - Processor: CimianImporter
    Arguments:
      pkg_path: "%pathname%"
      installer_type: exe
      cimian_subdirectory: apps/design
      installer_switches:
        - /S
      supported_architectures:
        - x64
        - arm64
      catalogs:
        - Development
        - Testing
      unattended_install: true
      unattended_uninstall: true
```

## Checklist before opening a pull request

* Directory named after the application, one recipe per architecture the vendor ships.
* `Identifier` matches the filename and is prefixed `com.github.autopkg.cimian.`.
* `MinimumVersion: "2.7.0"`, quoted.
* `installer_type` identical in both Cimian processors.
* `cimian_subdirectory` agrees with `cimian_info_category`.
* `catalogs` is exactly `Development` and `Testing`.
* `unattended_install: true`, and `unattended_uninstall` set to what you actually tested.
* Silent switches verified by hand on a scratch machine, not inferred.
* The version produced by a real run is correct, or overridden with a comment explaining
  why.
* A comment above any non-obvious download source, version override or script.

More on submission etiquette on [Contributing](Contributing).
