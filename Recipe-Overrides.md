# Recipe Overrides

An override is a small local file that sets `Input` values for a recipe you did not write,
without modifying it. It is the same mechanism as on macOS, and it exists for the same
reason: so that `autopkg repo-update` never conflicts with your local changes.

**This repository contains no overrides, and it should not.** Overrides are site-specific
by definition. They live in your own AutoPkg overrides directory, and if you version them
at all they belong in a private repo, not in the public recipe collection.

## Create one

```powershell
autopkg make-override com.github.autopkg.cimian.Firefox-x64
```

That writes an override into your overrides directory with the parent recipe's `Input`
keys pre-populated. Edit those values; leave everything else alone.

## What an override may change

An override sets `Input` values. It cannot rewrite a `Process` list, so the reachable
surface is exactly the four input names this repo defines.

| Input | Present in | Legitimate reason to override |
|---|---|---|
| `NAME` | all 32 | Almost never. It is the package identity in Cimian and the icon filename. Changing it after deployment orphans manifest references. |
| `ARCHITECTURE` | all 32 | Rarely useful — pick the recipe for the architecture you want instead. |
| `DOWNLOAD_URL` | Chrome, Firefox (both), VLC (both) | Yes. This is the main reason overrides exist here. |
| `CHANNEL` | DotNetRuntime (both), DotNetSDK (both) | Yes. Pin to a different .NET release channel. |

### `DOWNLOAD_URL`

The clearest case. Firefox's URL carries a language:

```yaml
DOWNLOAD_URL: "https://download.mozilla.org/?product=firefox-msi-latest-ssl&os=win64&lang=en-US"
```

A site that deploys `fr` or `de` changes `lang=` in an override. Editing the recipe itself
to do the same thing means every `repo-update` either conflicts or silently reverts you.

### `CHANNEL`

The .NET recipes default to `"10.0"`.

```yaml
Input:
  CHANNEL: "8.0"
```

A site standardised on the previous LTS overrides the channel and gets the same recipe
mechanics against a different release train. Note that `NAME` stays `DotNetRuntime`, so
the resulting Cimian package keeps the same identity — which is what you want if you are
replacing one runtime with another, and *not* what you want if you intend to ship both
side by side. To ship both, you need two package identities, which means a second recipe
rather than an override.

## What an override must not change

An override cannot reach into `Process` arguments in this repo, because the recipes pass
them as literals rather than through `Input`. That is a constraint worth understanding
rather than working around:

| You want to change | Why an override is the wrong tool | Do this instead |
|---|---|---|
| `catalogs` — e.g. import straight to `Production` | The two-catalog default is a safety property of the whole collection, not a preference | Use your Cimian repo's promoter |
| `installer_switches` | The switches are a property of the vendor's installer, identical for everyone | Open a pull request if they are wrong |
| `cimian_subdirectory` | It is derived from the category and must stay consistent across the repo | Open a pull request |
| `cimian_info_version` | Overriding a version per site produces packages that disagree about what a version means | Fix the recipe's discovery |
| `postinstall_script` | Site-specific post-install work is deployment configuration, not packaging | Ship it as a separate Cimian package |

If you genuinely need a different value, the right move is usually a pull request against
the recipe, because the reason is almost always that the recipe is wrong for everyone
rather than just for you.

## The rule that matters most: never hand-edit generated pkgsinfo

A Cimian pkgsinfo item written by `CimianImporter` is **generated output**. Editing it in
the repo is the single most common way to create a problem that is invisible until it is
expensive.

The next AutoPkg run for that application regenerates the pkgsinfo from the recipe. Your
edit does not survive, and — worse — it does not survive *silently*. There is no conflict,
no warning, and no diff anyone reviews. The behaviour you thought you had configured
simply stops being true on some future Tuesday when the vendor ships an update, and the
package it stops being true for is already deployed to your fleet.

Never hand-edit any of these in a generated pkgsinfo:

| Field | Where to change it properly |
|---|---|
| `catalogs` | Your promoter, not the file |
| `version` | `cimian_info_version` in the recipe, with a comment |
| `installer_switches` | The recipe's `CimianImporter` arguments |
| `blocking_applications` | The recipe's `CimianImporter` arguments |
| `unattended_install` / `unattended_uninstall` | The recipe's `CimianImporter` arguments |
| `supported_architectures` | The recipe's `CimianImporter` arguments |
| `category`, `developer`, `description`, `icon_name` | The recipe's `CimianInfoCreator` arguments |
| The installer item hash | Never by hand under any circumstances — it is a verification value |
| Any `installs` array | The recipe, if the importer generates one |

The one legitimate reason to touch a pkgsinfo by hand is a package that AutoPkg does not
own at all — something imported manually and never subject to a recipe run. Those are
fine, and they are also the reason the distinction matters: a repo containing both
generated and hand-authored pkgsinfo items gives you no way to tell them apart by looking.
Adopt a convention that makes it obvious which applications are AutoPkg-managed, and treat
their pkgsinfo files as read-only.

The failure mode is worth stating once more concretely. Suppose an application is looping
— reinstalling on every Cimian run — and you fix it by editing a version floor or an
`installs` entry directly in the pkgsinfo. The loop stops. Weeks later the vendor ships an
update, AutoPkg regenerates the pkgsinfo, and your fix disappears. The loop resumes, on
every machine, and the change that caused it is not in anyone's diff.

## Trust verification

AutoPkg's trust-info mechanism — `autopkg verify-trust-info`, `autopkg update-trust-info`
and the `--verify-trust-info` flag on `run` — stores a hash of the parent recipe and of
every non-core processor inside the *override*. It is what stops a compromised or
unexpectedly rewritten upstream recipe from executing silently on your next run.

**No trust information exists in this repository**, because trust info lives in overrides
and this repo has none. If you want it, you get it by creating overrides and maintaining
their trust info yourself:

```powershell
autopkg verify-trust-info com.github.autopkg.cimian.Firefox-x64
```

When a legitimate upstream change trips it, review the diff and then accept it explicitly:

```powershell
autopkg update-trust-info com.github.autopkg.cimian.Firefox-x64
```

Running every recipe through an override purely to gain trust verification is a defensible
policy for a fleet-facing pipeline, and it is the only mechanism available here — none of
the recipes verify a code signature or a published checksum on the downloaded artefact
themselves. See [Troubleshooting](Troubleshooting#code-signature-and-hash-verification).
