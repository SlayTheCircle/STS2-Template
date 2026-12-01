# STS2-Template · Slay the Spire 2 mod template

[简体中文](README.md)

A Slay the Spire 2 mod template for the SlayTheCircle organization, distilled from a complete playable-character mod project. It ships the compile, packaging and release pipeline together with the variant loader, the three-part documentation system, and the source audit suite. This repository is not a playable mod — it is the starting point for your next mod.

Support follows only the latest version of each official game branch (stable and beta); older versions receive no LTS or ongoing compatibility maintenance. The existing dual-target machinery is transitional. See the [versioning policy](docs/dev/versioning.md).

The template's main branch always contains one `chore(init)` root commit. Updates replace that snapshot using `force-with-lease`, without retaining a continuous commit history; derived mod repositories keep normal development history. See the [template history policy](docs/dev/workflow.md#模板仓历史策略) and [template synchronization guidance](docs/dev/onboarding.md#6-模板回流).

## Start a character project

From the workspace root, clone the template into a new directory such as `STS2-NewChar`. If you already ran `mkdir ./STS2-NewChar && cd ./STS2-NewChar`, clone into the empty current directory:

```bash
git clone --branch main --single-branch --origin upstream https://github.com/SlayTheCircle/STS2-Template.git .
```

In this fresh clone run `scripts/init-mod.sh STS2-NewChar NewChar --cn-name '新角色' --name 'New Character' --fresh-git`, then `git config core.hooksPath .githooks`. Replace the example identity with your own. The new local history starts with your derived project. If you cloned your own repository created via **Use this template**, omit `--fresh-git` to retain its history and remote. See [onboarding](docs/dev/onboarding.md) for both entry points and the private art setup.

## What you get

- **A compiling skeleton**: one character, three example cards, and one relic / power / potion / enchantment, with builds for Stable 0.111.1 and Beta 0.114.0. Configure the dependencies, then run `build.sh --dll-only`.
- **Distribution infrastructure**: the variant loader selects and registers the content assembly for the running game version, with dual-target packaging and a tag-triggered draft release workflow that extracts release notes from CHANGELOG sections.
- **An audit suite**: repository boundary, doc links, localization coverage, placeholders, roster, and card-table generation — enforced on pre-commit and CI.
- **The documentation system**: architecture / engineering style / verification discipline / workflow contracts, plus incident and decision log skeletons.
- **Optional character animation**: [Start with a geometric example](docs/dev/animation/README.md), then bring your own art, motion design and game integration.

## What you do not get

Artwork and audio masters (media never enters public repositories; full builds need your own artwork directory configured as `ART_SOURCE_DIR`), game and RitsuLib binaries (compile references come from your own game installation), and the code for deep character-mod modules such as worldlines or ancient dialogues (shipped as optional-module docs with wiring guides instead).

## Development

Requirements: Bash, Python 3.11+, and the .NET SDK selected by `global.json`. Full asset builds additionally require the Godot 4.5.1 standard editor and local artwork.

Inside the organization workspace run `python3 ../.github/maintenance/workspace.py attach .` from this checkout. Add the character’s `ART_SOURCE_DIR` to the resulting private configuration. For a standalone checkout, initialize it once with `test -f .local-dev.env || cp .local-dev.env.example .local-dev.env` and configure local references and tools as described in [onboarding](docs/dev/onboarding.md).

```bash
./scripts/check.sh --source-only
./scripts/build.sh --dll-only
```

See the [contributor guide](CONTRIBUTING.md) and [build pipeline](docs/dev/pipeline.md). Read the private entry `local_dev/README.md` first when a local workspace exists.

## Documentation

- [Documentation index](docs/README.md) · [Developer docs](docs/dev/README.md) · [Design docs](docs/design/README.md) · [Technical history](docs/history/README.md)
- [Onboarding](docs/dev/onboarding.md): the complete checklist for deriving a new mod from this template.
- [Content SOP](docs/dev/content-sop.md): the recommended path from design documents to a playable mod (guidance, not gospel).
- [Validation guide](docs/dev/testing.md): source, compilation, asset, PCK and in-game checks, with their evidence boundaries.
- [Changelog](CHANGELOG.md) · Community: [Code of conduct](CODE_OF_CONDUCT.md), [Security policy](SECURITY.md), [Support](SUPPORT.md), [Credits](CREDITS.md).

## License

Original software is licensed under [MIT](LICENSE); see the [licensing scope](LICENSING.md) and [third-party notices](THIRD_PARTY_NOTICES.md). The variant loader implementation derives from the loading approach of the [RitsuLib](https://github.com/BAKAOLC/STS2-RitsuLib) ecosystem; see the third-party notes.

This template was extracted from [STS2-Navia](https://github.com/SlayTheCircle/STS2-Navia). Development guidance, tools, and troubleshooting knowledge are maintained here independently. The original project is an optional reference for issues not yet covered here; attribution is recorded in [CREDITS](CREDITS.md).
