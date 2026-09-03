# FAQ

### Can I run these with stock AutoPkg?

No. `CimianInfoCreator` and `CimianImporter` only exist in the
[Cimian fork](https://github.com/rodchristiansen/autopkg/tree/add-cimian-support).
Stock `autopkg/autopkg` fails with an unknown-processor error at the fourth step of every
recipe. Confirm which one you have with `autopkg processor-info CimianImporter`.

### Where are the `.download` and `.pkg` recipes?

There aren't any. Each application is a single self-contained recipe. The `.pkg` layer
exists on macOS because Munki cannot install a `.app` out of a DMG; a Windows MSI, MSIX or
silent EXE is already the installable unit, so there is nothing to repackage. See
[Recipe Types](Recipe-Types).

### Why YAML instead of plist?

The repo is YAML-only — `.cimian.recipe.yaml`, no XML anywhere. YAML supports comments,
which plist does not, and the recipes here lean on that heavily: the comment above
7-Zip's `GitHubReleasesInfoProvider` explaining why the vendor's own download page is
unusable is the most valuable line in that file.

### Why does every recipe import to `Development` and `Testing` and never `Production`?

Because an AutoPkg run is unattended and unreviewed by definition. The two-catalog default
puts a human or a promotion policy between a vendor's newest build and your fleet. The
README is explicit that promotion is your Cimian repo promoter's job. Do not add
`Production` to a recipe to save a step.

### How do I change the Firefox language, or the .NET channel?

With an override, not by editing the recipe. Those values are hoisted into `Input`
precisely so an override can reach them.

```powershell
autopkg make-override com.github.autopkg.cimian.Firefox-x64
```

See [Recipe Overrides](Recipe-Overrides).

### Which recipes are affected when a vendor changes their download page?

The 13 that use `URLTextSearcher` — 7-Zip-arm64, Blender (both), Cyberduck (both), Edge
(both), Firefox-arm64, Krita, Slack (both) and VLC (both). The six using
`GitHubReleasesInfoProvider` break only if the release asset naming changes, and the
evergreen-URL recipes break only if the vendor retires the URL. See
[Troubleshooting](Troubleshooting#download-url-rot).

### The version came out as `0.0.0`. What happened?

The MSI shipped with an empty `ProductVersion` property, so `CimianInfoCreator` fell back
to `0.0.0`. Blender does this on both architectures, which is why both Blender recipes
scrape the version from the download URL and pass `cimian_info_version` explicitly. The fix
is the same for any application with the same defect.

### The version came out much *higher* than the real one. Is that worse?

Yes, considerably. `0.0.0` sorts below everything and makes the package unpickable, which
is obvious immediately. A version that is too high sorts *above* every real release, so
the package looks current, no update ever supersedes it, and nothing appears wrong until
someone notices the fleet is months behind. Mozilla's ARM64 EXE stub reports about `18.x`
against a real Firefox version in the 140s; the recipe scrapes Mozilla's own JSON version
feed instead. See
[Troubleshooting](Troubleshooting#a-recipe-produces-a-version-that-sorts-above-real-releases).

### Do these recipes verify code signatures?

No. No recipe in this repo runs `CodeSignatureVerifier` or checks a vendor-published
checksum. Integrity rests on HTTPS to the vendor's own host and on AutoPkg's override
trust info, which you have to set up yourself. If you need signature verification before
an artefact reaches your fleet, that is currently a gap; see
[Troubleshooting](Troubleshooting#code-signature-and-hash-verification).

### Why does 7-Zip have an MSI on x64 and an EXE on ARM64?

Because the vendor only publishes an MSI for x64. Firefox is the same shape — its recipe
description records that "Mozilla only ships an EXE for Windows-on-ARM; there is no arm64
MSI". Two recipes for the same application can differ in installer type, silent switches
and version handling, so never assume the ARM64 sibling is a copy with a different URL.

### Why do some recipes have installer switches and others none?

MSI and MSIX are installed silently by Cimian without recipe-supplied switches. An EXE
needs the switch its particular installer framework expects, and there is no way to
determine that from the file. All 16 `exe` recipes carry `installer_switches`, in four
framework-specific groups. See
[Processor Reference](Processor-Reference#installer_switches-by-installer-family).

### Can I just fix a bad package by editing its pkgsinfo in the Cimian repo?

No — it is generated output. The next AutoPkg run for that application regenerates it and
your edit disappears with no conflict, no warning and no diff. The application will start
misbehaving again on some future Tuesday when the vendor ships an update, long after
anyone connects it to the edit. Fix the recipe.

### Where do icons come from?

You supply them. Every recipe sets `cimian_info_icon_name: "%NAME%.png"`, which names a
file in the Cimian repo's `icons/` directory but does not create one. Unlike macOS, there
is no `.app` bundle for the recipe to extract an icon from.

### Is there a `recipe_list` in the repo?

No, and there is no schedule either — no CI workflows, no cron, no pipeline files. Which
subset of these recipes your site runs, how often, and how results are promoted are all
site decisions handled by the automation around your Cimian repo. See
[Getting Started](Getting-Started#scheduling).

### How do I add an application?

Follow [Writing A New Recipe](Writing-A-New-Recipe), which builds one end to end. The two
steps people skip are verifying the silent switch by hand on a scratch machine, and
checking that the version produced by a real run is actually correct.

### Why is `pkg_path` and `installer_type` repeated in both Cimian processors?

Because they are two independent processors, not a chain. `CimianInfoCreator` reads the
artefact to build the pkgsinfo; `CimianImporter` reads it again to store it and hash it.
If the two `installer_type` values disagree, the pkgsinfo describes one thing and the repo
holds another.

### Which processor do I put a given setting on?

Descriptive metadata — name, version, category, developer, description, icon — goes on
`CimianInfoCreator`. Deployment behaviour — subdirectory, catalogs, architectures,
switches, blocking applications, unattended flags, scripts — goes on `CimianImporter`.

### What is the difference between `installer_switches` and a `postinstall_script`?

`installer_switches` changes how the vendor's installer runs; a `postinstall_script` runs
afterwards to clean up something the installer did that no switch can prevent. Prefer a
switch. VS Code suppresses its post-install launch with `MERGETASKS=!runcode`; VLC has to
use a script because NSIS gives it no switch to stop the public desktop shortcut.

### My `postinstall_script` came out on one line and broke. Why?

You used the folded block scalar `>` instead of the literal `|`. Folded scalars join lines
into running prose, which is right for a description and fatal for a script.

### Where does the installer end up in the Cimian repo?

Under `pkgs/`, at the path given by `cimian_subdirectory` — `apps/browsers` for Chrome,
`apps/dev` for Git, and so on. The pkgsinfo item goes under `pkgsinfo/`, the generated
catalogs under `catalogs/`, and icons under `icons/`.

### I set a key in a pkgsinfo and nothing happened. Why no error?

The pkgsinfo reader ignores unmatched properties, so a misspelled or unsupported key is
dropped silently rather than rejected. Nothing validates a pkgsinfo against the schema.
Check the spelling on [Cimian Import Keys](Cimian-Import-Keys) — and note that a top-level
`installer_type` does not survive catalog generation; what clients read is `installer.type`.

### Can I use these recipes to target something other than Cimian?

Not directly. `CimianImporter` is the terminal processor and writes to a Cimian repo. The
first half of each recipe — the download and version-discovery stages — is stock AutoPkg
and would carry over to any other importer you substituted, but that would be a different
recipe collection.
