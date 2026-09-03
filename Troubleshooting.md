# Troubleshooting

Symptom, cause, fix. Start every investigation with a verbose check run — it downloads but
writes nothing into the Cimian repo, so it is always safe.

```powershell
autopkg run --check -vv com.github.autopkg.cimian.<Name>
```

`-vv` prints each processor's inputs and outputs, which is normally enough to see exactly
which stage produced the wrong value.

---

## Download URL rot

By far the most common failure. Vendors move download pages, rename release assets and
retire "latest" URLs without notice. Which recipes are exposed depends on the discovery
pattern they use.

| Discovery | Recipes | Breaks when |
|---|---|---|
| `URLTextSearcher` | 13 | The page's HTML changes, the URL shape changes, or the page starts rendering the link with JavaScript |
| `GitHubReleasesInfoProvider` | 6 | The release asset naming changes, or the project stops publishing releases |
| Evergreen URL only | 13 | The vendor retires the URL or changes its redirect target |

### Symptom: the recipe fails at `URLTextSearcher`

**Cause.** The `re_pattern` matched nothing. The pattern is a hard requirement; a failed
match fails the recipe rather than skipping the step.

**Fix.** Fetch the page and test the regex by hand before touching the recipe.

```powershell
(Invoke-WebRequest https://krita.org/en/download/).Content -match 'https://download\.kde\.org/stable/krita/[0-9.]+/krita-x64-[0-9.]+-setup\.exe'
```

If the page no longer contains the link at all, the vendor has probably moved to a
JavaScript-rendered download page. Scraping that is not viable; look for a JSON or RSS
endpoint instead. Two recipes here already do this — Firefox-arm64 reads
`https://product-details.mozilla.org/1.0/firefox_versions.json` and Cyberduck-arm64 reads
`https://version.cyberduck.io/windows/changelog.rss`. A data endpoint is dramatically more
stable than marketing HTML and should be preferred whenever one exists.

Leave a comment above the new step recording what changed. The Cyberduck recipe's comment
— that `iterate-ch/cyberduck` exists on GitHub but publishes no releases, so the API
returns 404 and the MSI has to come from the changelog — is exactly the kind of note that
saves the next person an hour.

### Symptom: the recipe fails at `GitHubReleasesInfoProvider`

**Cause.** No release asset matched `asset_regex`, or the newest release is a prerelease
and `include_prereleases` is `false` (it is `false` in all six recipes that use the
provider).

**Fix.** List the assets on the current release and compare against the pattern.

```powershell
(Invoke-RestMethod https://api.github.com/repos/PowerShell/PowerShell/releases/latest).assets.name
```

Watch for two specific traps. An unauthenticated GitHub API request is rate-limited to a
low hourly count per IP, so a batch run of several GitHub-backed recipes can fail with a
403 that looks like an asset problem but is not — check the response before editing a
regex. And an under-anchored pattern can match the wrong asset entirely: a `.sha256`
sidecar, a debug symbol package, or a portable archive. Compare `'^7z[\d]+-x64\.msi$'`
(fully anchored) against `'Git-[\d.]+-64-bit\.exe$'` (end-anchored only) and prefer the
former.

### Symptom: the evergreen URL now returns 404, or the wrong artefact

**Cause.** The vendor retired the alias or repointed it. `aka.ms` links and vendor
"latest" endpoints do get retired.

**Fix.** Resolve it and see where it actually goes.

```powershell
Invoke-WebRequest -Method Head -MaximumRedirection 5 https://aka.ms/installazurecliwindowsx64
```

If the alias is dead, replace the recipe's static URL with a discovery step rather than
hard-coding whatever versioned URL it currently resolves to — a pinned versioned URL turns
an evergreen recipe into one that silently stops updating.

### Symptom: the download succeeds but the file is an HTML error page

**Cause.** The vendor served a soft 404, an interstitial, or a geo-redirect with a 200
status. `URLDownloader` writes whatever it receives.

**Fix.** Check the size and type of the cached file. A 4 KB "MSI" is an error page. The
subsequent `CimianInfoCreator` step usually fails first, with a confusing error about not
being able to read the installer — that error means "this is not an installer", so look at
the bytes before debugging the processor.

---

## Version comes out wrong

`CimianInfoCreator` derives the version from the artefact: for an `msi` it reads the MSI
`ProductVersion` property, and for an `exe` it reads the binary's `FileVersion` resource.
Both can be wrong, and they fail in opposite directions.

### Symptom: the version is `0.0.0`

**Cause.** The MSI has an empty `ProductVersion` property, and the processor falls back to
`0.0.0`. Blender does this on both architectures — its recipes say so in a comment.

**Effect.** `0.0.0` sorts below everything. The package is effectively unpickable and any
existing install looks newer than the "new" one.

**Fix.** Scrape the real version and pass it explicitly. Blender captures it from the
download URL in the same regex that captures the URL:

```yaml
- Processor: URLTextSearcher
  Arguments:
    url: https://www.blender.org/download/
    re_pattern: '(?P<match>https://[^"]*/blender-(?P<version>[0-9]+\.[0-9]+(?:\.[0-9]+)?)-windows-x64\.msi)'
    result_output_var_name: msi_url
```

Then in `CimianInfoCreator`:

```yaml
    cimian_info_version: "%version%"
```

The named group `match` becomes `%msi_url%` because that is what `result_output_var_name`
says; the named group `version` becomes `%version%` under its own name.

### Symptom: the version does not match what the vendor calls this release

**Cause.** Usually a `FileVersion` that describes something other than the shipped
product — a bootstrapper, an installer framework's own version, or an internal build
number.

**Fix.** Same shape: find an authoritative version source and pass `cimian_info_version`.
Add a comment saying what was wrong, as the existing recipes do.

---

## A recipe produces a version that sorts above real releases

This is the most dangerous version defect and it deserves its own section, because unlike
`0.0.0` it does not look like a failure.

**Symptom.** The package imports cleanly. Nothing errors. Months later you notice the
fleet is running an old build and no update has ever been offered, even though the vendor
has shipped several.

**Cause.** The version string recorded in the pkgsinfo is numerically greater than every
real version the vendor will publish for years. Nothing can supersede it, so the package
is frozen at whatever artefact happened to be current when the bad version was recorded.

The mechanism is worth being precise about, because it explains why the failure is
permanent rather than transient. Cimian compares versions by normalising the string,
splitting on `.`, and comparing the parts element-wise as numbers, treating a missing part
as zero — so `18.0` beats `140.0.2` on the first element and nothing later in the string
can rescue it. When a catalog holds several items with the same `name`, the one with the
greatest version wins. A package stamped with an inflated version therefore stays the
selected item forever, and every genuinely newer import loses the comparison.

There is no plausibility check anywhere in that path. A non-numeric segment is read as
zero rather than rejected, and a version string that cannot be parsed at all compares as
*equal* rather than failing — which means the item that happened to be seen first wins,
and the outcome depends on catalog iteration order rather than on anything you control.
Nothing validates a version, so nothing will tell you it is wrong.

The canonical example is in this repo. Mozilla's Windows-on-ARM installer is a small stub,
and its `FileVersion` resource describes the stub — around `18.x` — while Firefox itself
is in the 140s. Read naively, that stub version is *lower*, but the same class of defect
routinely goes the other way: installer frameworks and bootstrappers frequently carry
four-part build numbers far larger than the product's marketing version. A package stamped
with one of those will never be superseded.

`Firefox-arm64` avoids it by ignoring the EXE entirely and reading Mozilla's own version
feed:

```yaml
- Processor: URLTextSearcher
  Arguments:
    url: https://product-details.mozilla.org/1.0/firefox_versions.json
    re_pattern: '"LATEST_FIREFOX_VERSION":\s*"(?P<version>[0-9]+(?:\.[0-9]+)+)"'
    result_output_var_name: version
```

**How to catch it.** Look at the version on the *first* real run of any new recipe and
compare it against the vendor's release notes. This costs ten seconds and is the single
highest-value check when adding an application. If a package has already been imported
with a bad version, no later import will replace it — you have to remove the bad pkgsinfo
item from the Cimian repo, fix the recipe, and re-import.

**What to avoid.** Do not paper over it by hand-editing the version in the generated
pkgsinfo. The next AutoPkg run regenerates the file and the bad version returns, silently,
with nothing in any diff to explain it. See
[Recipe Overrides](Recipe-Overrides#the-rule-that-matters-most-never-hand-edit-generated-pkgsinfo).

**Related trap.** Two different version *encodings* for the same product will not order the
way you expect under element-wise comparison. A three-component `2026.7.2006` sorts *above*
a four-component `2026.07.20.0632` because the third elements compare as `2006` against
`20`. If an architecture pair ends up on two different version sources — a marketing
version on one and a build stamp on the other — the pair will disagree about which is
newer. Keep both recipes of a pair on the same version source wherever the vendor allows
it.

---

## Code signature and hash verification

**No recipe in this repository verifies a code signature.** `CodeSignatureVerifier` does
not appear anywhere in the collection, and no recipe compares the download against a
vendor-published checksum. State that plainly to yourself before assuming the pipeline
gives you supply-chain assurance that it does not.

What you do have:

| Control | Where it comes from | What it covers |
|---|---|---|
| HTTPS to the vendor's own host | `URLDownloader` | Transport, and that the host is who it claims |
| `installer.hash` in the pkgsinfo | `CimianImporter` computes it at import; the client verifies with SHA-256 | That the artefact Cimian downloads to an endpoint is the artefact that was imported |
| Override trust info | `autopkg verify-trust-info`, if you use overrides | That the recipe itself has not changed unreviewed |

The installer item hash is worth being precise about. It is computed at import time over
whatever `URLDownloader` fetched, so it guarantees the endpoint receives the same bytes the
importer saw — it does not attest that those bytes were the vendor's intended artefact. The
hash protects the repo-to-endpoint path, not the vendor-to-repo path.

It also only protects anything when it is present. If `installer.hash` is absent or empty,
the client accepts the download unconditionally with no verification and no warning. That is
a good reason to look at a generated pkgsinfo at least once for any new application.

### Symptom: a client reports a hash mismatch on an installer item

**Cause.** The bytes in the Cimian repo changed after the pkgsinfo was written. Almost
always this means the installer item was replaced in place — by a manual copy, an
interrupted import, or a repo sync that overwrote a file without updating its pkgsinfo.

**Fix.** Re-run the recipe so importer and pkgsinfo are regenerated together. Never
recompute a hash by hand and paste it into the pkgsinfo: the hash is a verification value,
and hand-editing it converts a detected corruption into an undetected one.

### Symptom: a key you set in a pkgsinfo has no effect

**Cause.** It was misspelled, or it is a key the catalog model does not carry. The pkgsinfo
reader ignores unmatched properties, so neither case produces an error — the key is simply
dropped, silently, and the item behaves as though you never set it.

**Fix.** Check the spelling against [Cimian Import Keys](Cimian-Import-Keys). Note in
particular that `installer_type` at the top level does not survive catalog generation —
what clients read is `installer.type` inside the `installer:` block — and that a scalar
`uninstaller_path` was removed for exactly this reason: it was declared in one model only,
so setting it did nothing at all.

### Symptom: you want signature verification and there isn't any

There is no supported way to add it inside these recipes today, since none of them run a
verifier. The available mitigations, in rough order of value:

* Use overrides with trust info for every recipe you run, so an unexpected upstream recipe
  change stops the run instead of executing.
* Keep discovery pointed at vendor-controlled hosts — the recipes here download from
  `dl.google.com`, `download.mozilla.org`, `aka.ms`, `download.kde.org` and GitHub release
  assets, all first-party.
* Verify signatures out of band before promoting anything from `Development` or `Testing`
  to `Production`. This is the step the two-catalog default exists to make possible.

---

## Install-time failures

These surface on endpoints rather than during the AutoPkg run, but the cause is usually in
the recipe.

### Symptom: the installer opens a window on an endpoint and waits

**Cause.** Wrong or missing `installer_switches`. A Windows installer given a switch it
does not recognise generally ignores it silently and falls back to interactive.

**Fix.** Identify the installer framework and use its switches. Inno Setup takes
`VERYSILENT`, NSIS takes `/S`, a .NET bundle takes `/install /quiet /norestart`. Verify by
running the artefact by hand on a scratch VM with the exact switch list from the recipe —
inference is not good enough. See
[Processor Reference](Processor-Reference#installer_switches-by-installer-family).

### Symptom: an NSIS installer ignores the install directory

**Cause.** NSIS requires `D=` to be the **last** argument on the command line. The VLC
recipe orders its switches `/S`, `/NCRC`, then `D=C:\Program Files\VideoLAN\VLC` for
exactly this reason.

**Fix.** Move `D=` to the end of the `installer_switches` list. Do not mix conventions —
Inno Setup uses `DIR="..."` and tolerates any position; NSIS uses `D=` and does not.

### Symptom: the install never runs because an application is always open

**Cause.** `blocking_applications` names a process that is genuinely always running, so the
install is deferred forever.

**Fix.** Five recipes use this key — Chrome (`chrome`), Edge (`msedge`) and Firefox
(`firefox`) — and all five name a browser a user can be asked to close. Names are given
without `.exe`. Do not list a background service here.

### Symptom: the package reinstalls on every Cimian run

**Cause.** Cimian cannot detect the installed version, so it never converges. Either the
version in the pkgsinfo does not match what the installed product reports, or the detection
target does not exist.

**Fix.** Start with the version — this is the `0.0.0` and stub-`FileVersion` problem
arriving in a different disguise. Confirm what the installed product actually reports, and
make the recipe produce that. The [Cimian Import Keys](Cimian-Import-Keys) page covers what
the pkgsinfo records for detection.

### Symptom: a `postinstall_script` breaks the install

**Cause.** The script threw, or it was written with a folded YAML scalar.

**Fix.** Two rules, both visible in the VLC recipe. Use `|` (literal), never `>` (folded) —
a folded scalar joins the lines and destroys the script. And make the script incapable of
failing: VLC's uses `-ErrorAction SilentlyContinue` on every call, so a missing shortcut
does not turn a successful install into a failed one.

---

## AutoPkg-level failures

### Symptom: unknown processor `CimianImporter`

**Cause.** You are running stock AutoPkg. These processors only exist in the
[Cimian fork](https://github.com/rodchristiansen/autopkg/tree/add-cimian-support).

**Fix.** Install the fork. Confirm with `autopkg processor-info CimianImporter`.

### Symptom: the recipe is refused for being too new

**Cause.** Every recipe sets `MinimumVersion: "2.7.0"`.

**Fix.** Upgrade AutoPkg.

### Symptom: nothing happens and no import occurs

**Cause.** You ran with `--check`. Every recipe has `EndOfCheckPhase` immediately after the
download, so a check run stops before `CimianInfoCreator`. This is working as intended.

### Symptom: the recipe reports no change when the vendor has shipped an update

**Cause.** `URLDownloader` uses conditional requests and the vendor's server answered that
the artefact is unchanged — either correctly, or because the CDN is serving a stale
validator. For the evergreen-URL recipes, which have no version discovery at all, this is
the only signal available.

**Fix.** Confirm against the vendor's release notes. If the artefact really did change and
the cache did not notice, clear the recipe's cached download and re-run.
