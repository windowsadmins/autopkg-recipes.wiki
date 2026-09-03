# Conventions

Every convention on this page is derived from the 32 recipes actually in the repository,
not from an aspirational style guide. Where the repo is inconsistent, this page says so.

## Directory layout

One directory per application, named after the application exactly as the recipe's `NAME`
input is spelled.

```text
Slack/
  Slack-x64.cimian.recipe.yaml
  Slack-arm64.cimian.recipe.yaml
Chrome/
  Chrome.cimian.recipe.yaml
```

There are no shared or common directories, no `SharedProcessors`, and no top-level
`recipe_list`. The only non-recipe files in the repository are `README.md`, `LICENSE` and
`.gitignore`.

## Recipe filenames

```text
<Name>.cimian.recipe.yaml            universal
<Name>-<arch>.cimian.recipe.yaml     architecture-specific
```

`<arch>` is `x64` or `arm64`, lower case, and nothing else appears in the repo. The
double extension matters: `.cimian` is the recipe *type* (the position `.munki` occupies
on macOS) and `.recipe.yaml` tells AutoPkg it is a YAML recipe rather than a plist.

A universal recipe — one file covering both architectures — is used when the vendor ships
a single installer that works on both. Five applications qualify: Chrome, AzureCLI, Krita,
osquery and Steam. Everything else has an `-x64` / `-arm64` pair.

Zoom is the one application with only an `-x64` recipe and no ARM64 sibling.

## Identifiers

```text
com.github.autopkg.cimian.<Name>
com.github.autopkg.cimian.<Name>-<arch>
```

The identifier always mirrors the filename, minus the extensions. `cimian` is the segment
that keeps these from colliding with the `.munki` recipes of the same applications in the
public AutoPkg org.

| Recipe file | Identifier |
|---|---|
| `Chrome/Chrome.cimian.recipe.yaml` | `com.github.autopkg.cimian.Chrome` |
| `Slack/Slack-arm64.cimian.recipe.yaml` | `com.github.autopkg.cimian.Slack-arm64` |
| `7-Zip/7-Zip-x64.cimian.recipe.yaml` | `com.github.autopkg.cimian.7-Zip-x64` |

Note that `7-Zip` keeps its hyphen and `osquery` keeps its lower-case first letter — the
convention is the application's own spelling, not a normalised one.

## Application naming

`NAME` is the application name with spaces and punctuation removed, except where the
vendor's own name contains a hyphen.

| Vendor's name | `NAME` in this repo |
|---|---|
| Visual Studio Code | `VisualStudioCode` |
| Unity Hub | `UnityHub` |
| Azure CLI | `AzureCLI` |
| .NET Runtime | `DotNetRuntime` |
| .NET SDK | `DotNetSDK` |
| 7-Zip | `7-Zip` |
| osquery | `osquery` |

`NAME` is not cosmetic. It flows into three places at once: `cimian_info_name` (which
becomes the package identity a Cimian manifest refers to), `cimian_info_icon_name`
(`"%NAME%.png"`), and the downloaded `filename`. Renaming it after a package is in
production breaks manifest references and orphans the icon.

## `MinimumVersion`

Every recipe sets `MinimumVersion: "2.7.0"`, quoted. Keep the quotes — unquoted `2.7.0`
is not a valid YAML number and unquoted `2.7` would parse as a float.

## Input variables

Only four input names appear in the whole repo.

| Input | Recipes | Purpose |
|---|---|---|
| `NAME` | 32 | The application name. |
| `ARCHITECTURE` | 32 | `x64` or `arm64`. Even universal recipes declare one. |
| `DOWNLOAD_URL` | 5 | A static download URL, hoisted into `Input` so an override can replace it. |
| `CHANNEL` | 4 | The .NET release channel, `"10.0"`. |

`ARCHITECTURE` is set in all 32 recipes, but the universal ones do not use it in
`supported_architectures` — they list `x64` and `arm64` literally instead, and
`ARCHITECTURE` only feeds the download filename. That is a small inconsistency in the repo
worth knowing about when reading a universal recipe.

`DOWNLOAD_URL` appears in Chrome, Firefox-x64, Firefox-arm64, VLC-x64 and VLC-arm64. The
principle behind hoisting it is that a value a site might legitimately need to change —
Firefox's `lang=en-US`, for example — belongs in `Input` where an override can reach it,
not buried in a processor argument. See [Recipe Overrides](Recipe-Overrides).

## Versions

Recipes let `CimianInfoCreator` derive the version from the installer, and override it
only when that derivation is provably wrong. Three of 32 override it; each carries a
comment saying why.

The two failure modes both produce a version string that is *worse* than useless because
it still sorts:

* An MSI with an empty `ProductVersion` yields `0.0.0`, which sorts below everything and
  makes the package permanently unpickable.
* An EXE stub whose `FileVersion` describes the stub, not the payload — Mozilla's is
  around `18.x` while Firefox itself is at `14x` — yields a version that sorts *above*
  real releases and can never be superseded.

The second is the dangerous one. See
[Troubleshooting](Troubleshooting#a-recipe-produces-a-version-that-sorts-above-real-releases).

When you do override, scrape the version from a source the vendor controls as data rather
than as presentation. Firefox-arm64 reads
`https://product-details.mozilla.org/1.0/firefox_versions.json`; Cyberduck-arm64 reads an
RSS changelog. Both are far more stable than a marketing download page.

## Categories

`cimian_info_category` is editorial and single-valued. The repo uses nine.

| Category | Applications |
|---|---|
| `Browsers` | Chrome, Edge, Firefox |
| `Communication` | Slack, Zoom |
| `Design` | Krita |
| `Development` | AzureCLI, DotNetRuntime, DotNetSDK, Git, VisualStudioCode |
| `Interactive` | Steam, UnityHub |
| `Modeling` | Blender |
| `Security` | osquery |
| `Utilities` | 7-Zip, Cyberduck, PowerShell |
| `Video` | VLC |

Reuse an existing category before inventing one. A category with a single member is a
category the console will show as clutter.

## Cimian subdirectories

`cimian_subdirectory` is `apps/<slug>` where the slug is the lower-case category, with two
abbreviations.

| Category | `cimian_subdirectory` |
|---|---|
| Browsers | `apps/browsers` |
| Communication | `apps/comms` |
| Design | `apps/design` |
| Development | `apps/dev` |
| Interactive | `apps/interactive` |
| Modeling | `apps/modeling` |
| Security | `apps/security` |
| Utilities | `apps/utilities` |
| Video | `apps/video` |

The mapping is one-to-one across all 32 recipes — no application uses a subdirectory that
disagrees with its category. Keep it that way; the correspondence is what makes the repo
browsable.

## Catalogs and promotion

Every recipe, without exception, declares:

```yaml
catalogs:
  - Development
  - Testing
```

Nothing in this repository imports to `Production`. The README states the intent plainly:
promotion to `Production` is handled by your Cimian repo's promoter, not by AutoPkg. This
is the direct analogue of the common Munki practice of importing to `testing` and
promoting with a separate tool.

Do not add `Production` to a recipe to save a step. An AutoPkg run is unattended and
unreviewed by definition; the whole point of the two-catalog default is that a human or a
promotion policy stands between a vendor's newest build and your fleet.

## Installer types

Three values appear: `msi`, `exe`, `msix`.

| Type | Recipes | Silent switches |
|---|---|---|
| `msi` | 14 | None in the recipe — Cimian supplies MSI silent switches itself. |
| `exe` | 16 | Always required. Framework-specific; see [Processor Reference](Processor-Reference#installer_switches-by-installer-family). |
| `msix` | 2 (Slack) | None in the recipe. |

The correspondence is exact: all 16 `exe` recipes set `installer_switches`, and none of
the 16 `msi` and `msix` recipes do.

The value is passed twice, once to `CimianInfoCreator` and once to `CimianImporter`, and
the two must agree.

Prefer an MSI when the vendor offers one. It gives Cimian a `ProductCode` to detect
against and needs no hand-written silent switches. Two applications in this repo have to
mix types across architectures because the vendor only ships an MSI for one of them:
7-Zip is `msi` on x64 and `exe` on arm64; Firefox is `msi` on x64 and `exe` on arm64, with
the recipe's own description recording that "Mozilla only ships an EXE for Windows-on-ARM;
there is no arm64 MSI".

## Unattended flags

`unattended_install: true` in all 32 recipes — a recipe whose package cannot install
without a user present does not belong in this repo.

`unattended_uninstall` is split: `true` in 22 recipes, `false` in 10. The `false` set is
7-Zip-arm64, 7-Zip-x64, Chrome, Cyberduck (both), Edge (both), Git (both) and
VisualStudioCode-x64/-arm64 — applications whose uninstaller either prompts or cannot be
driven silently with confidence. Setting `unattended_uninstall: true` on one of those
would leave a fleet endpoint waiting at a dialog nobody will ever click.

Do not copy the flag from a neighbouring recipe. Test the uninstall path on a scratch
machine and set it to what you observed.

## Descriptions

Written as a YAML folded block scalar so long text wraps in the file but collapses to
running prose on import.

```yaml
cimian_info_description: >
  7-Zip is a file archiver with a high compression ratio supporting
  7z, LZMA2, XZ, ZIP, GZIP, BZIP2, and TAR formats.
```

Two to three lines, factual, present tense, describing what the application is rather than
why anyone should want it. This text is what a user sees in the Cimian software catalog,
so it is the one field in a recipe with a non-administrator audience.

Use `>` for descriptions and `|` for scripts. Getting these the wrong way round silently
destroys a `postinstall_script`.

## Icons

`cimian_info_icon_name: "%NAME%.png"` in all 32 recipes. The recipe only names the file —
it does not produce one. The PNG has to exist in the Cimian repo's icon store or the
software catalog shows a placeholder. This is one respect in which the Windows workflow is
worse off than macOS, where AutoPkg can extract an icon from the `.app` bundle it just
downloaded.

## Comments

Recipes carry comments only where the code alone would mislead. The pattern throughout the
repo is to record *why a workaround exists*, sited immediately above the step it explains:

```yaml
# 7-zip.org/download.html only hosts MSIs for v23.01 and older; the latest
# releases are published as GitHub assets (7z<VER>-x64.msi).
- Processor: GitHubReleasesInfoProvider
```

That comment is the single most valuable line in the recipe when the URL breaks in two
years. Write one whenever you pick a non-obvious source, override a version, or add a
`postinstall_script`.
