# Contributing

Issues and pull requests are welcome.

## What belongs in this repo

Recipes, and nothing else. The repository is 32 `.cimian.recipe.yaml` files, a `README.md`,
a `LICENSE` and a `.gitignore`. There is no build system, no test harness, no CI
configuration and no shared processor code — the processors live in the
[AutoPkg fork](https://github.com/rodchristiansen/autopkg/tree/add-cimian-support), which
is where a processor change belongs.

Overrides do not belong here either. They are site-specific by construction; see
[Recipe Overrides](Recipe-Overrides).

## Requirements for a new recipe

From the README, restated with the reasoning:

1. **Its own application directory**, named after the application.
2. **`Identifier: com.github.autopkg.cimian.<Name>[-arch]`**, matching the filename.
3. **A complete `cimian_info_*` set** in `CimianInfoCreator` — name, category, developer,
   description, icon name.
4. **`CimianImporter` with an explicit `cimian_subdirectory` and `supported_architectures`.**
5. **`catalogs: [Development, Testing]` and `unattended_install: true`.**

[Writing A New Recipe](Writing-A-New-Recipe) walks through all of it against a real
example, and [Conventions](Conventions) documents the naming, category and subdirectory
choices in detail.

## Before you open the pull request

Test it. There is no CI in this repository, so a reviewer reading your YAML is the only
gate before someone else's fleet runs it.

```powershell
autopkg run --check -vv com.github.autopkg.cimian.<Name>
```

```powershell
autopkg run -vv com.github.autopkg.cimian.<Name>
```

Then confirm, on a scratch machine:

| Check | Why |
|---|---|
| The version in the pkgsinfo matches the vendor's real version | A wrong version either makes the package unpickable or permanently unsupersedable |
| The install is genuinely silent — no window, no prompt | An unverified silent switch is the most common defect in a new recipe |
| The application is detected as installed afterwards | Otherwise the package reinstalls on every Cimian run |
| The uninstall matches what `unattended_uninstall` claims | Ten recipes here set it `false` for good reason |
| Any `postinstall_script` is idempotent and cannot fail | A throwing script turns a good install into a failed one fleet-wide |

State in the pull request description what you tested on and what you observed. "Ran it,
looks fine" is not reviewable.

## Changes to an existing recipe

Most changes to an existing recipe are one of three things.

**A broken download source.** Vendors move download pages and rename assets constantly.
Fix the discovery step and — this is the important part — leave a comment above it saying
what changed and why the new source was chosen. The repo already does this well; the
7-Zip and Cyberduck recipes both carry a comment explaining why the obvious source does
not work.

**A version override.** If you add `cimian_info_version`, the comment explaining why is
not optional. Blender's and Firefox-arm64's comments name the exact defect — an empty MSI
`ProductVersion`, a stub EXE reporting its own `FileVersion` — and that is the standard
to meet.

**A switch correction.** Say what you tested it on. Installer switches are the one thing
in a recipe that cannot be reasoned about from the file.

## Style

Match what is already there. Specifically:

* Two-space YAML indent, list items dashed under the key.
* `Description` is one sentence, present tense, naming the artefact and architecture.
* `MinimumVersion: "2.7.0"`, quoted.
* Descriptions use the folded scalar `>`; scripts use the literal scalar `|`.
* Regexes are single-quoted, escape their literal dots, and are anchored where the source
  allows it.
* Comments explain *why*, sit immediately above the step they concern, and are absent
  everywhere else.

Do not reformat files you are not otherwise changing. A pull request that reflows the
whole repo is unreviewable.

## Commit messages

Plain prose, imperative, naming the application. The repository's own history is the
model: `Fix Blender + Firefox arm64 version detection`. No bracketed tags, no emoji.

## License

Contributions are made under the Apache License 2.0, the same as the rest of the
repository.
