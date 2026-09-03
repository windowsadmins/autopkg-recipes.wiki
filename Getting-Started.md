# Getting Started

This page takes you from nothing to one application imported into a Cimian repo.

## Prerequisites

| Requirement | Why |
|---|---|
| AutoPkg from the Cimian fork | Stock `autopkg/autopkg` has no `CimianInfoCreator` or `CimianImporter`. Install from [rodchristiansen/autopkg, branch `add-cimian-support`](https://github.com/rodchristiansen/autopkg/tree/add-cimian-support). |
| AutoPkg 2.7.0 or newer | Every recipe in this repo sets `MinimumVersion: "2.7.0"`. A run against an older AutoPkg is refused. |
| YAML recipe support | Recipes here are `.cimian.recipe.yaml`. AutoPkg's YAML recipe reader is what parses them. |
| A Cimian repo you can write to | Local directory or a UNC path such as `\\fileserver\share\cimian`. |
| Network access to vendor download hosts | Each recipe reaches a different vendor CDN. A proxy that blocks arbitrary CDNs will break recipes one at a time. |

Confirm the fork is what is actually on your path before anything else. If
`processor-info` cannot find the processor, you are running stock AutoPkg.

```powershell
autopkg processor-info CimianImporter
```

That command is also the authoritative source for the processors' input variables and
their defaults on *your* installed version — this wiki documents how the recipes in this
repo use them, which is not the same thing as the processor's full contract.

## Add the recipe repo

```powershell
autopkg repo-add https://github.com/windowsadmins/autopkg-recipes.git
```

Confirm the recipes are now visible.

```powershell
autopkg list-recipes --search cimian
```

You should see 32 identifiers of the form `com.github.autopkg.cimian.<Name>` or
`com.github.autopkg.cimian.<Name>-<arch>`.

## Point AutoPkg at your Cimian repo

`CimianImporter` needs to know where to write. The preference name is set by the fork, not
by this repo, so read it off your installation rather than copying a value from anywhere:

```powershell
autopkg processor-info CimianImporter
```

The input variable that names the repo root is the direct analogue of `MUNKI_REPO` in a
Munki setup, and like `MUNKI_REPO` it is normally set once as an AutoPkg preference rather
than per recipe. None of the recipes in this repo set it, which is deliberate — a recipe
that pinned a repo path would be unusable by anyone else.

## Do a dry run first

`--check` stops each recipe at `EndOfCheckPhase`, after the download and before anything
is written into the Cimian repo. This is the safe way to see whether a recipe still works
against a live vendor URL.

```powershell
autopkg run --check -v com.github.autopkg.cimian.Chrome
```

A healthy run downloads the MSI (or reports that the cached copy is still current) and
exits without touching the repo.

## Run it for real

```powershell
autopkg run -vv com.github.autopkg.cimian.Chrome
```

`-vv` prints each processor's input and output variables, which is what you want the first
time. The stages you will see, in order, are the ones described on
[Recipe Types](Recipe-Types): download, end of check phase, `CimianInfoCreator`,
`CimianImporter`.

## Reading the output

Two things are produced by a successful run.

**The installer item.** `CimianImporter` copies the downloaded artefact into the Cimian
repo underneath the path given by `cimian_subdirectory`. For Chrome that is
`apps/browsers`. The version is part of the stored item's identity, so a new version does
not overwrite the old one.

**The pkgsinfo item.** A YAML description of the package — name, version, category,
developer, description, icon name, catalogs, installer type, install and uninstall
behaviour, and the hash of the installer item. This is the file Cimian clients ultimately
read, by way of the catalogs. The keys it contains and which of them a recipe controls are
enumerated on [Cimian Import Keys](Cimian-Import-Keys).

They land in the standard Cimian repo layout, which mirrors Munki's closely:

| Directory | Holds |
|---|---|
| `pkgs/` | Installer items, under the path from `cimian_subdirectory` |
| `pkgsinfo/` | The pkgsinfo YAML items |
| `catalogs/` | Generated catalogs, including `All.yaml` |
| `icons/` | Icon files named by `icon_name` |

Both artefacts land in the `Development` and `Testing` catalogs, because that is what every
recipe in this repo declares. Nothing this repo produces goes straight to `Production` — see
[Conventions](Conventions#catalogs-and-promotion).

## Rebuild catalogs

Writing a pkgsinfo item does not by itself make it visible to clients. Cimian's
`makecatalogs` reads every item under `pkgsinfo/`, checks the referenced installer items
under `pkgs/`, and writes the catalogs under `catalogs/` — the same contract as Munki's
`makecatalogs`. Whether `CimianImporter` triggers that itself or whether you run it as a
separate step depends on your Cimian repo tooling, and is not something this recipe repo
defines.

## Running everything

There is no `recipe_list` file in this repo. To run more than one recipe, build your own
list — one identifier per line — and feed it to `autopkg run`.

```powershell
autopkg run --recipe-list C:\CimianAutoPkg\recipe_list.txt
```

Keeping the list outside this repo is intentional: which subset of these 32 recipes your
site runs, and how often, is a site decision. See the next section.

## Scheduling

**This repo does not define a schedule.** There are no GitHub Actions workflows, no cron
definitions, and no pipeline files in the repository — it is recipes and a README only.
Scheduling an AutoPkg run, retaining its logs, and promoting the results out of
`Development` and `Testing` into `Production` are all handled by whatever automation sits
around your Cimian repo. The README is explicit that promotion is "handled by your Cimian
repo's promoter", and the same division applies to scheduling.

A reasonable starting point is a daily scheduled task that runs `autopkg run --check`
against the whole list to detect new versions, and a separate, less frequent, reviewed run
that performs the actual import.

## Every recipe identifier

All 32, so you can copy the ones you want into a list.

```text
com.github.autopkg.cimian.7-Zip-x64
com.github.autopkg.cimian.7-Zip-arm64
com.github.autopkg.cimian.AzureCLI
com.github.autopkg.cimian.Blender-x64
com.github.autopkg.cimian.Blender-arm64
com.github.autopkg.cimian.Chrome
com.github.autopkg.cimian.Cyberduck-x64
com.github.autopkg.cimian.Cyberduck-arm64
com.github.autopkg.cimian.DotNetRuntime-x64
com.github.autopkg.cimian.DotNetRuntime-arm64
com.github.autopkg.cimian.DotNetSDK-x64
com.github.autopkg.cimian.DotNetSDK-arm64
com.github.autopkg.cimian.Edge-x64
com.github.autopkg.cimian.Edge-arm64
com.github.autopkg.cimian.Firefox-x64
com.github.autopkg.cimian.Firefox-arm64
com.github.autopkg.cimian.Git-x64
com.github.autopkg.cimian.Git-arm64
com.github.autopkg.cimian.Krita
com.github.autopkg.cimian.osquery
com.github.autopkg.cimian.PowerShell-x64
com.github.autopkg.cimian.PowerShell-arm64
com.github.autopkg.cimian.Slack-x64
com.github.autopkg.cimian.Slack-arm64
com.github.autopkg.cimian.Steam
com.github.autopkg.cimian.UnityHub-x64
com.github.autopkg.cimian.UnityHub-arm64
com.github.autopkg.cimian.VisualStudioCode-x64
com.github.autopkg.cimian.VisualStudioCode-arm64
com.github.autopkg.cimian.VLC-x64
com.github.autopkg.cimian.VLC-arm64
com.github.autopkg.cimian.Zoom-x64
```

## Keeping the repo current

```powershell
autopkg repo-update https://github.com/windowsadmins/autopkg-recipes.git
```

Recipes change most often because a vendor moved a download page or renamed a release
asset. Pull before a scheduled batch run rather than after one fails.

If you use overrides — and for a fleet-facing pipeline you should — a `repo-update` that
changes a recipe you have an override for is exactly the event AutoPkg's trust info exists
to catch. See [Recipe Overrides](Recipe-Overrides#trust-verification).

## The first three things to check on a new application

In order of how often they go wrong:

1. **The version.** Compare what `CimianInfoCreator` produced against the vendor's release
   notes. An MSI with an empty `ProductVersion` yields `0.0.0`; an EXE stub can report a
   version that has nothing to do with the product. Both are recoverable now and expensive
   later.
2. **The silent switch.** Run the downloaded artefact by hand on a scratch VM with the
   exact `installer_switches` from the recipe. An unrecognised switch is usually ignored
   silently, and you find out when an installer window opens on a fleet endpoint.
3. **Detection.** Install it, then confirm Cimian sees it as installed. If it does not, the
   package reinstalls on every run forever.

## Next

* [Writing A New Recipe](Writing-A-New-Recipe) to add an application.
* [Recipe Overrides](Recipe-Overrides) to change behaviour for your site without forking.
* [Troubleshooting](Troubleshooting) when a vendor changes their download page.
